# The Approximation Framework — `AppCont`, `AppParCurves`, `AppDef`, `Approx`, `AdvApprox`

`src/ModelingData/TKGeomBase/{AppCont,AppParCurves,AppDef,Approx}/`,
`src/ModelingData/TKG3d/AdvApprox/`

Approximation is where OCCT spends most of its CPU time and where most of its result quality
is decided. Nearly every algorithm that cannot express its answer analytically ends here:
intersection curves, projections, offsets, sweeps, fillets, `SameParameter` repair.

## Two distinct problems

| | Input | Package |
|---|---|---|
| **Fitting a function** | A black box `F(u)` you can evaluate (and differentiate) at any `u` | `AppCont`, `Approx`, `AdvApprox` |
| **Fitting a point cloud** | A finite set of points, possibly with tangent/curvature constraints | `AppDef`, `AppParCurves` |

They share the same core least-squares machinery but the entry points are different, and
conflating them is a common source of confusion when reading the source.

---

## The "MultiLine" idea — `AppParCurves` + `AppDef`

The distinguishing feature of OCCT's approximation: **several curves are fitted
simultaneously, sharing one parametrisation.**

- `AppParCurves_MultiPoint` — a tuple of points: some 3D, some 2D. "At parameter `u`, the
  3D curve is *here*, pcurve 1 is *here*, pcurve 2 is *here*."
- `AppDef_MultiPointConstraint` — a `MultiPoint` plus tangent/curvature constraints.
- `AppDef_MultiLine` — an ordered sequence of `MultiPointConstraint`s.
- `AppParCurves_MultiCurve` — the result: `n` **Bezier** curves sharing a parametrisation.
- `AppParCurves_MultiBSpCurve` — the result as `n` B-splines sharing knots.

**Why this matters:** an intersection between two surfaces produces a 3D curve *and* a pcurve
on each surface. If you fit them independently they will have different parametrisations and
the resulting edge will fail `SameParameter`, forcing a tolerance increase. Fitting them
together with one shared parametrisation is what makes OCCT's booleans produce
`SameParameter`-clean edges. The same machinery serves sweeps (surface + its boundary
pcurves) and projections.

`AppParCurves_Constraint` = `NoConstraint | PassPoint | TangencyPoint | CurvaturePoint`.
`AppParCurves_ConstraintCouple` binds an index to a constraint.

### The solvers underneath

`AppDef_Compute` / `AppDef_BSplineCompute` are the drivers. The
unpronounceable `.gxx`-generated names (`AppDef_ParLeastSquareOfMyGradientOfCompute`,
`AppDef_Gradient_BFGSOfMyGradientOfCompute`, …) are instantiations of a two-stage scheme:

1. **Linear least squares** with the parametrisation *fixed*
   (`AppParCurves_ParLeastSquare` family) — a banded normal-equations solve for the poles.
2. **Nonlinear refinement of the parametrisation** (`..._Gradient_BFGS...`) — the assignment
   of parameter values to points is itself optimised, because a bad parametrisation is what
   makes a fit need twice the poles.

`AppParCurves_ResolConstraint` handles the constrained case (Lagrange multipliers /
`math_Uzawa`).

`Approx_ParametrizationType` = `ChordLength | Centripetal | IsoParametric` — the initial
parameter assignment. Centripetal is usually the better default for uneven data.

### `AppDef_Variational` — fair curves

A different objective: instead of "minimise the distance to the points", minimise a
**physical energy** functional (a weighted sum of length, curvature and "jerk" terms —
`AppDef_LinearCriteria`, `AppDef_SmoothCriterion`) subject to the points as constraints.
Produces visibly smoother curves at the cost of tighter point adherence. Underlies
`GeomAPI_PointsToBSpline` with smoothing, and shares its variational machinery with `FairCurve`
and `Plate`.

---

## Function approximation — `AppCont`, `Approx`

`AppCont_Function` is the interface you implement:

```cpp
class AppCont_Function {
  virtual int    GetNbOf2dPoints() const;   // how many pcurves
  virtual bool   GetNbOf3dPoints() const;   // how many 3d curves
  virtual bool   Value(double U, NCollection_Array1<gp_Pnt2d>& P2d,
                                 NCollection_Array1<gp_Pnt>&   P) const;
  virtual bool   D1(double U, ...) const;
  virtual void   GetBounds(double& first, double& last) const;
};
```

Note it is *already* multi-valued — the MultiLine idea again, for the function case.

### `Approx_FitAndDivide` / `Approx_FitAndDivide2d` — the central algorithm

```
try to fit [a,b] with one Bezier of degree <= maxDeg within tol
   success -> emit segment
   failure -> split at midpoint (or a preferred point), recurse on both halves
```

Then `Approx_MCurvesToBSpCurve` joins the resulting Bezier segments into one B-spline,
raising continuity at the joints wherever the geometry allows
(via `Convert_CompBezierCurvesToBSplineCurve`).

**This adaptive-subdivision-then-join pattern is how essentially every intersection curve,
projected curve and swept surface boundary in OCCT is produced.** The parameters you see
threaded through countless APIs — `Tol3d`, `Tol2d`, `MaxDegree`, `MaxSegments`,
`GeomAbs_Shape Continuity` — are this algorithm's knobs. `Approx_Status` reports whether the
tolerance was met.

### The `Approx_*` drivers

| Class | Purpose |
|---|---|
| `Approx_Curve3d` | Approximate an `Adaptor3d_Curve` by a `Geom_BSplineCurve`. |
| `Approx_Curve2d` | 2D counterpart. |
| `Approx_CurveOnSurface` | Given a pcurve + surface, produce **both** the 3D curve and a cleaned pcurve, fitted together. |
| `Approx_SameParameter` | **Important.** Reparametrise a pcurve so that `C3d(t) ≈ S(Cuv(t))` for the *same* `t`. This is the algorithmic core of `BRepLib::SameParameter`, i.e. of making edges legal. |
| `Approx_CurvilinearParameter` + `Approx_CurvlinFunc` | Reparametrise a curve by **arc length**. Needed by sweeping (constant-speed spines) and by some meshing paths. |
| `Approx_SweepApproximation` + `Approx_SweepFunction` | Approximate a surface `S(u,v)` given as a *law of sections* `F(u,v)` — the engine behind `GeomFill` sweeps and `BRepOffsetAPI_MakePipeShell`. Fits the surface and its boundary pcurves together. |

---

## `AdvApprox` — approximation with controlled cutting

The refinement of `FitAndDivide` where **where you split matters**.

- `AdvApprox_ApproxAFunction` — approximate a general
  `AdvApprox_EvaluatorFunction` (`f: ℝ → ℝⁿ`, 1D/2D/3D outputs) to a given tolerance and
  continuity.
- `AdvApprox_Cutting` — the abstract split policy, with three implementations:
  - `AdvApprox_DichoCutting` — split at the midpoint.
  - `AdvApprox_PrefCutting` — split at the **nearest preferred point** to the midpoint.
  - `AdvApprox_PrefAndRec` — preferred points plus *recommended* ones.

Preferred points are the input geometry's own discontinuities (knots, edge boundaries,
surface knot lines). Splitting there instead of at arbitrary midpoints means the output knots
line up with the input's structure — fewer segments, cleaner continuity, and results that are
stable under small input changes. `GeomLib_MakeCurvefromApprox` turns the result into a
`Geom` curve.

`AdvApprox_SimpleApprox` fits a single polynomial of the lowest degree meeting the tolerance
(no subdivision) — used as the inner step.

---

## `AdvApp2Var` — the surface approximator

`src/ModelingData/TKGeomBase/AdvApp2Var/` (~52 kLOC, 35 files, much of it transliterated
Fortran with names like `mma2ce1`, `AdvApp2Var_MathBase`, `AdvApp2Var_SysBase`).

The 2-variable analogue: approximate `F(u,v)` by a grid of polynomial patches to a given
tolerance and continuity, then convert to a B-spline surface.

- `AdvApp2Var_ApproxAFunc2Var` — the entry point.
- `AdvApp2Var_Patch`, `_Node`, `_Strip`, `_Framework` — the adaptive patch subdivision
  structure (a grid that is refined independently in U and V, with continuity maintained at
  patch boundaries by constraining derivatives at the nodes).
- `AdvApp2Var_Criterion` — the error criterion.
- Uses **Jacobi polynomials** for the error estimation and truncation, which is why `PLib`
  carries `JacobiParameters`/`NivConstr`.

This is the surface fitter behind `GeomAPI_PointsToBSplineSurface`,
`BRepOffsetAPI_MakeFilling` and the surface half of sweeps. It is old, dense and
effectively unmaintainable, but it works and there is no replacement.

## How to read approximation call sites

When you see a call with `(Tol3d, Tol2d, Continuity, MaxDegree, MaxSegments)`:

- **`Tol3d`** is checked in model space, **`Tol2d`** in parameter space — and per
  `01-foundation/03` these are not interchangeable.
- **`MaxSegments` is a hard cap.** If the fit cannot converge within it, the algorithm returns
  a result that *does not meet `Tol3d`*, and typically reports it only via `IsDone()` or an
  achieved-tolerance getter. Silent tolerance degradation here is a major source of
  downstream boolean failures.
- **`Continuity`** requests are honoured by knot multiplicity, which costs poles. Asking for
  `C2` where `C1` suffices roughly doubles the data.
