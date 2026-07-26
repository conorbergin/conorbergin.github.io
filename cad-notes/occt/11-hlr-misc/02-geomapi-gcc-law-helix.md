# `GeomAPI`, `Gcc`/`Geom2dGcc`, `Law`, `TKHelix`, `Hatch`, `Expr`

The remaining `TKGeomAlgo` packages plus the new `TKHelix`.

---

## `GeomAPI` / `Geom2dAPI` — the public geometry algorithm façade

**Start here** when you want a geometric computation on `Geom` objects. Each class wraps a
messier internal engine with a uniform `IsDone()`/indexed-results interface.

| Class | Wraps |
|---|---|
| `GeomAPI_ProjectPointOnCurve` | `Extrema_ExtPC`. `NbPoints`, `Point(i)`, `Parameter(i)`, `Distance(i)`, `NearestPoint`, `LowerDistance`. |
| `GeomAPI_ProjectPointOnSurf` | `Extrema_ExtPS`. Same shape, plus `Parameters(i, u, v)`. |
| `GeomAPI_ExtremaCurveCurve` / `CurveSurface` / `SurfaceSurface` | `Extrema_ExtCC`/`ExtCS`/`ExtSS`. Note `TotalNearestPoints` and the `Extrema()` accessor for the underlying object. |
| `GeomAPI_IntCS` | `IntCurveSurface`. Points **and segments**. |
| `GeomAPI_IntSS` | `GeomInt_IntSS` — the full surface-surface pipeline (`04-intersection/04`). |
| **`GeomAPI_Interpolate`** | **Interpolation**: a C2 B-spline passing *exactly* through given points, optionally with end tangents or a tangent at every point. `BSplCLib::Interpolate` + banded solve. |
| **`GeomAPI_PointsToBSpline`** | **Approximation**: a B-spline *near* the points, with a degree range, continuity target and tolerance. Optionally with smoothing weights (`AppDef_Variational`). |
| `GeomAPI_PointsToBSplineSurface` | Both, for a grid of points (`AdvApp2Var` / tensor interpolation). |
| `Geom2dAPI_InterCurveCurve`, `ProjectPointOnCurve`, `ExtremaCurveCurve`, `Interpolate`, `PointsToBSpline` | 2D counterparts. |

**Interpolate vs PointsToBSpline** is the choice people get wrong. Interpolation passes
through every point exactly and therefore amplifies noise and produces one span per point.
Approximation produces a smaller, smoother curve within a tolerance. For measured or
tessellated data, approximate.

`GeomAPI::To2d(curve, plane)` / `GeomAPI::To3d(curve2d, plane)` are the planar lift/drop
helpers.

---

## `Gcc`, `GccAna`, `GccEnt`, `GccInt`, `Geom2dGcc` — 2D constraint construction

"Geometric Constraint Construction": build a 2D line or circle satisfying tangency,
radius, centre and passing-through constraints. This is the computational core of a **2D
sketcher**.

### `GccAna` — analytic, for lines/circles/points only

| Class | Constructs |
|---|---|
| `GccAna_Circ2d3Tan` | Circle tangent to **three** entities (points/lines/circles) — the classic *Problem of Apollonius*, in all ten configurations. |
| `GccAna_Circ2d2TanRad` | Circle tangent to two entities with a given radius. |
| `GccAna_Circ2d2TanOn` | Tangent to two, centre on a third curve. |
| `GccAna_Circ2dTanCen` | Tangent to one, given centre. |
| `GccAna_Circ2dTanOnRad` | Tangent to one, centre on a curve, given radius. |
| `GccAna_Lin2d2Tan` | Line tangent to two entities. |
| `GccAna_Lin2dTanObl` | Tangent to one, at a given angle to a direction. |
| `GccAna_Lin2dTanPar`, `Lin2dTanPer` | Tangent and parallel/perpendicular to something. |
| `GccAna_Circ2dBisec`, `CircLin2dBisec`, `CircPnt2dBisec`, `Lin2dBisec`, `LinPnt2dBisec`, `Pnt2dBisec` | **Bisecting curves** between two entities — the locus of points equidistant from both. The building block for the tangency solvers, and the same idea as `Bisector` (`06-topology-algos/03`). |

`GccEnt` carries the **qualifiers** — this is the part that is easy to overlook:
`GccEnt_Position` = `GccEnt_unqualified`, `enclosing`, `enclosed`, `outside`. "Tangent to this
circle" is ambiguous (internally or externally?), and the qualifier disambiguates. `GccEnt`
provides `Qualified*` wrappers (`GccEnt_QualifiedCirc`, `QualifiedLin`) and
`GccEnt::Enclosing(circ)` etc. to build them.

`GccInt` holds the result types (`GccInt_Bisec` and its `Lin`/`Circ`/`Ell`/`Hpr`/`Pnt`
subclasses).

### `Geom2dGcc` — the same problems with arbitrary curves

When one of the constraints is a general `Geom2d_Curve`, no closed form exists and the
problem becomes a Newton solve: `Geom2dGcc_FunctionTanCuCu`, `FunctionTanCuCuCu`,
`FunctionTanCuCuOnCu`, `FunctionTanCirCu`, `FunctionTanObl` — all
`math_FunctionSetWithDerivatives` subclasses stating the tangency equations.
`Geom2dGcc_Circ2d3Tan`, `Circ2d2TanRad`, `Circ2d2TanOn`, `Lin2d2Tan`, `Lin2dTanObl` are the
drivers, and they fall back to `GccAna` when all operands happen to be analytic.

---

## `Law` — 1D evolution laws

`Law_Function` is the abstract "a scalar as a function of a parameter", with
`Value(x)`, `D1`, `D2`, `Bounds`, `NbIntervals`, `Intervals` — i.e. the same interval-based
interface as the adaptors.

| Class | Law |
|---|---|
| `Law_Constant` | Constant. |
| `Law_Linear` | Linear between two values. |
| `Law_S` | An "S" curve — smooth ease-in/ease-out. |
| `Law_Interpol` | Interpolates `(parameter, value)` pairs. |
| `Law_Composite` | A list of laws over consecutive ranges. |
| `Law_BSpFunc` | Backed by a `Law_BSpline`. |
| `Law_BSpline` | A **1D** B-spline — its own class, not `Geom_BSplineCurve`, because a scalar law needs no 3D machinery. `Law_BSplineKnotSplitting` finds its continuity breaks. |
| `Law_Interpolate` | Build a `Law_BSpline` through values with C2 continuity. |
| `Law` (the class) | `MixBnd`, `Reparametrize`, `Scale`, `ScaleCub` — utility law constructions. |

Where they are used: **variable-radius fillets** (`ChFiDS_FilSpine::SetRadius(law)`),
**evolving sweeps** (`GeomFill_EvolvedSection`), and draft angles. Any "this quantity varies
along the operation" parameter is a `Law_Function`.

---

## `TKHelix` — helices (recent addition)

A small, self-contained toolkit that is a good worked example of the
adaptor → approximation → topology pattern.

### `HelixGeom`

- **`HelixGeom_HelixCurve`** — an `Adaptor3d_Curve` evaluating a helix **analytically**:

  ```
  x(t) = r(t)·cos t
  y(t) = r(t)·sin t · direction
  z(t) = pitch · t / 2π
  r(t) = r_start + taper · t
  ```

  Supports constant-radius, **tapered** (conical) and spiral forms.
- `HelixGeom_Tools` — static approximation utilities (helix → `Geom_BSplineCurve`).
- `HelixGeom_BuilderApproxCurve` → `BuilderHelixGen` → `BuilderHelix` / `BuilderHelixCoil` —
  the approximation drivers, with tolerance and continuity (C0/C1/C2) targets, single- and
  multi-coil, and smooth transitions between segments of different pitch or diameter.

### `HelixBRep`

- `HelixBRep_BuilderHelix` — assemble the approximated curves into a `TopoDS_Wire`.

Draw commands: `helix`, `comphelix`, `spiral`, `helix2`, `comphelix2`, `spiral2`, `setaxis`.

Why it exists: a helix is not representable exactly as a NURBS (it is transcendental), so
threads and springs previously required the user to approximate one by hand, with no control
over continuity at coil joins. This packages that properly.

---

## `Hatch`, `HatchGen`, `Geom2dHatch`

Given bounding curves and a set of hatch lines, compute the pieces of each line inside the
region. `Geom2dHatch_Hatcher` is also usable as a **general 2D trimming utility** — see
`04-intersection/05`.

## `Expr`, `ExprIntrp` (`TKExpress`)

A symbolic-expression library: build, differentiate and evaluate mathematical expressions
(`Expr_GeneralExpression`, `Expr_Sum`, `Expr_Product`, `Expr_Sine`, `Expr_Derivative`,
`Expr_NamedUnknown`, …), plus a parser (`ExprIntrp_GenExp`). Used by OCAF function-driven
documents and by the Draw interpreter. **Not part of the geometry kernel** and safe to ignore
for kernel purposes.
