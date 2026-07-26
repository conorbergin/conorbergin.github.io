# 2D, Curve–Surface, and Discrete Intersection

The remaining `Int*` packages: everything that isn't surface ∩ surface.

---

## 2D curve ∩ curve — `IntCurve`, `Geom2dInt`, `IntRes2d`

Small in code, enormous in importance: **every point-in-face classification and every 2D
boolean on a face's parametric space goes through here.**

### `IntCurve`

Analytic 2D intersections:

- `IntCurve_IntConicConic` — conic ∩ conic in closed form, all pairs
  (line/line, line/circle, circle/ellipse, …), via `IntAna2d_AnaIntersection`. Handles the
  degenerate cases (concentric circles, coincident lines) explicitly, returning
  `IntRes2d_IntersectionSegment`s.
- `IntCurve_IntImpConicParConic` — implicit conic ∩ parametrised conic.
- `IntCurve_IntPolyPolyGen` (`.gxx`) — the polygonal fallback: approximate both curves by
  polygons, find candidate segment pairs, refine.
- `IntCurve_PConic`, `IntCurve_IConic` — the parametric/implicit conic wrappers.

### `Geom2dInt`

Instantiations for `Geom2d`/`Adaptor2d` curves:
`Geom2dInt_GInter` is the general 2D intersector (curve ∩ curve, any types), built on the
`IntRes2d` generics plus `Geom2dInt_TheDistBetweenPCurvesOfTheIntPCurvePCurveOfGInter` (a
`math_FunctionSetWithDerivatives` giving the squared distance between two pcurves — the
Newton refinement).

`Geom2dAPI_InterCurveCurve` is the public wrapper.

### `Geom2dHatch`, `Hatch`, `HatchGen`

Given a set of 2D curves bounding a region and a set of hatch lines, compute the pieces of
each hatch line that fall inside. Used for cross-hatching in drafting, but also — and more
importantly — as a **general 2D trimming utility**: `Geom2dHatch_Hatcher` is how several
algorithms answer "given these boundary curves in UV, which parts of this iso-line are in the
face?". `HatchGen_Domain`, `HatchGen_PointOnHatching`, `HatchGen_IntersectionPoint` carry the
results with their transitions.

---

## Curve ∩ surface — `IntCurveSurface`, `IntCurvesFace`

### `IntCurveSurface`

- Analytic when possible (`IntAna_IntConicQuad`, `IntAna_IntLinTorus`).
- Otherwise: polygonal pre-pass (`IntCurveSurface_ThePolygonOfHInter` against
  `IntCurveSurface_ThePolyhedronOfHInter`, matched by
  `IntCurveSurface_TheInterferenceOfHInter`), then Newton refinement via
  `IntCurveSurface_TheCSFunctionOfHInter` (3 equations `C(t) − S(u,v) = 0`, 3 unknowns) in
  `IntCurveSurface_TheExactHInter`.
- `IntCurveSurface_HInter` is the entry point.
- Results: `IntCurveSurface_IntersectionPoint` (point + `w` on the curve + `(u,v)` on the
  surface + a `IntCurveSurface_TransitionOnCurve`) and `IntCurveSurface_IntersectionSegment`
  (the curve lies *within tolerance of* the surface over an interval — the tangential case).

### `IntCurvesFace`

`IntCurvesFace_Intersector` adds the trimming test: intersect the curve with the face's
*surface*, then classify each hit against the face's wires
(`BRepTopAdaptor_FClass2d`). `IntCurvesFace_ShapeIntersector` does it over a whole shape,
with a bounding-box pre-pass.

**This is the ray-casting primitive**, and therefore the basis of
`BRepClass3d_SolidClassifier` — "is this point inside the solid?" is answered by shooting a
ray and counting crossings with orientation.

---

## Discrete intersection — `IntPolyh`, `Intf`

### `IntPolyh` — surface intersection via triangulation

`IntPolyh_Intersection` is an *API-level* algorithm: intersect two surfaces by intersecting
their triangulations.

- `IntPolyh_Tools` samples each surface into a triangulation
  (`IntPolyh_Point` carries both the 3D point and its `(u,v)`; `IntPolyh_Triangle`,
  `IntPolyh_Edge` form the mesh; `IntPolyh_ArrayOfPointNormal` stores normals).
- `IntPolyh_MaillageAffinage` is the low-level engine (French *maillage* = meshing,
  *affinage* = refinement): build both meshes, box-prune candidate triangle pairs
  (`IntPolyh_Couple`), intersect them, chain the results into
  `IntPolyh_SectionLine`s of `IntPolyh_StartPoint`s.
- Supports **refinement**: triangles near the intersection are subdivided to improve the
  approximation.

Two uses:

1. As a **starting-point provider** for `IntPatch_PrmPrmIntersection` when the surfaces are
   difficult.
2. As a standalone answer when an approximate intersection is acceptable.

Because it is purely discrete it cannot miss an intersection for numerical reasons — but its
accuracy is bounded by the mesh, so it is a *finder*, not a *solver*.

### `Intf` — polygon and polyhedron interference

The lowest-level discrete package:

- `Intf_InterferencePolygonPolygon` (`.gxx`), `Intf_InterferencePolygon2d`,
  `Intf_InterferencePolygonPolyhedron`, `Intf_InterferencePolyhedronPolyhedron`.
- `Intf_SectionPoint`, `Intf_SectionLine`, `Intf_TangentZone` — results.
- `Intf_Tool` — box/segment primitives.

Used by HLR, by `BRepExtrema` proximity, and by the older discrete paths.

### `Intrv` — 1D interval algebra

`Intrv_Interval`, `Intrv_Intervals`, `Intrv_Position`. Union, intersection, subtraction and
classification of 1D intervals with tolerances. Small, and mostly used by **HLR**, where the
whole hidden-line problem reduces to "which parameter intervals of this edge are covered by
that face".

---

## `IntImpParGen`

Generic implicit ∩ parametric in 2D — the 2D analogue of `IntImp`. Instantiated by
`IntCurve` and by `Geom2dInt`. Contains `IntImpParGen_ImpParTool` and the
`Intersector`/`Tool` generics.

---

## Practical summary: which one do I call?

| I want | Use |
|---|---|
| Two `Geom_Surface`s intersected | `GeomAPI_IntSS` |
| Two `Geom2d_Curve`s intersected | `Geom2dAPI_InterCurveCurve` |
| A `Geom_Curve` ∩ a `Geom_Surface` | `GeomAPI_IntCS` |
| A line ∩ a shape (ray casting) | `IntCurvesFace_ShapeIntersector` |
| Two **faces** with tolerances | `IntTools_FaceFace` (see `05-boolean/`) |
| Two **shapes**, giving a section wire | `BRepAlgoAPI_Section` |
| An approximate intersection of hard surfaces | `IntPolyh_Intersection` |
