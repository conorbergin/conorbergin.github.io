# Boolean Operations — Architecture

`src/ModelingAlgorithms/TKBO/` — `BOPDS`, `BOPAlgo`, `BOPTools`, `IntTools`, `BRepAlgoAPI`.
See also `dox/specification/boolean_operations/`, which is unusually thorough.

## The one-sentence summary

OCCT does not implement fuse, cut and common as three algorithms. It implements **one**
algorithm — **General Fuse (GFA)**, which splits every argument by every other argument —
and then each boolean is a *selection* of split parts.

```
                 BRepAlgoAPI_Fuse / Cut / Common / Section / Splitter
                                     │
                     ┌───────────────┴────────────────┐
                     ▼                                ▼
           BOPAlgo_PaveFiller                  BOPAlgo_Builder  (General Fuse)
           "the Intersection phase"                 │
                     │                              ├── BOPAlgo_BOP        (fuse/cut/common)
                     ▼                              ├── BOPAlgo_Section
              BOPDS_DS (the data structure)         ├── BOPAlgo_Splitter
                     ▲                              ├── BOPAlgo_CellsBuilder
                     │                              ├── BOPAlgo_MakerVolume
              IntTools_* (geometric intersection)   └── BOPAlgo_RemoveFeatures
```

Two phases, and the split is strict:

| Phase | Class | Job |
|---|---|---|
| **Intersection** | `BOPAlgo_PaveFiller` | Find *all* geometric interferences between sub-shapes of the arguments and record them in `BOPDS_DS`. Produces new vertices, split edges, and section curves. **No result shape is built.** |
| **Building** | `BOPAlgo_Builder` and subclasses | Using only the recorded interferences, split the faces, assemble them into shells and solids, and select which parts belong to the result. **No geometry is intersected.** |

This separation is the single best structural decision in the package: the numerically fragile
part is isolated, the combinatorial part is deterministic, and one intersection run can serve
several different operations on the same arguments (which is exactly what `CellsBuilder`
exploits).

## Phase 1: `BOPAlgo_PaveFiller` — the intersection phase

Performs pairwise intersection **in a strict order of increasing dimension**:

```
1. Vertex/Vertex
2. Vertex/Edge
3. Edge/Edge
4. Vertex/Face
5. Edge/Face
6. Face/Face
```

The order matters and is not arbitrary. Each step *consumes* the results of the previous ones:
by the time Edge/Face runs, all vertices that will ever exist on those edges are already
known, so the edge is already split into pave blocks. This avoids the classic failure of
computing intersections independently and then discovering they disagree about where a vertex
is.

Each step is a `PerformVV`, `PerformVE`, `PerformEE`, `PerformVF`, `PerformEF`, `PerformFF`
method, followed by `MakeSplitEdges`, `MakeBlocks`, `MakePCurves`, `ProcessDE`,
`RefineFaceInfoOn`.

Options (from `BOPAlgo_Options` and `PaveFiller` itself):

- **Fuzzy value** (`SetFuzzyValue`) — an *additional* tolerance applied to every interference
  test, on top of the shapes' own tolerances. The standard remedy for imported geometry whose
  faces don't quite meet.
- **Glue mode** (`BOPAlgo_GlueShift`, `BOPAlgo_GlueFull`) — declare that coinciding
  sub-shapes are *exactly* coincident, skipping their intersection entirely. Enormous
  speed-up for the common "assemble a mesh of adjacent blocks" case, and it changes the
  result if the declaration is false.
- **Safe processing mode** — do not modify the input shapes (BOP normally updates input
  tolerances in place).
- **Section attributes** (`BOPAlgo_SectionAttribute`) — skip approximation or pcurve
  construction when only the section is wanted.
- **Parallel mode** (`SetRunParallel`), memory allocator, `Message_Report` for alerts.

## Phase 2: `BOPAlgo_Builder` — General Fuse

Given the interferences, build every split part of every argument:

1. `FillImagesVertices`, `FillImagesEdges` — take the split edges from the DS.
2. `BuildSplitFaces` — for each face, take its original wires, replace each edge by its
   splits, add the section edges lying on that face, and rebuild the loops
   (`BOPAlgo_WireSplitter` → `BOPAlgo_BuilderFace`).
3. `FillImagesFaces`, `FillImagesContainers` — propagate to shells/solids.
4. `BuildSplitSolids` — `BOPAlgo_ShellSplitter` groups faces into shells,
   `BOPAlgo_BuilderSolid` assembles shells into solids.
5. `FillInternalShapes` — reinsert internal (embedded) sub-shapes.

Result: a compound of **all** split parts. Every subsequent operation is a filter over this.

### The area/volume builders

`BOPAlgo_BuilderArea` is the abstract root of "assemble bounded regions from a set of
boundaries", with two concrete cases:

- **`BOPAlgo_BuilderFace`** — from a face's surface and a set of edges lying on it, build the
  new faces. In UV space: build all closed loops from the edges (`BOPAlgo_WireSplitter`
  chooses, at each vertex, the next edge by *angle*, taking the leftmost/rightmost turn), then
  determine which loops are outer and which are holes by area sign and containment, then
  assemble faces.
- **`BOPAlgo_BuilderSolid`** — from a set of non-intersecting faces, build solids. Group faces
  into shells by shared edges (`BOPAlgo_ShellSplitter`), classify each shell as a closed
  volume, and nest them: a shell inside another becomes a void of it. Uses
  `BRepClass3d_SolidClassifier` for the containment tests.

Both are usable standalone and both are exactly the "loop assembly by angular sorting +
nesting by classification" algorithm every B-Rep kernel has.

## Phase 3: selection — `BOPAlgo_BOP`

The arguments are divided into **Objects** and **Tools**. Then, for each split part, classify
it relative to the other group and keep or discard:

| Operation | Kept |
|---|---|
| `BOPAlgo_FUSE` | parts of Objects OUT of Tools + parts of Tools OUT of Objects + shared parts (once) |
| `BOPAlgo_COMMON` | parts IN both |
| `BOPAlgo_CUT` | parts of Objects OUT of Tools |
| `BOPAlgo_CUT21` | parts of Tools OUT of Objects |
| `BOPAlgo_SECTION` | the section curves only (`BOPAlgo_Section`) |

The classification uses the `BOPDS_FaceInfo` state records (`IN`/`OUT`/`ON`) computed in
phase 1, not fresh geometric queries — which is why the split is worth having.

## The other builders on top of GFA

| Class | Purpose |
|---|---|
| **`BOPAlgo_Splitter`** | Split a group of shapes by another group, keeping *only* the split Objects (the Tools are not in the result). Unlike CUT, nothing is removed — you get all the pieces. |
| **`BOPAlgo_CellsBuilder`** | The most general form. GFA produces "cells" — the atomic split parts. You then explicitly `AddToResult(objects, tools, material, updateToTolerance)` / `RemoveFromResult` to select **any** combination. Any boolean expression over the arguments becomes a selection of cells. Also supports assigning *materials* to cells and removing internal boundaries between same-material cells. |
| **`BOPAlgo_MakerVolume`** | Given an arbitrary set of shapes (faces, shells, even open ones), intersect them and build **all** the solids they enclose. Answers "what volumes does this soup of surfaces bound?" — used for imprinting and for repairing surface models. |
| **`BOPAlgo_MakeConnected`** | Glue touching shapes so coinciding geometry becomes *topologically shared*. Also computes the "material" adjacency between the resulting parts and can produce the periodic variant. |
| **`BOPAlgo_MakePeriodic`** | Make a shape periodic in X/Y/Z: trim to a period, ensure the opposite faces match, and allow repetition. For lattice/unit-cell modelling. |
| **`BOPAlgo_RemoveFeatures`** | Remove holes, protrusions, fillets: delete the feature faces and extend/reconstruct the adjacent ones to close the gap. Built on the local-modification machinery rather than a plain boolean. |
| **`BOPAlgo_CheckerSI`** | **Self-intersection checker.** Runs the intersection phase of an argument against *itself* (`BOPDS_IteratorSI`) and reports interferences. This is what `BRepAlgoAPI_Check` uses and it is the right pre-flight test before a boolean. |
| **`BOPAlgo_ArgumentAnalyzer`** | Cheaper validity screening: bad types, small edges, self-interference, non-closed solids, curve-on-surface problems. Results in `BOPAlgo_CheckResult`. |

## Status and diagnostics

`BOPAlgo_Options` gives every algorithm a `Message_Report`. Errors and warnings are typed
alert objects (`BOPAlgo_AlertTooFewArguments`, `AlertSelfInterferingShape`,
`AlertTooSmallEdge`, `AlertIntersectionFailed`, `AlertBuilderFailed`,
`AlertSolidBuilderFailed`, `AlertUnableToOrientTheShape`, …), not strings —
so a caller can programmatically distinguish "your input is self-intersecting" from
"my intersection failed". Use `HasErrors()`, `HasWarnings()`, `GetReport()`,
`DumpErrors(ostream)`.

This is genuinely better than most kernels' error reporting and is under-used.
