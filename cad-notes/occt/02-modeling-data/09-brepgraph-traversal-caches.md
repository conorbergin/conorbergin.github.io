# `BRepGraph` — Traversal, Change Propagation, Layers and Caches

The three subsystems that make the store usable, and the parts most worth stealing ideas from.

---

## 1. Traversal

The design commitment: **traversal yields *occurrences*, not definitions**, and carries the
composed placement with it.

### `BRepGraph_UsagePath`

Identifies one concrete branch by recording, for each step, the visited node plus the
reference entry taken. The step model is uniform — assembly occurrences, compound containers
and topology entities are all just steps. This is what replaces "walk up the parent pointers",
which the graph deliberately does not have for occurrence context.

### `BRepGraph_ChildExplorer` (downward)

```cpp
for (BRepGraph_ChildExplorer anExp(aGraph, BRepGraph_SolidId(0),
                                   BRepGraph_NodeId::Kind::Edge);
     anExp.More(); anExp.Next())
{
  BRepGraph_NodeId anEdge = anExp.Current();
  TopLoc_Location  aLoc   = anExp.Location();     // composed along the branch
}
```

If `Edge[5]` is reachable through both `Face[0]` and `Face[1]`, **it is visited twice**, with
different paths — same semantics as `TopExp_Explorer` re-yielding shared shapes, but here the
path and the composed location/orientation are available (`CurrentUsagePath()`,
`Current().Location`, `Current().Orientation`).

Configuration is consolidated in a `Config` struct (mode, target kind, avoid kind, emit flag,
accumulate-location/orientation, start location/orientation). The README says to extend
`Config` rather than add constructor overloads — a reasonable convention to follow.

Can start from a `Product` and descend through assembly occurrences into topology. It must
walk *through* intermediate `Product`/`Occurrence` nodes rather than shortcut to topology,
which is what keeps placements correct.

### `BRepGraph_ParentExplorer` (upward)

The query `TopoDS` cannot answer cheaply. Composes `ChildRef::LocalLocation` and
`OccurrenceRef::LocalLocation` along the explicit path.

### `BRepGraph_RelatedIterator` (sideways, one level)

Yields immediate neighbours tagged with a `RelationKind`:
`BoundaryEdge`, `AdjacentFace`, `OuterWire`, `ReferencedByFace`, `IncidentVertex`,
`WireCoEdge`, `OwningFace`, `IncidentEdge`, `ParentEdge`, `SeamPair`.

```cpp
for (BRepGraph_RelatedIterator anIt(aGraph, BRepGraph_NodeId(aFaceId)); anIt.More(); anIt.Next())
{
  auto aNeighbour = anIt.Current();
  auto aRel       = anIt.CurrentRelation();   // e.g. AdjacentFace
}
```

This is the "semantic adjacency" query — in `TopoDS` you would build an ancestor map and
then hand-write the two-hop walk. Connected components are done on demand with
`ParentExplorer`/`ChildExplorer`; there is deliberately **no packaged `SubGraph` container**.

Also: `BRepGraph_Iterator`, `RefsIterator`, `DefsIterator`, `ReverseIterator`,
`ProductIterator`, `OccurrenceIterator`, `LayerIterator`, `CacheIterator`.

---

## 2. Change propagation — the split-generation model

Every `BaseDef` carries two counters (plus a wave guard):

| Counter | Incremented when | Consumed by |
|---|---|---|
| `OwnGen` | the entity's **own** fields change (tolerance, point, flags, surface, …) | `VersionStamp`, PLM-style staleness |
| `SubtreeGen` | own data **or any descendant's** data changes | cache freshness, shape-cache validation |

`BaseRef` and `BaseRep` carry only `OwnGen`.

On a direct mutation through a `MutGuard`:

1. `++OwnGen; ++SubtreeGen` on the mutated entity;
2. `propagateSubtreeGen()` walks **upward** via relation tables
   (Vertex → Edge → Wire → Face → Shell → Solid);
3. each parent gets `++SubtreeGen` **only** — its own data didn't change;
4. `LastPropWave` compared against the storage-wide wave counter prevents exponential
   re-visits on diamond topologies (a vertex shared by many edges shared by many faces…).

Propagation is **mutex-free**: no locks, no shape-cache clears, no layer dispatch on the hot
path. The README quotes ~4 cycles per parent on an M1.

### Why two counters

Because "did *this face* change?" and "is my cached bounding box of this solid still valid?"
are different questions. A `VersionStamp` = `(UID, OwnGen, Generation)`; `IsStale()` compares
`OwnGen`, so **a parent's stamp is not stale when a child changes** — matching PLM semantics
where a direct edit to an assembly is distinct from an edit to a part inside it. Caches, by
contrast, key on `SubtreeGen` and *are* invalidated by descendant changes.

This is a clean separation that the classic `TopoDS` model simply cannot express.

### Deferred mode

`BRepGraph_DeferredScope` (RAII over `BeginDeferredInvalidation()`/`EndDeferredInvalidation()`)
wraps batch mutations — sewing, `SameParameter` enforcement, compaction loops:

- inside the scope, `markModified()` just appends to a list; no propagation;
- at scope exit, one BFS upward propagation plus a batched layer dispatch.

It batches *invalidation* only — concurrent `Mut*()` calls still need external
synchronisation.

### Shape cache

`BRepGraphInc_Storage::myCurrentShapes` holds
`CachedShape { TopoDS_Shape Shape; uint32_t StoredSubtreeGen; }`. Validated lazily: if
`StoredSubtreeGen != entity.SubtreeGen`, rebuild. Protected by a shared mutex.

---

## 3. Extensibility: Layers vs Cache Registry

Two registries, both GUID-keyed, with a clean rule for which to use.

### Layers (`BRepGraph_Layer`, `BRepGraph_LayerRegistry`)

**Persistent domain metadata** — colours, materials, names, layer groups. Data that *cannot*
be recomputed and must migrate across mutations.

- Identity is a `Standard_GUID`; `Name()` is display-only.
- Storage is internal maps owned by the layer, keyed by `NodeId`, `RefId`, `RepId` or
  `ItemId`.
- Lifecycle callbacks are the extension point:
  `OnNodeRemoved(node)` (drop), `OnNodeReplaced(old, new)` (**migrate**), `OnCompact(remap)`
  (remap indices), `OnNodeModified`/`OnNodesModified`, `OnRefRemoved`/`OnRepRemoved`,
  `OnRefModified`/`OnRefsModified` (subscribed via a `SubscribedRefKinds()` bitmask).
- Graphs start with **zero** layers; you register explicitly:
  `LayerRegistry().RegisterLayer(new BRepGraph_LayerTopoSupplement());`
  and look up with `Find<T>()` / `Ensure<T>()` / `Find(guid)`.

Shipped layers:

| Layer | Purpose |
|---|---|
| `BRepGraph_LayerHistory` | Records lineage (SplitEdge, ReplaceEdgeInWire, AddPCurveToEdge, relation add/remove) for downstream attribute transfer. Registered as an ordinary layer — `Ensure<>` it when an operation should record history, `Find<>` it when history is optional. |
| `BRepGraph_LayerLock` | Ownership of definitions/refs/reps. Public state is an `IsOwned` flag on the item; the typed owner GUID lives in the layer. **Mutation entry points reject owned items.** |
| `BRepGraph_LayerDeferred` | Provider-neutral base for postponed loading. Format-specific subclasses register representation records and let the lock layer own those items until the provider loads them. |
| `BRepGraph_LayerTopoSupplement` | Runtime-only preservation of supplemental `TopoDS` topology that must survive `TopoDS → Graph → TopoDS` round-trips without becoming core topology. Owners: Vertex, Edge, Face, Solid — **not Shell**, because live `TopoDS_Shell` reconstruction won't accept non-face children. |
| `BRepGraph_LayerParametric` | Parametric data. |

Note the two independent protection mechanisms: `LayerLock` = *persistent ownership*
(who may write this); `MutGuard` = *transient reentrancy* (nobody may hold two guards at once).

### Cache Registry (`BRepGraph_Cache`, `BRepGraph_CacheRegistry`)

**Ephemeral computed values** — bounding boxes, UV bounds, `FClass2d` results, derived
topology state.

- Each concrete cache service owns its own typed storage (dense vectors for hot caches,
  maps for sparse ones) and validates freshness lazily against generation counters.
- Freshness: node entries store `OwnGen` or `SubtreeGen`; ref entries store `OwnGen`;
  layer-derived entries store the source layer's revision.
- Thread safety is per-service policy; hot shared services use `shared_mutex`.
- `ClearAll()` drops values while keeping the services registered.

Shipped: `BRepGraph_CacheDerivedState` (the `Degenerated`/`SameParameter`/closure/outer-wire
computations), `BRepGraph_CacheMesh`.

### The rule

> Data that must **persist and migrate** across mutations → **Layer**.
> Values that can be **recomputed** from entity state → **Cache Registry**.

### Persistence boundary

Persist: topology/assembly defs, refs, reps, UID/RefUID vectors, `OwnGen`, explicitly
persistent layer data.
Do **not** persist: cache values, the reconstructed-shape cache, derived relation tables,
lazy UID lookup maps, deferred-mutation bookkeeping.

---

## 4. Maintenance operations

| Operation | What it does |
|---|---|
| `BRepGraph_Compact` | Removes soft-deleted entries and renumbers indices. Fires `OnCompact(remapMap)` on every layer. **UIDs survive; NodeIds do not.** |
| `BRepGraph_Deduplicate` | Merges structurally identical entities/representations. Uses `GeomHash` for the geometry side. |
| `BRepGraph_Copy` / `BRepGraph_CopyRemap` | Sub-graph copy with id remapping. |
| `BRepGraph_Transform` | Apply a transformation. |
| `BRepGraph_Validate` | Structural invariants (**not** geometric validity). `Mode::Lightweight` for cheap boundary checks on internally-generated graphs; `Mode::Audit` (cross-reference, relation, UID, assembly-cycle checks) for CI and public API boundaries. Returns a `Result` with `Issues`. |
| `ValidateRelations()` | Cross-checks relation tables, sparse incoming maps, coedge endpoints and ref parent/child endpoints against each other. |
| `Editor().CommitMutation()` | Validates relations and active counts; called at the end of Sewing, Compact, Deduplicate and manual batch edits. |
| `BRepGraph_ParallelPolicy` | Controls the parallel population path. |

## Threading model

- Const query paths: designed for concurrent read.
- Shape cache: shared mutex.
- Build: internally parallel (parallel face extraction, sequential registration).
- **Mutation must be externally serialised.**
