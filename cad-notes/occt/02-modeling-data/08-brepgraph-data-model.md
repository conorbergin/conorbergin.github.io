# `BRepGraph` / `BRepGraphInc` — The Data Model

## Identity: four id types

| Type | Form | Role |
|---|---|---|
| `BRepGraph_NodeId` | `(Kind, uint32 Index)` | **Runtime address** of an entity. Invalid = `UINT32_MAX`. Value type, no back-pointer to the graph. |
| `BRepGraph_UID` | `(Kind, uint32 Counter)` | **Persistent identity**. Survives compaction and reordering. `0` = unallocated. |
| `BRepGraph_RefId` | `(Kind, Index)` | Runtime address of a *reference entry* (a typed edge of the incidence graph). |
| `BRepGraph_RefUID` | `(Kind, Counter)` | Persistent identity of a reference entry. |

Plus `BRepGraph_RepId` — a **separate address space for geometry/mesh representations**,
decoupled from topology nodes. And `BRepGraph_ItemId`/`ItemUID`, a union type used by layer
callbacks that need to talk about "any of node / ref / rep".

The rule: **persist UIDs, address with NodeIds.**

### Compile-time typed ids

```cpp
template <Kind TheKind> struct BRepGraph_NodeId::Typed { ... };
// yielding BRepGraph_FaceId, BRepGraph_EdgeId, BRepGraph_VertexId, ...
```

A `BRepGraph_FaceId` cannot be passed where a `BRepGraph_EdgeId` is expected, but converts
implicitly *to* the untyped `BRepGraph_NodeId`. Cheap safety over a plain integer index.

## Node kinds

```cpp
enum class Kind : int {
  Solid = 0, Shell = 1, Face = 2, Wire = 3, Edge = 4, Vertex = 5,
  Compound = 6, CompSolid = 7,
  CoEdge = 8,          // use of an edge on a face — owns PCurve data
  // 9 reserved
  Product = 10,        // reusable shape definition (part or assembly)
  Occurrence = 11      // placed instance of a product
};
```

**The ordering deliberately does not match `TopAbs_ShapeEnum`.** Don't cast between them.

`IsTopologyKind()` / `IsAssemblyKind()` partition it.

## Entity definitions (`BRepGraphInc_Definition.hxx`)

Every entity derives from `BaseDef`:

```cpp
struct BaseDef {
  uint32_t UID          = 0;   // 0 = not yet allocated; valid UIDs start at 1
  uint32_t OwnGen       = 0;   // ++ only when THIS entity's own fields change
  uint32_t SubtreeGen   = 0;   // ++ when own data OR any descendant changes
  uint32_t LastPropWave = 0;   // diamond guard for upward propagation
};
```

The concrete definitions, which are worth reading side by side with `BRep_TEdge`/`TFace`:

```cpp
struct VertexDef : BaseDef {
  gp_Pnt Point;          // raw point, WITHOUT vertex-in-edge location
  double Tolerance;
};

struct EdgeDef : BaseDef {
  BRepGraph_EdgeCurve3DRepId   Curve3DRepId;      // invalid for degenerate edges
  double                       Tolerance;
  BRepGraph_VertexRefId        StartVertexRefId;
  BRepGraph_VertexRefId        EndVertexRefId;
  BRepGraph_EdgePolygon3DRepId Polygon3DRepId;
};

struct CoEdgeDef : BaseDef {                       // <-- the key structural change
  BRepGraph_WireId  ParentWireId;
  BRepGraph_EdgeId  ChildEdgeId;
  BRepGraph_FaceId  FaceId;                        // invalid for free wires
  ParityOrientation Orientation = TopAbs_FORWARD;  // relative to the parent edge
  BRepGraph_CoEdgeCurve2DRepId      Curve2DRepId;
  BRepGraph_CoEdgePolygon2DRepId    Polygon2DRepId;
  BRepGraph_CoEdgePolygonOnTriRepId PolygonOnTriRepId;
};

struct FaceDef : BaseDef {
  BRepGraph_FaceSurfaceRepId       SurfaceRepId;
  BRepGraph_FaceTriangulationRepId TriangulationRepId;
  double                           Tolerance;
};

struct WireDef  : BaseDef {};   // closure derived, not stored
struct ShellDef : BaseDef {};   // closure derived, not stored
struct SolidDef : BaseDef {};
struct ProductDef : BaseDef {};                     // no location, no orientation
struct OccurrenceDef : BaseDef { BRepGraph_NodeId ChildNodeId; };
```

### What changed vs `TopoDS`/`BRep`, concretely

1. **`CoEdge` is a node.** `TopoDS` has no object for "edge as used by face F"; the pcurve is
   found by scanning `BRep_TEdge::myCurves` for a `BRep_CurveOnSurface` whose surface and
   location match `F`. Here it is an explicit node with an explicit `FaceId`, `ChildEdgeId`
   and its own `Curve2DRepId`. **Wires reference coedges, not edges.**

   Seam edges: two coedges on the same face with opposite orientation, queryable via
   `BRepGraph_Tool::CoEdge::SeamPair`. Compare `BRep_CurveOnClosedSurface`, which packs two
   pcurves into one representation object.

2. **Derived state is not stored.** `Degenerated`, `SameParameter`, `SameRange`, wire closure,
   shell closure are computed from current topology/geometry via
   `BRepGraph_CacheDerivedState`. In `BRep_TEdge` they are bits that can lie.

3. **Definitions carry no location or orientation.** Both live on *reference entries*.
   This is the same instancing idea as `TopLoc_Location` on the shape triple, made explicit.

4. **Representations are separately addressed.** `RepId` is its own id space:
   `FaceSurfaceRep`, `EdgeCurve3DRep`, `CoEdgeCurve2DRep`, `FaceTriangulationRep`,
   `EdgePolygon3DRep`, `CoEdgePolygon2DRep`, `CoEdgePolygonOnTriRep`. Geometry can be shared
   and deduplicated independently of topology.

## Reference entries — the typed edges

7 ref kinds: `Shell`, `Face`, `Wire`, `Vertex`, `Solid`, `Child`, `Occurrence`,
with typed wrappers `BRepGraph_FaceRefId` etc.

```cpp
struct BaseRef { RefId Id; uint32_t OwnGen; bool IsRemoved; };
// topology refs add: typed parent id, typed child id, Orientation
// ChildRef and OccurrenceRef additionally carry: TopLoc_Location LocalLocation
```

So `(parent, child, orientation, location)` is a first-class record. Parent definition
containers are the canonical owner lists.

`BRepGraph_MutGuard<T>` is the unified RAII mutation guard covering both `BaseDef` and
`BaseRef` hierarchies. Acquiring a second guard on the same item **throws** — transient
reentrancy protection, independent of the persistent ownership model in
`BRepGraph_LayerLock`.

## Assembly model

```
Product ──OccurrenceRef(LocalLocation)──► Occurrence ──ChildNodeId──► Product | topology root
```

- `ProductRelations` holds ordered `OccurrenceRefIds` owned by the parent product.
- A **part** product has one occurrence whose `ChildNodeId` is a topology root.
- An **assembly** product has occurrences pointing at other products.
- Shared products placed at several locations get **distinct occurrence refs** and therefore
  distinct traversal paths — the structure is a DAG and traversal is path-based, so there
  are no stored parent-occurrence pointers to keep consistent.

Uniformity is the point: `aGraph.Shapes().Add(aBox)` creates one Product owning one
shape-root Occurrence whose `ChildNodeId` is `Solid(0)`. A single box and an imported
500-part assembly traverse identically.

`ShapesView::Options::CreateAutoProduct` (default true) controls whether that wrapper Product
is created; XCAF-style callers that manage Products themselves set it false.

## Storage (`BRepGraphInc_Storage`)

Owns: topology entity tables, assembly entity tables, representation tables, reference entry
tables, central relation tables + sparse incoming relation maps, **`TShape` → `NodeId` map**
(so re-adding a shape you already imported is deduplicated), original-shape map, and per-kind
UID vectors (11 entity kinds + 7 ref kinds).

Also `myCurrentShapes` — the reconstructed-shape cache, storing
`CachedShape { TopoDS_Shape Shape; uint32_t StoredSubtreeGen; }`, validated lazily on read.

Memory: bump-pointer allocation, O(1) bulk release. Layers own their own allocators, so layer
lifetime is not coupled to graph-owned allocator state.

## Population and reconstruction

**Build** (`BRepGraphInc_Populate`):
```
TopoDS input → hierarchy traversal → parallel face extraction
             → sequential registration + dedup → post-passes
             → relation finalization → IsDone
```

**Reconstruct** (`BRepGraphInc_Reconstruct`):
```
node request → cache hit? → yes: return cached
                          → no:  kind dispatch → build shape → bind cache
```
