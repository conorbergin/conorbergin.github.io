# `BOPDS` — the Boolean Data Structure

`src/ModelingAlgorithms/TKBO/BOPDS/`

The intermediate representation between the intersection phase and the building phase.
Understanding it is understanding OCCT's booleans, because the whole algorithm is
"fill this structure, then read it".

## `BOPDS_DS` — the container

At construction it flattens all argument shapes into **one indexed list of sub-shapes**
(`TopTools_IndexedMapOfShape`-style), so every sub-shape of every argument has a single
integer index. From then on the algorithm talks in indices, never in `TopoDS_Shape`s.

Holds:

| Member | Contents |
|---|---|
| `ShapeInfo(i)` → `BOPDS_ShapeInfo` | Per sub-shape: its `TopAbs_ShapeEnum`, its `Bnd_Box`, the list of its sub-shape indices, flags (`HasBRep`, `IsInterfering`, `HasFlag`). |
| `Ranges` (`BOPDS_IndexRange`) | Which index range belongs to which argument. This is how "is this shape from Object or Tool?" is answered in O(1). |
| `PaveBlocks(i)` | For each edge, its list of `BOPDS_PaveBlock`s. |
| `FaceInfo(i)` → `BOPDS_FaceInfo` | Per face: the pave blocks and vertices classified **IN**, **ON** and **OUT** of it. |
| `Interferences` (`BOPDS_Interf*`) | The typed interference records: `BOPDS_InterfVV`, `InterfVE`, `InterfVF`, `InterfEE`, `InterfEF`, `InterfFF`. |
| `Curves`, `Points` | `BOPDS_Curve` / `BOPDS_Point` — the section results of Face/Face. |
| `ShapesSD` | "Same domain" map: sub-shape → its representative when several coincide. |
| `Images` / `Origins` | old → new and new → old maps, i.e. the history. |

## The central abstraction: paves and pave blocks

This is the idea to take away from `BOPDS`.

**`BOPDS_Pave`** = `(vertex index, parameter on the edge)`.
A vertex that sits on an edge, recorded by *where* on the edge it sits.

**`BOPDS_PaveBlock`** = two adjacent paves on the same edge = **one piece of a split edge**.

So an edge that gets cut in three places is not immediately split into four `TopoDS_Edge`s.
It is represented as a list of pave blocks — a purely numeric description of the future
splits. The actual edges are materialised once, at the end, by `MakeSplitEdges`.

Why this matters:

- Splits accumulate from *several* independent interferences (V/E, E/E, E/F) and must be
  merged consistently. Doing that on parameters is trivial; doing it on already-built edges
  is a nightmare of re-splitting and tolerance drift.
- The original edge's geometry is never re-approximated. Every pave block references the
  *same* 3D curve with a different parameter range, so all the splits stay exactly on the
  original curve.
- Sorting paves by parameter gives the split order for free.

`BOPDS_PaveBlock` also caches its own `ShrunkData` — the pave block's parameter range shrunk
by the end vertices' tolerances, plus the corresponding bounding box. The **shrunk range** is
what interference tests actually use, so that an edge is not reported as intersecting a face
merely because its endpoint vertex (which is already known to be there) has a big tolerance
sphere. Edges too short to have a valid shrunk range trigger `BOPAlgo_AlertTooSmallEdge`.

## `BOPDS_CommonBlock` — coincidence

When two pave blocks are **geometrically coincident within tolerance**, or a pave block lies
**on a face**, that fact is recorded as a `BOPDS_CommonBlock` grouping them.

```
CommonBlock:
   pave blocks: [PB from edge 12, PB from edge 47, PB from edge 91]
   faces:       [face 5, face 8]
```

The first pave block (the one whose original edge has the smallest index) is designated the
**real** pave block; the others are aliases of it. This is how OCCT handles the extremely
common case of two solids sharing a whole face or edge: rather than producing two nearly
identical edges and hoping downstream code merges them, the coincidence is decided once, in
the DS, and the result uses a single shared edge.

Getting this right is most of what makes a boolean produce a *valid* (properly shared) solid
rather than a visually-correct but topologically-disconnected one.

## `BOPDS_FaceInfo` — the state records

For each face, three sets:

- **IN** — pave blocks and vertices strictly inside the face's boundary.
- **ON** — those lying on the face's boundary.
- **OUT** — those outside.

Computed once during the intersection phase (by 2D classification of the pcurves against the
face's wires, via `BRepTopAdaptor_FClass2d`). The building phase then does *no* geometric
classification for these — it reads the sets. That is the payoff of the two-phase split.

## `BOPDS_Iterator` / `BOPDS_IteratorSI` / `BOPDS_SubIterator`

The **broad phase**. Rather than testing all pairs, the iterator uses a bounding-volume tree
(`BOPTools_BoxTree`, built on `BVH_BoxSet`) over all sub-shapes' boxes and yields only the
pairs whose boxes overlap, grouped by the type pair being processed
(`Initialize(TopAbs_VERTEX, TopAbs_EDGE)` etc.).

`BOPDS_IteratorSI` is the self-intersection variant: it yields pairs *within* one argument,
which is what `BOPAlgo_CheckerSI` needs.

`BOPDS_Pair`, `BOPDS_CoupleOfPaveBlocks` are the pair record types.

## `BOPDS_Curve` / `BOPDS_Point`

The Face/Face section results before they become edges:
`BOPDS_Curve` holds the `IntTools_Curve` (3D curve + two pcurves), its own pave blocks
(because the section curve itself gets split by the vertices on it), a bounding box, and a
tolerance. `BOPDS_Point` is an isolated section point.

## Reading tip

If you are debugging a boolean, the productive move is to dump the DS state after
`PaveFiller::Perform()` — which interferences were found, which pave blocks exist, which
common blocks were formed — rather than to look at the output shape. Almost every boolean
failure is decided in phase 1 and merely *manifests* in phase 2.
