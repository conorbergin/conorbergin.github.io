# Debugging Booleans

Practical, because booleans are where most kernel work ends up and because the failure is
almost never where it appears.

## The one structural fact to hold onto

The algorithm is two phases (`05-boolean/01`):

```
PaveFiller  →  BOPDS_DS  →  Builder
(geometry, fragile)          (combinatorics, deterministic)
```

**Almost every failure is decided in phase 1 and merely manifests in phase 2.** A "solid
builder failed" error usually means the intersection phase recorded interferences that are
inconsistent, not that the assembly logic is wrong. So debugging that starts from the output
shape is usually debugging the wrong thing.

## Step 1 — check the inputs, before anything else

```cpp
BRepAlgoAPI_Check aCheck(aShape1, aShape2, BOPAlgo_CUT, /*testSelfInt*/ true);
if (!aCheck.IsValid()) { aCheck.Result(); /* BOPAlgo_ListOfCheckResult */ }
```

and separately:

```cpp
BRepCheck_Analyzer anAna(aShape, /*GeomControls*/ true);
ShapeAnalysis_ShapeTolerance aTol;
double aMax = aTol.Tolerance(aShape, 1);      // 1 = max
TopTools_SequenceOfShape aBad;                 // shapes over a threshold:
aTol.OverTolerance(aShape, 1.e-4);
ShapeAnalysis_ShapeContents aCont; aCont.Perform(aShape);
```

What to look for, in order of how often it is the culprit:

1. **Self-intersection** in either argument. A boolean on self-intersecting input has
   undefined behaviour and will usually produce garbage rather than fail cleanly.
2. **Large tolerances.** An edge with tolerance 1e-3 in a model with 0.1 mm features will
   swallow real geometry. `OverTolerance` tells you which sub-shapes.
3. **`SameParameter` violations.** `BRepLib_ValidateEdge` / `GeomLib_CheckCurveOnSurface`
   measure the real deviation; the stored flag can lie.
4. **Missing pcurves.** `ShapeAnalysis_Edge::HasPCurve(E, F)`.
5. **Micro edges and tiny faces.** `BOPAlgo_AlertTooSmallEdge`;
   `ShapeAnalysis_CheckSmallFace`.
6. **Unclosed or wrongly-oriented solids.** `BRepCheck_Solid`,
   `ShapeAnalysis_Shell::CheckOrientedShells`.

## Step 2 — read the alerts

OCCT's boolean error reporting is genuinely good and almost universally ignored:

```cpp
BRepAlgoAPI_Cut anOp(a, b);
anOp.Build();
if (anOp.HasErrors())   anOp.DumpErrors(std::cerr);
if (anOp.HasWarnings()) anOp.DumpWarnings(std::cerr);
const Handle(Message_Report)& aRep = anOp.GetReport();
```

The alerts are **typed objects**, not strings, so you can branch on them:

| Alert | Meaning |
|---|---|
| `BOPAlgo_AlertSelfInterferingShape` | An argument self-intersects. Fix the input. |
| `BOPAlgo_AlertTooSmallEdge` | An edge has no valid shrunk range (`05-boolean/03`). |
| `BOPAlgo_AlertNotSplittableEdge` | Valid range too small to split. |
| `BOPAlgo_AlertIntersectionFailed` | Phase 1 failed — a face/face intersection did not converge. |
| `BOPAlgo_AlertBuilderFailed` / `AlertSolidBuilderFailed` | Phase 2 failed on data phase 1 produced. |
| `BOPAlgo_AlertUnableToOrientTheShape` | A split shape's orientation could not be matched to the original. |
| `BOPAlgo_AlertTooFewArguments`, `AlertNoFiller` | Usage errors. |
| `BOPAlgo_AlertMultipleArguments` | (`CheckerSI`) |

## Step 3 — isolate the failing face pair

The most useful single command in Draw:

```tcl
restore a.brep a
restore b.brep b
explode a f
explode b f
bopcurves a_3 b_7 -2d
```

`bopcurves` runs `IntTools_FaceFace` on exactly that pair and prints the resulting curves,
their tolerances, and whether pcurves were built. If a boolean fails, one specific face pair
is usually responsible, and this narrows it to that pair's geometry.

Related: `bsection`, `2dintersect`, `extrema`, `projponf` all print actual numbers rather than
producing shapes.

## Step 4 — the standard remedies, in order

| Remedy | When |
|---|---|
| `anOp.SetFuzzyValue(f)` | Faces are *nearly* coincident. Adds `f` to every tolerance for this operation only, without touching the shapes. **Try this first** on imported data. Start around the magnitude of the observed gap. |
| Heal the input | `ShapeFix_Shape` with a sane `MaxTolerance`, then `BRepLib::SameParameter`, then `ShapeUpgrade_UnifySameDomain`. |
| `anOp.SetGlue(BOPAlgo_GlueShift \| BOPAlgo_GlueFull)` | You **know** the coinciding sub-shapes are exactly coincident (e.g. a mesh of adjacent blocks built from the same vertices). Large speed-up. **Wrong results if the assumption is false.** |
| `anOp.SetUseOBB(true)` | Long thin diagonal features — AABBs generate huge numbers of false candidate pairs. |
| `anOp.SetNonDestructive(true)` | The operation must not modify the input shapes (concurrent use, or you need the originals intact). |
| Remove micro features first | `ShapeUpgrade`/`ShapeFix_Wire::FixSmall`, `BRepLib_FuseEdges`. |
| Reduce pole counts | `GeomConvert_ApproxCurve` / `ShapeCustom_BSplineRestriction` on absurdly heavy geometry from a previous operation. |
| Split the operation | Cut with one tool at a time rather than a compound; the failure localises. |
| `BOPAlgo_CellsBuilder` | You need a result the standard booleans cannot express, or you want to inspect the raw split pieces. |

## Step 5 — inspect the raw split parts

`BOPAlgo_Builder` (General Fuse) produces **all** split pieces before any selection:

```cpp
BRepAlgoAPI_BuilderAlgo aGF;
aGF.SetArguments(aList);        // both shapes in one list
aGF.Build();
BRepTools::Write(aGF.Shape(), "gf.brep");
```

If the GFA result already looks wrong, the problem is in phase 1. If GFA is fine but
`Cut` is not, the problem is in classification/selection — which usually traces back to
`BOPDS_FaceInfo` state records, i.e. still phase 1.

## Things that are not the problem as often as people think

- **Argument order.** Fuse and Common are symmetric; Cut is not, but its asymmetry is
  well-defined.
- **Coordinate magnitude**, *unless* you are far from the origin. Tolerances are absolute, so
  a part at `(1e6, 1e6, 1e6)` has ~1e-10 relative precision left in a `double` — model near
  the origin.
- **Units.** OCCT is unit-agnostic, but every default is tuned for millimetres
  (`12-theory/02`). Modelling in metres makes `Confusion()` = 0.1 µm, which is usually fine;
  modelling in kilometres makes it 0.1 mm, which usually is not.

## A useful habit

Wrap booleans so that on failure they dump both arguments and the parameters to `.brep`:

```cpp
if (anOp.HasErrors()) {
  BRepTools::Write(aShape1, "fail_arg1.brep");
  BRepTools::Write(aShape2, "fail_arg2.brep");
  anOp.DumpErrors(std::cerr);
}
```

A `.brep` pair plus the fuzzy value is a complete, minimal reproduction that can be replayed
in Draw in seconds — and is exactly what an OCCT bug report needs. `tests/bugs/modalg_*/`
is thousands of such cases and is the best corpus of hard inputs available.
