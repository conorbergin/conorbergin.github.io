# Hidden Line Removal — `HLRBRep`, `HLRAlgo`, `Contap`, `HLRTopoBRep`

`src/ModelingAlgorithms/TKHLR/` (~35 kLOC)

HLR produces the 2D line drawing of a 3D shape as seen from a viewpoint, with hidden portions
identified. It matters here for two reasons beyond drafting: it contains **silhouette
computation** (`Contap`), which is a genuinely interesting geometric problem, and its
1D-interval machinery (`Intrv`) is a clean piece of design.

## Two algorithms, and the choice between them

| | `HLRBRep_Algo` (exact) | `HLRBRep_PolyAlgo` (polyhedral) |
|---|---|---|
| Input | Exact B-Rep geometry | Triangulations |
| Output | Exact 2D curves | Polylines |
| Speed | Slow | Fast |
| Robustness | Fragile on complex models | Robust |
| Use | Drawing production | Interactive preview |

Both derive from a common structure; `HLRAlgo_PolyAlgo`, `HLRAlgo_PolyData`,
`HLRAlgo_PolyHidingData`, `HLRAlgo_PolyInternalData/Node/Segment` support the polyhedral one.

## The algorithm, exact version

### 1. Project

`HLRBRep_Curve` — "defines a 2D curve by projection of a 3D curve on a plane with an optional
perspective transformation". `HLRBRep_Surface`, `HLRBRep_CurveTool`, `HLRBRep_SurfaceTool`,
`HLRBRep_BCurveTool`, `HLRBRep_BSurfaceTool` supply the adaptor-style access in projected
space, so all subsequent work is 2D.

`HLRAlgo_Projector` holds the projection (orthographic or perspective) and the focus.

### 2. Compute the outlines

Two kinds of edge appear in the drawing:

- **Real edges** of the shape.
- **Silhouettes** ("outlines", "apparent contours") — curves on a *smooth* face where the
  surface normal is perpendicular to the view direction. A sphere has no edges at all but
  draws as a circle.

The silhouette condition is:

```
n̂(u,v) · d̂(u,v) = 0
```

where `d̂` is the view direction (constant for orthographic, `P(u,v) − eye` for perspective).
That is **one equation in two unknowns** — exactly the implicit-∩-parametric case from
`04-intersection`, and `Contap` solves it with the same machinery:

| Class | Role |
|---|---|
| `Contap_SurfFunction` | The function `F(u,v) = 0` above, as a `math_FunctionSetWithDerivatives`. |
| `Contap_ContAna` | **Closed-form contours for quadrics.** The silhouette of a sphere is a circle; of a cylinder, two lines; of a cone, two lines through the apex. Exact, like `IntAna`. |
| `Contap_Contour` | The driver: analytic where possible, otherwise march. |
| `Contap_TheIWalking`, `Contap_TheIWLineOfTheIWalking` | Marching — instantiations of `IntWalk_IWalking`. |
| `Contap_ArcFunction` | Where the contour crosses the face's boundary arcs (starting points). |
| `Contap_Point`, `Contap_Line` | Results, with the same vertex/transition vocabulary as `IntPatch`. |
| `Contap_SurfProps` | Normal and its derivatives. |

`HLRTopoBRep_OutLiner`, `HLRTopoBRep_Data`, `HLRTopoBRep_DSFiller`, `HLRTopoBRep_VData`
insert the computed outlines into the topological data structure as new edges, so the rest of
the algorithm treats them uniformly with real edges.

`HLRAppli_ReflectLines` is the same silhouette machinery repurposed: given a view direction,
compute the **reflect lines** (isophotes / highlight lines) of a shape. A styling and
surface-quality-inspection tool, exposed independently of HLR.

### 3. Hide

For every (edge, face) pair, determine which parameter intervals of the edge are behind the
face.

```
HLRBRep_Data          the working structure: EdgeData, FaceData, per-edge status
HLRBRep_EdgeData      one edge, its projected curve, and its hidden/visible intervals
HLRBRep_FaceData      one face, its projected outline, its "hiding" role
HLRBRep_Hider         the driver
HLRBRep_FaceIterator, HLRBRep_EdgeIList, HLRBRep_EdgeInterferenceTool
HLRBRep_EdgeFaceTool  UV coordinates at a parameter, and the SIGNED CURVATURE
HLRBRep_AreaLimit     a vertex on the edge with the state to its left and right
```

The per-edge state is a partition of its parameter range into intervals labelled
visible/hidden. Each (edge, face) test contributes intervals which are then combined —
this is what `Intrv` (`Intrv_Interval`, `Intrv_Intervals`, `Intrv_Position`, see
`04-intersection/05`) exists for: union, intersection and subtraction of 1D intervals with
tolerance.

The 2D intersections between projected curves use `HLRBRep_CInter` — an instantiation of the
`IntRes2d`/`IntCurve` generics over `HLRBRep_Curve`. The many
`HLRBRep_TheXxxOfTheIntPCurvePCurveOfCInter` headers are that instantiation's expansion.

`HLRAlgo_Interference`, `HLRAlgo_Intersection`, `HLRAlgo_Coincidence`, `HLRAlgo_EdgeStatus`,
`HLRAlgo_EdgeIterator`, `HLRAlgo_EdgesBlock` carry the results.
`HLRAlgo_Intersection` stores "a parameter and a state (`ON` = on the face, `OUT` = above
it, `IN` = under it)". `HLRAlgo_Coincidence` handles the tangential case where an edge lies
exactly on a face's projected boundary.

### 4. Extract

`HLRBRep_HLRToShape` filters the results into `TopoDS_Shape`s by category:

- visible / hidden,
- sharp edges, smooth edges, outlines, isoparametric lines,
- `Compound(...)` per category, or `CompoundOfEdges` with flags.

`HLRBRep_ShapeBounds`, `HLRBRep_ShapeToHLR`, `HLRBRep_PolyHLRToShape`, `HLRBRep_BiPoint`,
`HLRBRep_BiPnt2D` support this. `HLRBRep_Algo`/`HLRBRep_InternalAlgo` are the top-level
drivers; `HLRBRep_PolyAlgo` the polyhedral one.

## Why this is worth a read

- **`Contap` is the cleanest example of the "analytic fast path + marching fallback"
  pattern** in the codebase — smaller than `IntPatch` and doing one thing.
- The silhouette equation `n · d = 0` recurs in shading, in draft-angle analysis
  (`Draft`/`BRepOffsetAPI_DraftAngle` asks the same question with a different `d`), and in
  moldability checking.
- The visible/hidden interval algebra is a clean separation of "compute interferences" from
  "combine them", the same two-phase structure as BOP.

## Caveat

`HLRBRep_Algo` (the exact one) is old, slow and fragile on large models. For anything
interactive, use `HLRBRep_PolyAlgo` on a triangulation. For anything production-critical,
expect to handle failures.
