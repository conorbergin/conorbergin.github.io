# `GeomFill` — Surface Construction from Curves

`src/ModelingAlgorithms/TKGeomAlgo/GeomFill/` (~33 kLOC, 127 files)

The geometric engine for sweeps and for building surfaces from boundary curves. `BRepFill`
is its topological wrapper.

## Three distinct jobs in one package

1. **Sweeping** — trihedron laws, location laws, section laws (the geometry behind
   `MakePipeShell`).
2. **Filling from boundaries** — Coons patches and constrained filling.
3. **Lofting from sections** — profiling and approximating a surface through curves.

---

## 1. Sweeping

### Trihedron laws — `GeomFill_TrihedronLaw` and subclasses

The orientation problem stated in `07-construction/01`. At each point of the spine, produce an
orthonormal frame in which the profile is placed.

| Class | Frame |
|---|---|
| `GeomFill_Frenet` | The Frenet frame `(T, N, B)`. **Undefined where curvature is zero** (straight segments) and **flips at inflection points**. |
| **`GeomFill_CorrectedFrenet`** | **The default.** A rotation-minimising frame: start from Frenet and remove the torsion-induced spin by integrating a correction. Continuous across inflections and straight segments. This is what makes `MakePipeShell` usable. |
| `GeomFill_DiscreteTrihedron` | Frame propagated discretely along the curve; requires only **G1** spine, produces a **C0** surface that must be approximated afterwards. The robust fallback for ugly spines. |
| `GeomFill_Fixed` | Constant frame — pure translation sweep. |
| `GeomFill_ConstantBiNormal` | Binormal fixed to a user direction; the other two follow the tangent. Useful for extrusions that must stay "upright". |
| `GeomFill_Darboux` | The Darboux frame — for a spine lying **on a surface**, the frame uses the surface normal. Keeps the swept surface tangent to the base. |
| `GeomFill_GuideTrihedronAC` | Orientation from a **guide curve**, correspondence by curvilinear abscissa. |
| `GeomFill_GuideTrihedronPlan` | Guide curve, correspondence by the plane orthogonal to the spine. |
| `GeomFill_DraftTrihedron` | For draft surfaces. |

The distinction between `GuideTrihedronAC` and `GuideTrihedronPlan` is exactly the
"how do I match a point on the spine to a point on the guide?" question, and it is the usual
cause of surprising `MakePipeShell` results.

### Location and section laws

- `GeomFill_LocationLaw` — abstract: at parameter `v`, return a matrix `M` and vector `V`;
  the section point `P` maps to `M·P + V`. `GeomFill_CurveAndTrihedron` composes a curve with
  a trihedron law to make one. `GeomFill_LocationGuide`, `GeomFill_LocationDraft` are the
  guided/draft variants (with `GeomFill_FunctionGuide`, `GeomFill_FunctionDraft`,
  `GeomFill_PlanFunc`, `GeomFill_LocFunction` supplying the equations).
- `GeomFill_SectionLaw` — abstract: at parameter `v`, return the section curve.
  `GeomFill_UniformSection` (constant), `GeomFill_EvolvedSection` (scaled by a law),
  `GeomFill_NSections` (interpolated through N given sections).
- `GeomFill_SectionPlacement` — position a section relative to the spine (which point of the
  profile sits on the spine, and how it is oriented).
- `GeomFill_Sweep` + `GeomFill_SweepFunction` — combine the two laws into an
  `Approx_SweepFunction` and approximate.

`GeomFill_Pipe` is the simple façade: sweep a curve along a curve, with optional radius or
guide.

### The circular-blend special case

`GeomFill_CircularBlendFunc`, `GeomFill_PolynomialConvertor`, `GeomFill_QuasiAngularConvertor`
— a circular section swept along a spine is *exactly* a rational surface, and these convert
the circle to the appropriate rational Bezier form (see `Convert_ParameterisationType` in
`01-foundation/07`). This is how constant-radius fillet surfaces avoid approximation.

---

## 2. Filling from boundary curves

### Coons and simple fills

- `GeomFill_BezierCurves`, `GeomFill_BSplineCurves` — build a surface from 2, 3 or 4 boundary
  curves with a chosen **filling style**: `GeomFill_Stretch` (flattest), `GeomFill_Coons`
  (bilinearly blended Coons patch), `GeomFill_Curved` (curved, more tangent-respecting).
  Simple, fast, no constraint solving.
- `GeomFill_Coons`, `GeomFill_CoonsAlgPatch`, `GeomFill_Curved`, `GeomFill_Stretch` — the
  blending-function implementations.

A Coons patch is worth stating: given four boundary curves, take the two ruled surfaces
(between opposite pairs), add them, and subtract the bilinear surface through the four
corners. It interpolates the boundaries exactly and is degree-preserving.

### Constrained filling

- `GeomFill_ConstrainedFilling` — build a BSpline surface from a series of boundaries which
  act as constraints, optionally **tangent to adjacent surfaces**.
- `GeomFill_Boundary` (abstract), `GeomFill_SimpleBound` (a free curve),
  `GeomFill_BoundWithSurf` (a curve **attached to an existing surface** — carries the
  tangency constraint), `GeomFill_DegeneratedBound` (a point, for triangular patches).
- `GeomFill_CornerState` — per-corner bookkeeping: continuity, normal parallelism, whether
  the Coons compatibility conditions hold, bound tangents. Corners are where boundary
  filling fails, because the tangency constraints from two adjacent boundaries must agree.

For genuinely arbitrary N-sided regions with mixed G0/G1/G2 constraints, this is not enough
and you go to `GeomPlate` (below).

### Gordon surfaces — recent addition

- **`GeomFill_Gordon`** — high-level Gordon surface (transfinite interpolation) from an
  **arbitrary network of curves**.
- **`GeomFill_NetworkSurface`** — low-level: build the surface from an already-compatible
  B-spline curve network.

A Gordon surface interpolates a whole grid of curves in both directions (not just the
boundary), computed as `S = L_u + L_v − T`, where `L_u`, `L_v` are the lofts through each
family and `T` is the tensor-product interpolant of the intersection points. It requires the
network to be *compatible* (curves in one family must intersect every curve of the other).
This is the standard construction for hull/aerodynamic surfacing and its arrival in OCCT is
a meaningful capability addition.

---

## 3. Lofting infrastructure

- **`GeomFill_Profiler`** — **make a group of curves compatible**: same degree, same knot
  vector, same rationality. Everything that interpolates across a family of curves needs this
  first, and it is a real source of pole-count inflation (the merged knot vector is the union
  of all inputs').
- `GeomFill_SectionGenerator`, `GeomFill_SweepSectionGenerator` — feed the compatible curves
  to the approximator.
- `GeomFill_AppSurf`, `GeomFill_AppSweep` — approximate a surface through all the section
  curves (instantiations of the `AppBlend`/`AppDef` machinery).
- `GeomFill_Generator` — the simple "BSpline surface through these curves" case.
- `GeomFill_Line` — instantiation glue for `AppBlend`.

---

## `Plate` and `GeomPlate` — variational surfaces

The heavy artillery for filling: **build a surface that minimises a bending energy subject to
constraints.** Physically, a thin plate deformed to meet the constraints — hence the name.

### `Plate` — the mathematics

Solves for a `ℝ² → ℝ³` function minimising a quadratic energy functional, subject to linear
constraints. The constraint vocabulary:

| Constraint | Meaning |
|---|---|
| `Plate_PinpointConstraint` | The surface passes through a given 3D point at a given `(u,v)`. |
| `Plate_D1`, `Plate_D2`, `Plate_D3` | Prescribed 1st/2nd/3rd derivatives at a point. |
| `Plate_GtoCConstraint` | G1/G2/G3 continuity to something. |
| `Plate_FreeGtoCConstraint` | Weaker (direction-only) version. |
| `Plate_LineConstraint` | A point must lie on a straight line. |
| `Plate_PlaneConstraint` | …on a plane. |
| `Plate_LinearScalarConstraint`, `Plate_LinearXYZConstraint` | Arbitrary linear combinations of X/Y/Z components across a set of pinpoint constraints. |
| `Plate_GlobalTranslationConstraint` | A set of UV points must translate rigidly. |
| `Plate_SampledCurveConstraint` | A curve constraint, sampled. |

`Plate_Plate` assembles the linear system (the energy's Euler–Lagrange equations discretised
with polynomial basis functions) and solves it. The solution is a `Plate_Plate` object that
can be evaluated — **it is not a B-spline**.

### `GeomPlate` — the geometry wrapper

| Class | Role |
|---|---|
| `GeomPlate_BuildPlateSurface` | The driver: take curve and point constraints, build the plate. |
| `GeomPlate_CurveConstraint`, `GeomPlate_PointConstraint` | Constraints expressed on `Geom`/`Adaptor` objects, with an order (0 = pass through, 1 = tangent, 2 = curvature). |
| `GeomPlate_Surface` | A `Geom_Surface` that evaluates the plate solution. Slow to evaluate — it is a sum over all constraint basis functions. |
| **`GeomPlate_MakeApprox`** | Convert the plate surface into a real `Geom_BSplineSurface`. **Always required** for practical use. |
| `GeomPlate_PlateG0Criterion`, `PlateG1Criterion` | Error criteria for that approximation, expressed in G0/G1 terms rather than parametric ones. |
| `GeomPlate_BuildAveragePlane` | Compute an initial "average plane" from the constraint points, used as the starting surface when no better one exists. |
| `GeomPlate_Aij` | Small helper (indices of two normals plus their cross product). |

`NLPlate` is the **non-linear** version (`NLPlate_NLPlate`, `NLPlate_HGPPConstraint` …), used
when the deformation is large enough that the linear thin-plate model is inadequate.

**Where you meet it:** `BRepOffsetAPI_MakeFilling` (via `BRepFill_Filling`) is the user-facing
entry, and it is the standard answer to "fill this N-sided hole tangentially to its
neighbours". Also used inside fillet corner treatment.

`FairCurve` (`FairCurve_Batten`, `FairCurve_MinimalVariation`, `FairCurve_Energy`) is the 1D
analogue: a curve minimising bending energy between two points with prescribed tangents —
a virtual spline batten.
