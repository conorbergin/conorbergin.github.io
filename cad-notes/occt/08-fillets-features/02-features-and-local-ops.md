# Features and Local Operations — `BRepFeat`, `LocOpe`

`src/ModelingAlgorithms/TKFeat/`

## The idea: local operations

The header of `BRepFeat_Gluer` and `BRepFeat_SplitShape` states the motivating contrast:

> In a **global** operation you would first construct the shape you want to add to the base
> object, then perform a boolean. In a **local** operation you specify the constituents of the
> base shape which are to be affected, and the operation works only there.

The advantages are real:

- **Cheaper.** A boolean intersects everything against everything; a local operation
  intersects the feature against a named set of faces.
- **More robust.** The parts of the shape you did not name are untouched, byte for byte —
  no tolerance inflation, no re-approximated edges.
- **Better history.** The correspondence between input and output is explicit rather than
  reconstructed.

The cost is that the caller must supply the correct "from" and "until" faces, and the
operation gives wrong answers rather than failing if they are wrong.

## `BRepFeat` — form and mechanical features

Two families, per the terminology in `BRepFeat.hxx`:

### Form features (depressions and protrusions)

Built by sweeping a base profile and either adding material or removing it.

| Class | Feature |
|---|---|
| `BRepFeat_MakePrism` | Extruded boss or pocket. |
| `BRepFeat_MakeRevol` | Revolved boss or groove. |
| `BRepFeat_MakeDPrism` | **Draft prism** — an extrusion with a draft angle, i.e. a tapered pocket/boss. |
| `BRepFeat_MakePipe` | Feature swept along a path. |
| `BRepFeat_MakeCylindricalHole` | Drilled hole, with a dedicated fast path (`Perform`, `PerformThruNext`, `PerformUntilEnd`, `PerformBlind`) and a `BRepFeat_Status` result. |
| `BRepFeat_Form` | The common base. |

The **"from / until"** semantics is the distinguishing API feature:

```cpp
BRepFeat_MakePrism aPrism(aBase, aProfileFace, aSketchFace, aDirection,
                          /*Fuse*/ 1, /*Modify*/ Standard_True);
aPrism.Perform(aUntilFace);        // stop at a face
aPrism.PerformUntilEnd();          // through everything
aPrism.PerformThruNext();          // to the next face encountered
aPrism.PerformFromEnd(aFromFace);  // start at a face
aPrism.PerformUntilHeight(aFace, aHeight);
```

This is the standard parametric-CAD extrude terminology, implemented directly in the kernel
rather than in an application layer.

### Mechanical features (ribs and slots)

| Class | Feature |
|---|---|
| `BRepFeat_MakeLinearForm` | A **rib** (protrusion) or **groove** (depression) along a planar/developable surface, defined by giving thickness to a wire. |
| `BRepFeat_MakeRevolutionForm` | The same, sliding along a revolved face. |
| `BRepFeat_RibSlot` | Common base. |

### The utilities

- **`BRepFeat_SplitShape`** — split faces of a shape by wires/edges lying on them, and edges
  by vertices, rebuilding the containing shape. This is **imprinting**, and it is genuinely
  useful outside features: adding a parting line, marking a region for meshing, etc.
- **`BRepFeat_Gluer`** — glue two shapes by declaring which faces and edges of one correspond
  to which of the other, rather than computing it. When you *know* the correspondence, this is
  far cheaper and more reliable than sewing or a boolean.
- **`BRepFeat_Builder`** — a bridge to the modern boolean engine: it derives from
  `BOPAlgo_BOP` and performs the feature operation using BOP machinery restricted to the
  named sub-shapes. This is how newer `BRepFeat` code avoids the legacy path.

## `LocOpe` — the implementation layer

Lower-level tools that `BRepFeat` composes. Also directly usable.

| Class | Purpose |
|---|---|
| `LocOpe_SplitShape` | The actual splitting engine: cut edges by vertices, faces by wires, rebuild. `BRepFeat_SplitShape` wraps it. |
| `LocOpe_SplitDrafts` | Split a face with a draft-angle plane and taper it. |
| `LocOpe_Prism`, `LocOpe_Revol`, `LocOpe_DPrism`, `LocOpe_Pipe`, `LocOpe_LinearForm`, `LocOpe_RevolutionForm` | Feature-shaped variants of the `BRepSweep`/`BRepFill` primitives, with the extra bookkeeping features need (which faces are the "start"/"end"/"lateral" faces). |
| `LocOpe_CurveShapeIntersector`, `LocOpe_CSIntersector` | Intersect an axis or circle with a shape's faces — how "until the next face" is resolved. `LocOpe_PntFace` is one hit. |
| `LocOpe_Gluer`, `LocOpe_GluedShape` | The gluing engine. |
| `LocOpe_FindEdges`, `LocOpe_FindEdgesInFace` | Match edges between two shapes by geometry — the correspondence-finding used by gluing. |
| `LocOpe_BuildShape`, `LocOpe_BuildWires` | Assemble faces into a shape / edges into wires. |
| `LocOpe_Generator`, `LocOpe_GeneratedShape` | History of what generated what. |
| `LocOpe_WiresOnShape` | Project/place wires onto a shape's faces, ready for splitting. **The tool behind imprinting a sketch onto a solid.** |
| `LocOpe_SplitDrafts`, `LocOpe_Spliter` | Higher-level drivers. |

## Relationship to booleans and to Defeaturing

There are now three overlapping ways to modify a shape locally:

| Approach | When |
|---|---|
| `BRepFeat_*` | You know the feature's parametric definition (profile + direction + limits). Classic modelling-kernel feature creation. |
| `BOPAlgo_RemoveFeatures` / `BRepAlgoAPI_Defeaturing` | You want to *remove* an existing feature identified by its faces. Reconstructs the surrounding faces to close the gap. |
| `BOPAlgo_CellsBuilder` | You want arbitrary set-theoretic control over the pieces. |

`BRepFeat` is the oldest of the three and shows it; `Defeaturing` and `CellsBuilder` are
built on the modern BOP core. For new work, prefer the latter two unless you specifically
need the parametric feature semantics.
