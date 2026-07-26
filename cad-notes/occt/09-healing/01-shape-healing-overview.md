# Shape Healing — `TKShHealing`

`src/ModelingAlgorithms/TKShHealing/` (~90 kLOC). Also `dox/user_guides/shape_healing/`.

## What problem this solves

OCCT's algorithms assume a set of invariants (`02-modeling-data/02`, `06-topology-algos/02`):
`SameParameter`, `SameRange`, consistent orientations, tolerances that nest correctly, pcurves
present on every edge of every face, wires closed and ordered, no self-intersection.

Data arriving from STEP, IGES, or another kernel routinely violates all of them. Healing is
the process of restoring the invariants — and it is, unavoidably, a **lossy** process:
almost every fix is either "reapproximate this geometry" or "increase this tolerance".

## The package split

| Package | Role |
|---|---|
| **`ShapeAnalysis`** | **Diagnose.** Read-only. Never modifies. |
| **`ShapeFix`** | **Repair.** Restore validity while preserving the shape's meaning. |
| **`ShapeUpgrade`** | **Transform.** Split/convert to satisfy an external requirement (e.g. "no face may span more than 90°", "everything must be Bezier"). Not repair. |
| **`ShapeCustom`** | **Convert representation.** BSpline↔analytic, elementary→revolution, degree reduction. |
| **`ShapeExtend`** | Common data structures and the message mechanism. |
| **`ShapeBuild`** | Low-level construction helpers used by the others. |
| **`ShapeConstruct`** | Geometry construction helpers (curve joining, projection). |
| **`ShapeAlgo`** | A couple of high-level façades. |
| **`ShapeProcess`** / **`ShapeProcessAPI`** | **Configurable pipelines** driven by resource files. |
| `SHMessage` | Message resources. |

## Common infrastructure

### `ShapeExtend_WireData`

A wire as an **ordered, editable list of edges** with orientations — because `TopoDS_Wire` is
immutable and its ordering is implicit. Every wire fix works on a `WireData` and rebuilds the
`TopoDS_Wire` at the end. `Add`, `Remove`, `SetLast`, `Reverse`, `NbEdges`, `Edge(i)`,
`Wire()`, `WireAPIMake()`.

### `ShapeExtend_CompositeSurface`

A **grid of surfaces** presented as one surface. Needed because IGES/STEP can define a face
whose "surface" is a patchwork. `ShapeFix_ComposeShell` turns such a face into a proper shell
of faces, splitting the wires at the patch boundaries.

### The status mechanism

All fixing classes derive from `ShapeFix_Root` and use `ShapeExtend_Status`
(`ShapeExtend_OK`, `DONE1`…`DONE8`, `FAIL1`…`FAIL8`) with per-class meanings documented in
the headers. Query with `Status(ShapeExtend_DONE)`, `Status(ShapeExtend_DONE3)`, etc.

**This is how you find out what a fix actually did.** `ShapeFix_Shape` succeeding tells you
nothing; the DONE bits tell you whether it reversed a wire, added a pcurve, or increased a
tolerance by 1000×.

`ShapeExtend_BasicMsgRegistrator` / `ShapeExtend_MsgRegistrator` attach human-readable
messages to individual sub-shapes.

### `ShapeFix_Root` and the context

Every fixer holds:
- `SetPrecision(p)` — the working tolerance,
- `SetMinTolerance` / `SetMaxTolerance` — the clamp on what tolerances it may produce,
- `SetContext(Handle(ShapeBuild_ReShape))` — **the shared substitution recorder.**

The context is the key to composability: a fix deep inside a solid records
"replace this edge with that one" in the shared `ReShape`, and when the outermost fixer calls
`Apply`, the whole shape is rebuilt bottom-up in one pass. Without a shared context, each
fixer would rebuild the shape independently and the fixes would not compose.

`ShapeBuild_ReShape` extends `BRepTools_ReShape` (see `02-modeling-data/05`) with
tolerance-aware replacement.

## The `MaxTolerance` clamp

The single most important knob. Healing fixes most problems by widening tolerances; without a
cap it will happily produce an edge with tolerance 10 mm, which is technically "valid" and
practically useless — every subsequent boolean will treat that edge as a fat blob.

```cpp
ShapeFix_Shape aFix(aShape);
aFix.SetPrecision(1.e-4);      // what counts as "a gap" worth fixing
aFix.SetMaxTolerance(1.e-2);   // refuse to create anything worse than this
aFix.SetMinTolerance(1.e-7);
aFix.Perform();
TopoDS_Shape aRes = aFix.Shape();
```

If a fix would require exceeding `MaxTolerance`, it fails (setting a FAIL status) rather than
silently degrading the model. **Always set it.**

## Reading order

1. `02-shapeanalysis.md` — the diagnostics, because they define what "wrong" means.
2. `03-shapefix.md` — the repairs, hierarchically.
3. `04-upgrade-custom-process.md` — transformation and pipelines.
