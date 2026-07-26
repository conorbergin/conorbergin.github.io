# Approximation — the Theory

Approximation is where a kernel spends its time and decides its output quality. The theory is
standard; the design decisions in `AppDef`/`Approx`/`AdvApprox` are what is worth extracting.

## The two problems

**Interpolation.** Given points `Qₖ` and parameters `tₖ`, find a curve with `C(tₖ) = Qₖ`
exactly. Solve the linear system `Σᵢ N_{i,p}(tₖ) Pᵢ = Qₖ` for the poles. The matrix is
**banded** (local support!), so an `O(n·p²)` band LU solves it — `BSplCLib::Interpolate`,
`BSplCLib::FactorBandedMatrix`.

**Approximation.** Given points, find a curve with **fewer** poles minimising
`Σ ‖C(tₖ) − Qₖ‖²`. Least squares: solve the normal equations `AᵀA·P = AᵀQ`, again banded.

Interpolation reproduces noise and produces one span per point; approximation smooths and
compresses. For measured, tessellated or marched data, approximate.

## The parametrisation problem

Both need `tₖ` — an assignment of parameters to points — and the choice materially changes the
result.

| Scheme | `tₖ₊₁ − tₖ ∝` | Behaviour |
|---|---|---|
| Uniform | `1` | Bad when point spacing is uneven. |
| Chord length | `‖Qₖ₊₁ − Qₖ‖` | The usual default. Good for smooth data. |
| **Centripetal** | `‖Qₖ₊₁ − Qₖ‖^½` | Better through sharp turns; less overshoot. |

`Approx_ParametrizationType` = `ChordLength | Centripetal | IsoParametric`.

**The parametrisation is itself an optimisation variable.** A bad one can double the poles
needed for a given tolerance. This is why `AppDef`'s solver is two-stage:

1. linear least squares for the poles with `tₖ` fixed,
2. nonlinear refinement of `tₖ` (`..._Gradient_BFGSOf...`),

alternating. Most libraries stop at stage 1.

## Knot placement

Given a target tolerance, where should the knots go? Uniform knots waste poles where the curve
is flat and under-resolve where it turns. The principled answer is to place knots by
**curvature** — which is exactly what `ApproxInt_KnotTools` does for intersection curves:
compute discrete curvature over the point set, distribute knots proportionally, then filter
and adjust for the requested continuity.

The alternative, used by `Approx_FitAndDivide` and `AdvApprox`, is **adaptive subdivision**:

```
fit [a,b] with one polynomial/Bezier of degree ≤ maxDeg
  within tolerance → emit
  otherwise        → split, recurse on both halves
```

then join the pieces into a B-spline, raising continuity at the joints where the geometry
allows (`Convert_CompBezierCurvesToBSplineCurve`).

**Where you split matters.** `AdvApprox_Cutting` makes it a policy:

- `DichoCutting` — at the midpoint. Simple; produces knots unrelated to the input's structure.
- `PrefCutting` — at the nearest **preferred point** to the midpoint. Preferred points are the
  input geometry's own discontinuities: knots of the underlying curve, edge boundaries,
  surface knot lines.
- `PrefAndRec` — preferred plus *recommended* points.

Splitting at preferred points means the output's knots align with the input's, which gives
fewer segments, cleaner continuity, and — importantly — **stability**: a small perturbation of
the input does not reshuffle the output's knot vector.

## Continuity as a cost

Requesting `Cⁿ` continuity constrains knot multiplicities to `≤ p − n`. Since pole count grows
with total multiplicity, **asking for `C²` where `C¹` suffices roughly doubles the data**.
Every OCCT approximation API takes a `GeomAbs_Shape` continuity argument; the default is
usually `C2` and is often more than the caller needs.

## The MultiLine idea — OCCT's distinguishing feature

Several curves fitted **simultaneously with one shared parametrisation**:

- `AppParCurves_MultiPoint` — a tuple of points, some 3D, some 2D: "at parameter `u`, the 3D
  curve is here, pcurve 1 is here, pcurve 2 is here".
- `AppDef_MultiLine` — a sequence of those.
- `AppParCurves_MultiCurve` / `MultiBSpCurve` — the result: n curves sharing parameters/knots.

Why: an intersection produces a 3D curve **and** a pcurve on each surface. Fitted
independently they get different parametrisations, the resulting edge fails `SameParameter`,
and its tolerance must be inflated (`12-theory/02`). Fitted together, the edge is clean.

The same machinery serves sweeps (surface + boundary pcurves) and projections. It is a
genuinely good design decision and is not common in other libraries.

## Constraints

`AppParCurves_Constraint` = `NoConstraint | PassPoint | TangencyPoint | CurvaturePoint`.
Constrained least squares is handled either by Lagrange multipliers
(`AppParCurves_ResolConstraint`) or by `math_Uzawa`.

Adding **tangent** constraints at the ends typically halves the poles needed for a given
tolerance, which is why the `ApproxInt_SvSurfaces` interface is required to supply tangents
and not just points.

## Variational / fair approximation

A different objective: instead of minimising distance to data, minimise an **energy**

```
E = ∫ ( α·‖C'‖² + β·‖C''‖² + γ·‖C'''‖² ) dt
```

subject to the data as constraints. The terms penalise length, curvature and "jerk"
respectively; `AppDef_LinearCriteria` and `AppDef_SmoothCriterion` implement them, and
`AppDef_Variational` is the driver.

Physically this is a thin elastic beam. The same idea in 2 parameters is the **thin plate**,
which is `Plate`/`GeomPlate` — minimise bending energy over a surface subject to curve and
point constraints (`07-construction/02`). `FairCurve` is the 1D case with a batten metaphor.

Fair surfaces look better and behave better under offsetting and filleting, at the cost of
weaker adherence to the data.

## The failure mode nobody notices

Every OCCT approximation API takes `MaxSegments` (or `MaxDegree`). If the fit cannot reach
`Tol3d` within that cap, **the algorithm returns a result that does not meet the tolerance**
and reports it only through `IsDone()` or an achieved-tolerance getter that most callers
ignore.

The consequence is a silently inaccurate edge, whose inaccuracy is then absorbed into a
tolerance by `SameParameter`, whose inflated tolerance then causes a boolean three operations
later to fail. When debugging quality problems, check achieved tolerances at every
approximation in the chain, not just the final shape.

## Surfaces: `AdvApp2Var`

The 2-variable analogue: approximate `F(u,v)` by a grid of polynomial patches to a tolerance
and continuity, then convert to a B-spline surface. Adaptive refinement independently in U and
V (`AdvApp2Var_Patch`, `_Strip`, `_Node`, `_Framework`), with continuity maintained across
patch boundaries by constraining derivatives at the nodes, and error estimation via
**Jacobi polynomial** truncation (hence `PLib::JacobiParameters`).

The tensor-product constraint bites here: refining one patch requires a full row and column of
knots across the whole surface. That is a real limitation of NURBS surfaces relative to
hierarchical or T-spline representations, and it is why free-form OCCT results can have
surprisingly many poles.
