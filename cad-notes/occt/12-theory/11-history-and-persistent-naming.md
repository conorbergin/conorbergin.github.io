# History and the Persistent Naming Problem

A short note on a problem OCCT addresses partially, because it is the main thing standing
between "a geometry kernel" and "a parametric CAD system".

## The problem

You fillet edge 7 of a box, then change the box's height. On rebuild, is the edge you filleted
still "edge 7"? Topological entities have no stable identity across a rebuild — the operation
that produced them ran again and produced *new* `TShape` pointers.

This is the **persistent naming** (or topological naming) problem, and it is genuinely hard:
it is not just an implementation detail, because after a parameter change the "same" face may
have split into two, merged with another, or ceased to exist.

## What OCCT provides: the history vocabulary

`BRepTools_History` and the `BRepBuilderAPI_MakeShape` interface define three relations:

| Relation | Meaning |
|---|---|
| **`Modified(S)`** | The output shapes that **are** `S`, altered — split, retrimmed, tolerance changed. Same dimension, same identity. |
| **`Generated(S)`** | New shapes created **because of** `S` but which are not `S`. A fillet face is generated from an edge; a prism's lateral face is generated from an edge. |
| **`IsDeleted(S)`** | `S` has no image in the result. |

Every API algorithm implements these. `BRepTools_History::Merge` composes two histories, so a
pipeline of operations yields one end-to-end map.

That is the complete extent of the support: **a map from input sub-shapes to output
sub-shapes, per operation.**

## What that is enough for

- **Attribute transfer.** Colours, materials, names attached to faces survive a boolean if you
  walk `Modified`/`Generated` and reattach. This is what XCAF does.
- **Chained operations within one session.** As long as you keep the history objects, you can
  trace a face from input to final result.

## What it is not enough for

- **Rebuild after a parameter change.** The history maps *this* run's inputs to *this* run's
  outputs. Re-running with different parameters produces a new, unrelated history. There is
  no name that survives the change.
- **Selection persistence in a UI.** "The face the user clicked" cannot be stored as a
  `TopoDS_Shape` and looked up after a rebuild.

Applications built on OCCT (FreeCAD, and every commercial user) implement their own naming
scheme on top — typically some combination of geometric matching, generation-history paths,
and heuristics. There is no standard answer and every implementation has known failure cases.

## Getting `Modified` versus `Generated` right matters

The distinction is not bookkeeping pedantry. If a fillet face is reported as `Modified` from
the edge rather than `Generated`, then attribute transfer will copy the edge's attributes onto
a face, and a downstream consumer that assumes `Modified` preserves dimension will be wrong.

The rule: **`Modified` preserves dimension and identity; `Generated` creates something new of
possibly different dimension.** A vertex generates an edge under a prism; an edge generates a
face; a face generates a solid. A face split by a boolean is `Modified` into several faces.

## What `BRepGraph` adds

The new graph store (`02-modeling-data/07`–`09`) attacks the identity half of the problem
directly:

- **`UID` / `RefUID`** — `(Kind, Counter)` generation-aware identifiers that survive
  compaction, reordering and mutation *within one graph*. `NodeId`/`RefId` are runtime
  addresses; UIDs are persistence anchors.
- **`BRepGraph_VersionStamp`** = `(UID, OwnGen, Generation)`, with `IsStale()` comparing
  `OwnGen`, so you can ask "has this specific entity been directly edited since I last looked?"
- **Split generation counters** distinguishing "this entity changed" from "something below it
  changed" — PLM semantics, where an assembly edit and a part edit are different events.
- **`BRepGraph_LayerHistory`** as a registered layer recording lineage (SplitEdge,
  ReplaceEdgeInWire, AddPCurveToEdge, relation add/remove).
- **Layers with `OnNodeReplaced(old, new)`** — metadata *migrates* across mutations instead of
  being invalidated.

That is a substantially better foundation: stable identity plus cheap change detection plus
automatic metadata migration. It solves identity **within a live graph across mutations**.

It does **not** solve persistent naming across a parametric rebuild, and cannot on its own —
that requires a notion of "the same feature" that lives above the geometry kernel, in whatever
records the modelling intent. But it removes the layer of the problem that was previously
conflated with it.

## Practical guidance

- Always use the history API rather than trying to match shapes geometrically after an
  operation.
- Call `SetToFillHistory(false)` on BOP when you genuinely do not need it — it is not free.
- If you are building a parametric application, design your naming scheme early and
  deliberately; retrofitting one is much worse than choosing a flawed one up front.
- Do not expect `IsSame`/`IsEqual` to be meaningful across operations. They compare
  `TShape` pointers, which every rebuild invalidates.
