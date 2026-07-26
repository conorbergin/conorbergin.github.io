# `BRepGraph` — Why a Second Topology Representation Exists

`src/ModelingData/TKBRep/BRepGraph/` (+ `BRepGraphInc/`) — ~56 kLOC, the single largest
recent addition to OCCT. Both packages have long, well-written `README.md`s; read them.

## What it is

An **incidence-table (arena) graph store for B-Rep**, sitting *beside* the classic
`TopoDS`/`BRep` handle graph, not replacing it. You build one from a `TopoDS_Shape` and
reconstruct `TopoDS_Shape`s out of it:

```cpp
BRepGraph aGraph;
aGraph.Shapes().Add(aSolid);            // populate
// ... query / mutate through views ...
TopoDS_Shape aRes = aGraph.Shapes().Reconstruct(aNodeId);
```

## The complaints about `TopoDS` that motivated it

Each of these is a real, structural limitation of the classic model — worth stating plainly
because they are the same trade-offs every B-Rep kernel faces.

| Problem in `TopoDS`/`BRep` | What `BRepGraph` does |
|---|---|
| **No parent pointers.** Answering "which faces use this edge?" requires `TopExp::MapShapesAndAncestors` over the whole shape — O(n) build, then discard. Do it in a loop and you have accidentally quadratic code. | Explicit relation tables with **incoming** (parent/use) lists. Upward traversal is O(degree). |
| **No stable identity.** A `TopoDS_Shape` is identified by its `TShape` pointer. Any operation that rebuilds the shape (every boolean, every fix) produces new pointers, so external attributes must be re-associated via history maps. | `UID` / `RefUID`: `(Kind, Counter)` generation-aware persistent identity that survives compaction and reordering. `NodeId`/`RefId` are the *runtime* addresses; UIDs are the *persistence anchors*. |
| **Edge-use is implicit.** "This edge, as used by that face, with that pcurve" is buried in `BRep_TEdge`'s representation list, keyed by surface+location. Lookup is a linear scan with a location comparison, and it fails silently if the face moved. | **`CoEdge` is a first-class node** owning its own pcurve. This is a half-edge/winged-edge structure. |
| **No assembly concept.** An assembly is a `TopoDS_Compound` of located shapes; instancing exists but "part" vs "instance" is not modelled. XCAF bolts this on top in a separate document. | `Product` and `Occurrence` are node kinds in the same graph. A DAG, not a tree. |
| **No cheap change detection.** "Has this face changed since I cached its bounding box?" is unanswerable. | Split generation counters (`OwnGen`, `SubtreeGen`) on every entity. |
| **Refcount teardown.** Destroying a large shape walks and decrements millions of handles. Cycles leak (no weak pointers). | Arena tables; O(1) bulk release, no cycles possible (ids, not pointers). |
| **No extension point.** Attaching colours/materials/names means a parallel map keyed by `TopoDS_Shape`, invalidated by every rebuild. | `Layer` plugins with lifecycle callbacks (`OnNodeRemoved`, `OnNodeReplaced`, `OnCompact`, …) that *migrate* their data across mutations. |

The README states the intended use bluntly: *"to make workflows like sewing, healing, compact,
and deduplicate easier to implement and optimize."* Those four are exactly the algorithms that
suffer most from the limitations above.

## Two layers

```
Algorithms
    │
    ▼
BRepGraph            façade: views, explorers, tools, validation
    │
    ▼
BRepGraph_Data       history, caches, relation edge maps
    │
    ▼
BRepGraphInc_Storage entity/assembly/rep/ref tables, relations, UID vectors,
                     TShape→NodeId map, original shapes
```

`BRepGraphInc` is a **deliberately public** low-level API, but using it directly means you
take on maintaining relation tables, UID vectors, active counters, generation counters and
cache invalidation by hand. The façade does all of that. Its README lists the contract
explicitly.

## The view API

All access goes through accessors on a `BRepGraph` instance. This is the map you need when
reading call sites:

| Accessor | Scope |
|---|---|
| `Topo()` | const topology + adjacency queries; grouped helpers `Faces()`, `Edges()`, `Vertices()`, `Wires()`, `Shells()`, `Solids()`, `CoEdges()`, `Compounds()`, `CompSolids()`, `Products()`, `Occurrences()` |
| `Refs()` | reference entries, RefUID lookup, `VersionStamp` for refs, parent→ref vectors |
| `Shapes()` | `Add()` (populate), cached `Shape()`, fresh `Reconstruct()`, `Original()`, `FindNode()` |
| `UIDs()` | UID allocation and active-only lookup |
| `Editor()` | **all** mutation — creation (`VertexOps`/`EdgeOps`/`WireOps`/`FaceOps`… `Add`/`Split`), field-level `Mut*()` RAII guards, removal with orphan pruning, rep creation, `CommitMutation()` |
| `Mesh()` | mesh cache + persistent mesh reps, cache-first with persistent fallback |
| `CacheRegistry()` | GUID-keyed transient computed caches |
| `LayerRegistry()` | GUID-keyed persistent metadata layers |

> **API churn warning.** The README documents an April 2026 change merging `Access()` into
> `Editor()`, and a move from `BRepGraphInc::CoEdgeDef` field access to
> `BRepGraph_Tool::CoEdge` accessors. This package is under active development — treat
> signatures as less stable than the rest of OCCT.

## `BRepGraph_Tool` — the `BRep_Tool` analogue

Centralised geometry access, with nested typed helper classes:

| Helper | Representative methods |
|---|---|
| `Vertex` | `Pnt` (definition frame / with ref location / by ref id), `Tolerance`, `NbEdges` |
| `Edge` | `Tolerance`, `Degenerated`, `SameParameter`, `SameRange`, `IsClosed`, `Range`, `StartVertexId`/`EndVertexId`, `Curve`, `CurveAdaptor`, `CurveOnSurface`, `FindByVertices`, `FindCoEdgeId`, `NbFaces`, `IsManifold`, `IsBoundary`, `IsSeamOnFace` |
| `CoEdge` | `Orientation`, `IsReversed`, `EdgeOf`, `FaceOf`, `SeamPair`, `IsSeam`, `PCurve`, `PCurveAdaptor`, `UVPoints`, `Range` |
| `Face` | `Tolerance`, `OuterWire`, `Surface`, `SurfaceAdaptor`, `NbWires`, `Bounds` |
| `Wire` | `IsClosed`, `NbCoEdges`, `NbDistinctEdges`, `FaceOf`, `IsOuter` |
| `Shell` | `IsClosed`, `NbFaces` |

Note that `Degenerated`, `SameParameter`, `SameRange`, wire/shell closure and face outer-ness
are **derived queries computed from current state**, not stored flags (they are cached in
`BRepGraph_CacheDerivedState`). That is a deliberate divergence from `BRep_TEdge`, where those
are stored bits that can go stale.

## Adoption status — read this before over-investing

`BRepGraph` is new infrastructure. As of this snapshot, the classic `TopoDS`/`BRep` model is
still what every shipping modelling algorithm (BOP, fillets, offsets, meshing, healing) reads
and writes. `BRepGraph` is a parallel representation you populate from, and reconstruct to,
`TopoDS`.

So: study it to understand where OCCT is *going* and as a well-documented example of modern
B-Rep store design. Do not assume an algorithm you are debugging goes through it.
