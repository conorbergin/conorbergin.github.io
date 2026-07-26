# The Legacy Boolean Engine — `TopOpeBRep*`

`src/ModelingAlgorithms/TKBool/{TopOpeBRep,TopOpeBRepDS,TopOpeBRepBuild,TopOpeBRepTool}/`
— roughly **110 kLOC**, about a quarter of all `ModelingAlgorithms` code.

## Status

**Superseded as a boolean engine.** `BOPAlgo`/`TKBO` is the boolean engine. Do not read
`TopOpeBRep*` to learn how OCCT does booleans, and do not call it in new code.

The old API classes (`BRepAlgo_Fuse`, `BRepAlgo_Cut`, `BRepAlgo_Common`, `BRepAlgo_Section`,
`BRepAlgo_BooleanOperation`) **have already been deleted** from master. `BRepAlgo` today
contains only six headers, none of them boolean operations — see below. So the "one-letter
difference means legacy vs modern" trap that older documentation warns about no longer
applies to booleans.

## Who still depends on it

Checked against master; the complete list of packages outside `TopOpeBRep*` that reference it:

| Consumer | Nature of the dependency |
|---|---|
| **`TKFillet`** — `ChFi3d`, `ChFiKPart`, `FilletSurf`, `BRepFilletAPI` | **Real and structural.** The 3D fillet builder uses `TopOpeBRepDS_DataStructure` / `TopOpeBRepDS_HDataStructure` as its *own* working data structure for interferences, and `TopOpeBRepBuild_HBuilder` to reconstruct the filleted shape. This is why the legacy code cannot be deleted. |
| `BRepAlgo_FaceRestrictor` | Uses `TopOpeBRepBuild` to rebuild a face from wires. |
| `IntPatch` | Only *comments* and a couple of compatibility flags — `IntPatch_Intersection` and `IntPatch_ImpImpIntersection` carry parameters annotated "for compatibility with TopOpeBRep package; shall be deleted after deleting TopOpeBRep". |
| `Draw/TKTopTest/BRepTest` | Test commands. |

So the dependency that keeps ~110 kLOC alive is essentially **the fillet algorithm**, which
was written against the old DS and never ported.

## What the four packages were

The architecture is recognisably the same two-phase design as `BOPAlgo`:

| Package | Role | Modern counterpart |
|---|---|---|
| `TopOpeBRepTool` | Geometric/topological utilities | `BOPTools` |
| `TopOpeBRep` | Intersection phase — `TopOpeBRep_ShapeIntersector`, `_FacesIntersector`, `_EdgesIntersector`, `_PointGeomTool` | `IntTools` + `BOPAlgo_PaveFiller` |
| `TopOpeBRepDS` | The data structure — `_DataStructure`, `_Interference`, `_Curve`, `_Point`, `_Transition`, `_ShapeData`, `_Kind` | `BOPDS` |
| `TopOpeBRepBuild` | Building phase — `_Builder`, `_HBuilder`, `_WireEdgeSet`, `_FaceAreaBuilder`, `_SolidBuilder`, `_ShellFaceSet`, `_Loop`, `_GTopo` | `BOPAlgo_Builder` and the `BuilderArea` family |

Differences that motivated the rewrite, as far as they can be read off the code:

- Interferences keyed by shape rather than by integer index, with heavy handle traffic.
- **No unified pave / pave-block abstraction.** Edge splitting was done ad hoc per
  interference type, and the results had to be reconciled afterwards. The pave block is the
  single biggest conceptual improvement in `BOPDS`.
- Coincidence handling distributed rather than centralised in a `CommonBlock` equivalent.
- No structured error reporting — failures surfaced as exceptions or silently empty results,
  where `BOPAlgo` has typed alerts in a `Message_Report`.
- `TopOpeBRepBuild_Builder` is driven by a `_GTopo` state machine with dozens of cases,
  which made it effectively unmodifiable.

## `BRepAlgo` today — the surviving utilities

`src/ModelingAlgorithms/TKBool/BRepAlgo/` now contains exactly six headers, and they are
**not** legacy — several are actively used by the offset and feature algorithms:

| Class | Purpose |
|---|---|
| `BRepAlgo_NormalProjection` | Project a wire/edge onto a shape along the surface normals. Widely used; no modern replacement. |
| `BRepAlgo_AsDes` | "As-descendant" bookkeeping — which shapes descend from which. Core to `BRepOffset`. |
| `BRepAlgo_Image` | The old→new image map. Used by `BRepOffset`, `BRepFeat`. |
| `BRepAlgo_Loop` | Build wires from a set of edges with constraints. Used by offsets. |
| `BRepAlgo_FaceRestrictor` | Rebuild a face from a new set of wires. |
| `BRepAlgo` | Static utilities (`IsValid`, `ConcatenateWire`, …). |

## Practical advice

- Grepping for how a boolean works: restrict to `TKBO`.
- If you find yourself inside `TopOpeBRepDS_DataStructure`, you almost certainly arrived from
  `ChFi3d` — i.e. you are debugging a **fillet**, not a boolean.
- The one legitimate reason to read `TopOpeBRep*` deliberately is archaeological: comparing it
  with `BOPAlgo` shows clearly why the pave-block and two-phase designs are shaped as they are.
