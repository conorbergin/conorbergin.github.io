# Degeneracies and Singularities

A catalogue of the geometric special cases that a kernel must handle, where each one bites in
OCCT, and how it is handled. Most kernel bugs are one of these.

## 1. Parametric singularities of a surface

`Su × Sv = 0` — the normal is undefined by the ordinary formula.

| Surface | Where |
|---|---|
| Sphere | the two poles, `v = ±π/2` |
| Cone | the apex, `v = −R/sin α` |
| Surface of revolution | wherever the meridian meets the axis |
| B-spline | a row/column of coincident poles (a "degenerate patch") |
| Torus with `r ≥ R` | self-intersection, not a pole, but equally pathological |

Consequences and handling:

- **Normal.** `CSLib::Normal` computes the *limit*, which depends on the direction of
  approach, by finding the root of a polynomial in that direction
  (`CSLib_NormalPolyDef`). Reports `CSLib_NormalStatus`.
- **Topology.** Represented by a **degenerated edge**: `BRep_Tool::Degenerated(E) == true`,
  no 3D curve, but a genuine non-degenerate pcurve (the `v = π/2` line in UV). Code that
  assumes every edge has a 3D curve crashes on spheres.
- **Meshing.** Nodes must not be placed exactly there; the range splitters
  (`BRepMesh_SphereRangeSplitter`, `ConeRangeSplitter`) handle it.
- **Intersection.** The marcher must not step onto them; walking lines are split there
  (`IntPatch_WLineTool`).
- **Projection.** `(u,v)` is not unique — every `u` maps to the same point at a pole.
  `ShapeAnalysis_Surface::HasSingularities`/`Singularity` exist to detect this;
  `ProjLib`'s continuity tracking picks a lift consistent with the neighbours.
- **Integration.** `‖Su × Sv‖ → 0` makes mass-property integrands singular at the endpoint —
  the case for tanh-sinh quadrature (`MathInteg_DoubleExp`, `BRepGProp_VinertGK`).

## 2. Seams on periodic surfaces

The parametrisation wraps at `u = 0 ≡ 2π`. The face's UV boundary must include the seam, so:

- The seam is **one edge appearing twice in the same wire**, with **two pcurves** — one at
  `u = 0`, one at `u = 2π`. Stored as `BRep_CurveOnClosedSurface`.
- `BRep_Tool::IsClosed(E, F)` detects it.
- Every algorithm that assumes "one pcurve per edge per face" is wrong on seams. This is a
  perennial bug source; `BOPTools_AlgoTools3D::DoSplitSEAMOnFace` and
  `ShapeFix_Face::FixMissingSeam` exist because of it.
- **Which side is "outer"** becomes ambiguous: a wire wrapping the seam encloses the whole
  surface. `ShapeFix_Face::FixAddNaturalBound` addresses this.
- Parameter comparison must be modular: `ElCLib::InPeriod`, `ElCLib::AdjustPeriodic`,
  `MathUtils_Domain`.

## 3. Tangential contact

Two surfaces touching rather than crossing.

- The intersection tangent `n̂₁ × n̂₂` vanishes; the Newton Jacobian is singular.
- The solution set may be **2-dimensional** (coincident patches) — there is no curve.
- Detection is by a threshold (`TolTangency`) with no correct value.
- In booleans this produces `BOPDS_CommonBlock`s (coincidence) rather than section edges, and
  getting the classification right decides whether the result is a valid shared-face solid or
  a self-overlapping mess.

**This is the single largest source of boolean failures in every B-Rep kernel.**

## 4. Non-isolated solutions generally

Beyond tangency: two collinear edges, an edge lying in a face, a curve coincident with its own
offset. The solution of the equation system is a continuum.

Handled by result types that can express intervals — `IntRes2d_IntersectionSegment`,
`IntTools_CommonPrt`, `IntCurveSurface_IntersectionSegment`, `MathRoot_All`'s null intervals —
and by algorithms whose method produces intervals naturally (interval subdivision rather than
Newton).

## 5. Micro features

Edges, faces or gaps below the tolerance scale.

- `IntTools_ShrunkRange` computes an edge's *working* range after removing the end vertices'
  tolerance spheres. If nothing is left, the edge is "too small"
  (`BOPAlgo_AlertTooSmallEdge`) and cannot be split.
- Faces of negligible area ("spot" and "strip" faces) break classification and meshing;
  `ShapeAnalysis_CheckSmallFace` / `ShapeFix_FixSmallFace` detect and remove them.
- Micro features are usually artefacts of a previous operation or of import, not intent.
  Removing them before a boolean is one of the highest-value preprocessing steps.

## 6. Self-intersecting geometry

- **Wires** self-intersecting in UV: the face's inside/outside is undefined. The most
  damaging single defect; `ShapeFix_Wire::FixSelfIntersection`.
- **Offset curves and surfaces** self-intersect wherever the offset distance exceeds the local
  radius of curvature. `Geom_OffsetCurve`'s header states explicitly that it *may* be
  self-intersecting. Detecting and removing the loops is the core difficulty of offsetting
  (`BRepOffset_MakeLoops`).
- **Solids** self-intersecting: `BOPAlgo_CheckerSI` / `BRepAlgoAPI_Check`. A boolean on a
  self-intersecting argument has undefined behaviour, and OCCT will usually produce garbage
  rather than fail.

## 7. Inflection points and curvature extrema

- The **Frenet frame** flips at an inflection (the normal reverses) and is undefined where
  curvature is zero. This is why sweeping uses `GeomFill_CorrectedFrenet`
  (rotation-minimising) rather than Frenet.
- Offsets degenerate at curvature extrema.
- Fillets change behaviour there.

Several algorithms split their input at these points; `LProp_CurAndInf`,
`LProp_AnalyticCurInf`, `Geom2dLProp_NumericCurInf2d` locate them.

## 8. Continuity breaks

A C0 join inside a "single" curve or surface. Handled *systemically* by the adaptor layer:
`Adaptor3d_Curve::NbIntervals(GeomAbs_C1)` / `Intervals()` report the pieces on which the
required smoothness holds, and every algorithm that needs smoothness processes intervals
separately.

`Adaptor3d_CurveOnSurface` correctly merges the pcurve's discontinuities with the *surface's*
knot lines (via `Adaptor3d_InterFunc`) — a subtlety that is easy to get wrong when
implementing your own adaptor.

## 9. Indirect (left-handed) coordinate systems

A `gp_Ax3` may be left-handed (`Direct() == false`), giving a surface whose `Su × Sv` points
"inward". Legal in OCCT, but several consumers (and STEP, in places) cannot handle it.
`ShapeCustom_DirectModification` "redresses" them by reversing a parametric direction and
fixing every dependent pcurve and orientation.

## 10. Scaling and units

- `TopLoc_Location` cannot hold a **non-uniform** scale (`gp_GTrsf`), so
  `BRepBuilderAPI_GTransform` must rebuild all geometry while `BRepBuilderAPI_Transform` need
  not.
- A **negative** determinant (mirroring) flips orientations; `BRepTools_PurgeLocations`
  strips locations that are negative or non-unit-scale because many algorithms assume neither.
- Tolerances **do not scale automatically**. `BRepTools_TrsfModification` does not adjust
  them; `ShapeCustom_TrsfModification` does. Scaling a model by 1000 without scaling
  tolerances silently makes it 1000× more accurate than it really is.

## 11. Infinite and unbounded geometry

`Geom_Plane`, `Geom_Line`, `Geom_CylindricalSurface`, `Geom_SurfaceOfLinearExtrusion` are
unbounded. `Precision::Infinite()` = `2e100` is the marker, `Bnd_Box` has per-side "open"
flags, and `BRepPrimAPI_MakeHalfSpace` produces a genuinely infinite solid.

Code that reads `Bnd_Box::Get(...)` without checking `IsOpenXmin()` etc. gets `±2e100` and
produces nonsense.

## The general lesson

Every one of these is a place where the *generic* algorithm's assumptions fail, and where the
kernel either has an explicit special case or produces silently wrong results. When reading
OCCT source, the dense, hard-to-follow passages are almost always one of these being handled —
and when debugging, the first question is which of them your input contains.
