# `BRepBuilderAPI` and `BRepLib` — Building and Repairing Shapes

`src/ModelingAlgorithms/TKTopAlgo/{BRepBuilderAPI,BRepLib}/`

Two packages with confusingly overlapping content. The rule:

- **`BRepLib_Make*`** — the implementations.
- **`BRepBuilderAPI_Make*`** — thin public wrappers over them, adding the standard
  `IsDone()`/history interface.
- **`BRepLib` (the class)** — static repair/query utilities with no `Make*` counterpart.
  This is the important half.

## `BRepBuilderAPI_MakeShape` — the algorithm base class

Every shape-producing algorithm in OCCT derives from this, so its interface is the
lowest common denominator you can rely on:

```cpp
class BRepBuilderAPI_MakeShape : public BRepBuilderAPI_Command
{
  virtual void Build(const Message_ProgressRange& = {});
  virtual const TopoDS_Shape& Shape() const;      operator TopoDS_Shape() const;
  virtual const TopTools_ListOfShape& Generated(const TopoDS_Shape& S);
  virtual const TopTools_ListOfShape& Modified (const TopoDS_Shape& S);
  virtual bool IsDeleted(const TopoDS_Shape& S);
};
```

`BRepBuilderAPI_Command` supplies `IsDone()` and the `NotDone` flag, and
`Check()` which throws `StdFail_NotDone`.

The `Generated`/`Modified`/`IsDeleted` triple is the history vocabulary described in
`02-modeling-data/05`. **The implicit conversion `operator TopoDS_Shape()` is why
`BRepPrimAPI_MakeBox(10,10,10)` can be passed straight into a boolean** — but it also
returns a reference into a temporary if you are careless.

## The builders

| Class | Notes |
|---|---|
| `MakeVertex` | From a `gp_Pnt`. |
| `MakeEdge` / `MakeEdge2d` | From two points/vertices, a `gp_Lin`/`Circ`/…, a `Geom_Curve` (with optional range), or a `Geom2d_Curve` + surface. `Error()` returns a `BRepBuilderAPI_EdgeError` (`PointProjectionFailed`, `ParameterOutOfRange`, `DifferentPointsOnClosedCurve`, `LineThroughIdenticPoints`, …). |
| `MakeWire` | Accumulates edges; **finds the shared vertices itself** by proximity, which is why order matters and why `Error()` can be `DisconnectedWire`. `Add(wire)` concatenates. |
| `MakeFace` | From a surface (+ optional UV bounds and tolerance), from a wire (planar case — infers the plane), from a face + a wire (adds a hole). `Error()` → `BRepBuilderAPI_FaceError`. |
| `MakeShell` | From a surface, splitting it at C0 discontinuities into several faces. |
| `MakeSolid` | From shells, or by adding shells (holes) to an existing solid. |
| `MakePolygon` | Convenience for polylines; closes on request. |
| `MakeShapeOnMesh` | Builds a B-Rep shape face-per-facet from a triangulation. Shared edges by construction, no same-domain merging. The route from mesh back to B-Rep. |
| `Copy` | Deep copy, optionally without geometry/triangulation (over `BRepTools_CopyModification`). |
| `Transform` | Rigid `gp_Trsf`. **Only changes locations if it can** — O(1). `SetCopy(true)` forces geometry duplication. |
| `GTransform` | Affine `gp_GTrsf`. Must rebuild geometry (a `GTrsf` cannot be a `TopLoc_Location`). |
| `NurbsConvert` | Convert every surface/curve to NURBS (over `BRepTools_NurbsConvertModification`). |
| `FindPlane` | Given edges, find the plane containing them. |
| `Sewing` | **See below.** |
| `FastSewing` | Faster variant restricted to finite, naturally-restricted surfaces. |
| `Collect` | History accumulation helper. |

## `BRepBuilderAPI_Sewing` — joining faces into shells

The operation that turns "a pile of independent faces" (typical of imported STL/IGES/mesh
data) into a connected shell or solid.

Algorithm sketch:

1. Discretise every free edge into points.
2. Bucket the points spatially (`NCollection_CellFilter`) to find candidate coincident edge
   pairs within `tolerance`.
3. For each candidate pair, check they are coincident **along their whole length**, not just
   at the ends.
4. Merge: keep one edge, make the other's face reference it, add the missing pcurve
   (`BRepLib::BuildCurve2d`), and set the merged edge's tolerance to cover both originals.
5. Assemble the now-connected faces into shells, and closed shells into solids.

Options: `SetTolerance`, `SetFaceMode`, `SetFloatingEdgesMode`, `SetNonManifoldMode`,
`SetSameParameterMode`. Results: `SewedShape()`, `NbFreeEdges()`, `NbMultipleEdges()`,
`NbDegeneratedShapes()`.

Two things to understand:

- **Tolerance choice is everything.** Too small and nothing sews; too large and distinct
  features are merged into one. There is no correct universal value — it must come from the
  data's actual accuracy.
- **The merged edges get inflated tolerances**, permanently, and those inflated tolerances
  are what makes subsequent booleans on imported data hard. Sewing is a lossy repair.

## `BRepLib` — the static repair utilities

This is the part that matters most, and the names appear constantly in other algorithms:

| Function | What it does |
|---|---|
| **`BRepLib::SameParameter(shape, tol, forced)`** | Enforce the `SameParameter` flag on every edge: for each edge, measure the deviation between the 3D curve and each pcurve (`BRepLib_ValidateEdge` / `GeomLib_CheckCurveOnSurface`); if it exceeds `tol`, either **raise the edge's tolerance** to cover it or **reapproximate the pcurve** (`Approx_SameParameter`). See `01-foundation/03`. Call this after any operation that touched geometry. |
| **`BRepLib::SameRange(shape)`** | Make all representations of each edge share `[first, last]` by reparametrising the pcurves. |
| **`BRepLib::BuildCurves3d(shape)`** | An edge has pcurves but no 3D curve — build it (`GeomLib::BuildCurve3d`). Common after 2D-driven construction. |
| **`BRepLib::BuildCurve2d` / `BuildPCurveForEdgeOnPlane`** | The inverse: project the 3D curve onto a face's surface to obtain the pcurve (`ProjLib`). |
| `BRepLib::UpdateTolerances(shape, verifyFaceTolerance)` | Recompute every tolerance bottom-up so the `vertex ≥ edge ≥ face` invariant holds, **and shrink where possible**. One of the few things that can *reduce* tolerances legitimately. |
| `BRepLib::UpdateEdgeTolerance`, `UpdateInnerTolerances` | Targeted versions. |
| `BRepLib::EncodeRegularity(shape, angTol)` | Compute, for each edge, the actual continuity between its two faces and store it as a `BRep_CurveOn2Surfaces`. **Fillet and chamfer propagation depend on this being present** — an edge marked `C1` will not get a fillet. |
| `BRepLib::OrientClosedSolid(solid)` | Make a closed solid's faces point outward (checks the sign of the computed volume and reverses if negative). |
| `BRepLib::EnsureNormalConsistency` | Make triangulation normals agree with face orientation. |
| `BRepLib::BoundingVertex` | Vertex covering a set of vertices. |
| `BRepLib::FindValidRange` | The usable parameter range of an edge after tolerance shrinking. |
| `BRepLib::ExtendFace` | Extend a face's surface beyond its boundary — needed by offsets/fillets so that neighbours can be intersected. |
| `BRepLib::ReverseSortFaces`, `SortFaces` | By area — deterministic ordering for reproducibility. |
| `BRepLib::Precision(p)` / `Precision()` | The global default tolerance used by the builders. |

Also:

- **`BRepLib_FindSurface`** — given a set of edges, find a surface (usually a plane) through
  them. This is how `BRepBuilderAPI_MakeFace(wire)` infers its plane, and how many algorithms
  detect "these edges happen to be planar".
- **`BRepLib_FuseEdges`** — detect vertices in a face that serve no purpose (two collinear
  edges meeting smoothly) and merge the edges, removing the vertex. A genuine simplification
  and a cheap win before booleans.
- **`BRepLib_CheckCurveOnSurface` / `BRepLib_ValidateEdge`** — measure the 3D-curve/pcurve
  deviation. `ValidateEdge` offers both a sampled-points method (fast, default) and an exact
  one. This is the *measurement* behind `SameParameter`.
- **`BRepLib_PointCloudShape`** — sample points on a shape's surface at a given density,
  optionally offset along the normal. For simulating scanned data.
- `BRepLib_ToolTriangulatedShape` — compute normals for a face's triangulation.

## A note on `MakeEdge`'s vertex-finding

`BRepBuilderAPI_MakeEdge(C, V1, V2, p1, p2)` and `MakeWire`'s implicit vertex matching use
`Precision::Confusion()` scaled by vertex tolerances. When you build a wire and get
`BRepBuilderAPI_DisconnectedWire`, the usual cause is that the edges' endpoints differ by more
than their tolerances — the fix is to build with explicit shared vertices, not to raise
tolerances afterwards.
