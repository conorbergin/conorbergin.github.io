# `ProjLib`, `GeomProjLib`, `GeomConvert`, `GeomLib`, `Geom2dConvert`

Four packages that transform geometry rather than measure it.

---

## `ProjLib` / `GeomProjLib` — projection onto surfaces

**The single most-used utility in the whole kernel**, because every time an edge is put on a
face, a pcurve must be produced. That is a projection.

Same three-tier structure as `Extrema`:

1. **Analytic** — `ProjLib_Plane`, `ProjLib_Cylinder`, `ProjLib_Cone`, `ProjLib_Sphere`,
   `ProjLib_Torus`. Project an *elementary* curve onto an *elementary* surface in closed
   form. A line on a cylinder becomes a `gp_Lin2d` (a helix's pcurve) or a `gp_Circ2d`;
   a circle on a plane becomes a `gp_Circ2d`. Exact, no approximation, no tolerance.
   All derive from `ProjLib_Projector`, which stores the result as a `GeomAbs_CurveType`
   plus the corresponding `gp_` 2D object.
2. **Approximate** — `ProjLib_ComputeApprox` (analytic surface, non-elementary curve) and
   `ProjLib_ComputeApproxOnPolarSurface` (general/"polar" i.e. B-spline surface). Both fit
   a 2D B-spline through `Approx`.
3. **Dispatcher** — `ProjLib_ProjectedCurve`: "try the particular case if possible,
   otherwise approximate". This is what `BRepLib::BuildCurve2d` calls.

Supporting pieces:

- `ProjLib_PrjFunc` + `ProjLib_PrjResolve` — the pointwise Newton solve
  ("find `(u,v)` with `S(u,v) = P`"), used to seed and to sample the approximation.
- `ProjLib_CompProjectedCurve` — projection of a curve that may **leave the surface**, or
  project to several disjoint pieces. Returns a set of intervals. Important for robustness:
  the naive assumption that a projection is a single connected curve is false.
- `ProjLib_ProjectOnPlane` — 3D→3D projection along a direction onto a plane (result is a
  3D curve, exact for conics).
- `ProjLib_ProjectOnSurface` — 3D curve onto a surface, result a 3D curve (approximated).

`GeomProjLib` (also in `TKGeomBase`) is the `Geom`-level façade: `Curve2d(C, S)`,
`ProjectOnPlane`, `Project`.

### Why projection is hard

- The result may be **multi-valued** on a periodic surface (which of the infinitely many
  `u + 2πk` lifts?). Continuity of the lift must be maintained by tracking the previous
  point — this is why the algorithms are stateful walkers, not pointwise maps.
- It may **not exist** (point outside the surface's reach) or be **non-unique** (a point on
  the axis of a cylinder).
- Near a **singularity** (cone apex, sphere pole) the `(u,v)` is undefined; the pcurve must
  be routed *around* the singular point, and OCCT inserts a degenerate-edge segment there.
- Achieving `SameParameter` after projection generally requires a second pass
  (`Approx_SameParameter`).

---

## `GeomConvert` / `Geom2dConvert` — conversions between representations

Direction: **towards B-splines, and between B-spline forms.**

| Function | Purpose |
|---|---|
| `GeomConvert::CurveToBSplineCurve(C, param)` | Any `Geom_Curve` → `Geom_BSplineCurve`. Conics go through `Convert_*ToBSplineCurve` (exact, rational); others are converted or approximated. |
| `GeomConvert::SurfaceToBSplineSurface(S)` | Same for surfaces. |
| `GeomConvert::SplitBSplineCurve/Surface` | Extract a sub-span exactly. |
| `GeomConvert::CurveToTrimmedBSpline` | |
| `GeomConvert_ApproxCurve`, `GeomConvert_ApproxSurface` | **Approximate** with a target tolerance, degree and continuity — i.e. *simplify*. Used to reduce the pole count of results from intersections and offsets. |
| `GeomConvert_CompCurveToBSplineCurve` | Concatenate a sequence of curves into one B-spline, with a continuity target. The counterpart to `BRepAdaptor_CompCurve`. |
| `GeomConvert_BSplineCurveKnotSplitting` | Find the knots where continuity drops below a requested level — i.e. where to split to get `Cn` pieces. Surface twin: `GeomConvert_BSplineSurfaceKnotSplitting`. |
| `GeomConvert_BSplineCurveToBezierCurve`, `GeomConvert_BSplineSurfaceToBezierSurface` | Decompose into Bezier segments/patches (insert knots to full multiplicity). |
| `GeomConvert_Units` | Unit scaling of geometry, for data exchange. |

`Geom2dConvert` mirrors the curve half.

**Not here:** recognising that a B-spline *is* a cylinder. That is `ShapeCustom_BSplineRestriction`
/ `ShapeConvertToRevolution` in `TKShHealing`, and `GeomLib_IsPlanarSurface` for the planar
case specifically.

---

## `GeomLib` — miscellaneous geometric utilities

A grab bag, but several are load-bearing:

| Class / function | Purpose |
|---|---|
| `GeomLib::BuildCurve3d` | Given a pcurve + surface, produce the 3D curve. The inverse of projection. |
| `GeomLib::SameRange` | Reparametrise a 2D curve onto a target range. |
| `GeomLib::ExtendCurveToPoint`, `ExtendSurfByLength` | Extrapolate — used by offsets and fillets to make surfaces big enough to intersect. |
| `GeomLib::AdjustExtremity`, `SetPoles` | Force endpoint positions/tangents. |
| `GeomLib::EvalMaxParametricDistance`, `EvalMaxDistanceAlongParameter` | Measure how far two curves are apart. |
| `GeomLib::CancelDenominatorDerivative` (+ `GeomLib_DenominatorMultiplier`) | Remove the derivative of a rational surface's weight denominator in one direction — a trick to make swept rational surfaces behave at the boundaries. |
| `GeomLib::NormEstim` | Estimate a surface normal robustly, including at singular points. |
| `GeomLib::IsClosed`, `isIsoLine`, `IsBSplUClosed` | Structural predicates. |
| **`GeomLib_CheckCurveOnSurface`** | **Computes the maximum distance between a 3D curve and `S(pcurve(t))`.** This is the *measurement* that decides whether an edge satisfies `SameParameter` and what tolerance it needs. Parallelised. |
| `GeomLib_CheckBSplineCurve`, `GeomLib_Check2dBSplineCurve` | Detect reversed end tangents (a specific pathology produced by some fitters) and fix them. |
| `GeomLib_IsPlanarSurface` | Is this surface (of any type) actually planar within a tolerance? Returns the plane. |
| `GeomLib_Interpolate` | Build a B-spline through points at given parameters. |
| `GeomLib_MakeCurvefromApprox` | `AdvApprox` result → `Geom` curve. |
| `GeomLib_Tool` | `Parameter(curve, point, tol, u)` / `Parameters(surface, point, tol, u, v)` — inverse evaluation. Convenience over `Extrema`. |
| `GeomLib_PolyFunc`, `GeomLib_LogSample` | Support classes (a `math_FunctionWithDerivative` over polynomial coefficients; logarithmic sampling). |
