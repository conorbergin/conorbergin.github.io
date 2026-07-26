# `BRepTools`, `TopExp`, `BRepLProp`, `BinTools` — Shape Utilities, Modification, History, I/O

`src/ModelingData/TKBRep/{BRepTools,TopExp,BRepLProp,BinTools}/`

## `BRepTools` — the static utility class

Bounds and parametrisation:

- `UVBounds(F, umin, umax, vmin, vmax)` — the **UV box of the face's wires**, which is *not*
  the surface's own bounds. Used constantly; also `AddUVBounds` for accumulating.
- `OuterWire(F)` — determines the outer wire by UV area sign.
- `Update(shape)` — recompute stored bounding boxes/flags after edits.
- `Clean(shape)`, `CleanGeometry`, `RemoveInternals` — drop triangulations/polygons/internal
  sub-shapes. `Clean` before writing a `.brep` unless you want megabytes of mesh.
- `Triangulation(shape, defl)` — is a mesh present and fine enough?
- `OrientedBoundingBox`, `IsReallyClosed(E, F)` (is this edge a seam on this face?),
  `DetectClosedness`, `EvalAndUpdateTol`.

I/O: `Write(shape, ostream)` / `Read(shape, istream, builder)` — the `.brep` ASCII format,
plus `Dump`. Backed by `BRepTools_ShapeSet` (which extends `TopTools_ShapeSet` with the
geometry tables: `GeomTools_CurveSet`, `SurfaceSet`, `Curve2dSet`).

## Shape modification: `BRepTools_Modification` + `Modifier`

**The generic "rebuild a shape with changed geometry, preserving topology" engine.** You
subclass `BRepTools_Modification` and answer, per sub-shape:

```cpp
bool NewSurface(const TopoDS_Face& F, Handle(Geom_Surface)& S,
                TopLoc_Location& L, double& Tol, bool& RevWires, bool& RevFace);
bool NewCurve  (const TopoDS_Edge& E, Handle(Geom_Curve)& C, TopLoc_Location& L, double& Tol);
bool NewPoint  (const TopoDS_Vertex& V, gp_Pnt& P, double& Tol);
bool NewCurve2d(const TopoDS_Edge& E, const TopoDS_Face& F, ..., Handle(Geom2d_Curve)& C, ...);
bool NewParameter(const TopoDS_Vertex& V, const TopoDS_Edge& E, double& P, double& Tol);
GeomAbs_Shape Continuity(...);
```

Returning `false` means "unchanged, share the original". `BRepTools_Modifier::Perform` then
walks the shape bottom-up, builds new sub-shapes only where something changed, and maintains
the old→new map (`ModifiedShape`). **`RevWires`/`RevFace` handle the case where the new
surface has an opposite orientation** — e.g. a mirrored geometry.

Provided subclasses:

| Class | Purpose |
|---|---|
| `BRepTools_TrsfModification` | Apply a `gp_Trsf` by actually transforming geometry (rather than by location). |
| `BRepTools_GTrsfModification` | Apply a `gp_GTrsf` (affine) — **must** rebuild, since a `GTrsf` can't be a location. |
| `BRepTools_NurbsConvertModification` | Convert every analytic surface/curve to NURBS. This is `BRepBuilderAPI_NurbsConvert`. |
| `BRepTools_CopyModification` | Deep copy including/excluding geometry and triangulation. |

This is a genuinely reusable extension point — if you need "same topology, different
geometry", this is the sanctioned way rather than rebuilding by hand.

## Shape substitution: `BRepTools_ReShape`

Different problem: replace/remove *sub-shapes* (not just their geometry), then rebuild the
parents.

```cpp
Handle(BRepTools_ReShape) aRS = new BRepTools_ReShape();
aRS->Replace(oldEdge, newEdge);
aRS->Remove(badFace);
TopoDS_Shape aResult = aRS->Apply(aShape);
```

Two-phase: record requests, then `Apply` rebuilds bottom-up. `ModeConsiderLocation` controls
whether locations participate in matching. **The entire shape-healing stack
(`ShapeFix_*`, `ShapeUpgrade_*`) is built on `ReShape`** — that is how a fix deep inside a
solid propagates outward to the containing shell and solid.

`BRepTools_Substitution` is a simpler older variant (one shape → several).
`BRepTools_Quilt` glues faces at bound edge pairs and reconstructs shells (an ancestor of
sewing). `BRepTools_PurgeLocations` strips locations with negative determinant or non-unit
scale, which many algorithms cannot handle.

## `BRepTools_History` — the modification-tracking model

The vocabulary that all OCCT algorithms use for "what happened to my input":

| Relation | Meaning |
|---|---|
| **Generated** `Tj ⊆ G(Si)` | `Tj` is a *new* shape created *because of* `Si`, but is not `Si` itself. (A fillet face is generated from an edge; the lateral face of a prism is generated from an edge.) |
| **Modified** `Tj ⊆ M(Si)` | `Tj` *is* `Si`, altered — split, retrimmed, tolerance changed. Same dimension, same identity. |
| **Deleted** `Si ∈ D` | `Si` has no image in the result. |

Every API algorithm exposes `Generated(S)`, `Modified(S)`, `IsDeleted(S)` — defined on
`BRepBuilderAPI_MakeShape` and overridden throughout. `BRepTools_History` is the reusable
container, supporting `Merge` (compose two histories) — which is how a pipeline of operations
produces one end-to-end map.

Getting Generated vs Modified right matters if you are attaching attributes (colours,
materials, names) to faces and want them to survive a boolean.

## `TopExp`

- `TopExp_Explorer` — recursive descent to a shape type, with an optional avoid-type.
  Re-yields shared shapes. `Init(S, toFind, toAvoid)`, `More/Next/Current/Depth/ReInit`.
- `TopExp::MapShapes(S, map)` / `MapShapes(S, type, map)` — unique shapes, 1..N indexed.
- `TopExp::MapShapesAndAncestors(S, typeSub, typeAnc, map)` — **the reverse-adjacency query**.
  Gives you edge→faces, vertex→edges. There are no parent pointers in `TopoDS`, so this
  precomputed map *is* how upward traversal is done.
- `TopExp::MapShapesAndUniqueAncestors` — deduplicated variant.
- `TopExp::FirstVertex(E, CumOri)`, `LastVertex`, `Vertices(E, V1, V2)`, `Vertices(W, V1, V2)`,
  `CommonVertex(E1, E2, V)`.

## `BRepLProp` — local properties on topology

Thin wrappers binding `LProp` (in `TKGeomBase`) to shapes:

- `BRepLProp_CLProps(BRepAdaptor_Curve, U, N, tol)` → `Tangent`, `Normal`, `Curvature`,
  `CentreOfCurvature`.
- `BRepLProp_SLProps(BRepAdaptor_Surface, U, V, N, tol)` → `Normal`, `MinCurvature`,
  `MaxCurvature`, `CurvatureDirections`, `MeanCurvature`, `GaussianCurvature`,
  `IsUmbilic`, `IsCurvatureDefined`.
- `BRepLProp::Continuity(E1, E2, F1, F2)` — the **actual measured** continuity at the junction
  of two edges (as opposed to the declared `BRep_CurveOn2Surfaces` value). Used by healing
  and by fillet propagation.

## `BinTools` — binary shape I/O

Same content as `.brep`, binary. `BinTools::Write/Read`, `BinTools_ShapeSet` (writer),
`BinTools_ShapeReader` (streaming reader that does *not* group objects by type and uses
relative file positions, so it can read lazily). `BinTools_FormatVersion` tracks the on-disk
version — relevant because triangulation storage (single vs double precision, multiple
triangulations per face) changed the format.

`BinTools_IStream`/`OStream` are hand-rolled buffered streams; the format is
position-referenced, so they expose tell/seek.
