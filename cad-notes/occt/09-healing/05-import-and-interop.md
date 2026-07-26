# Import, Export, and What They Do to Geometry

The `DataExchange` module itself is out of scope for these notes — it is format parsing. But
the *geometric* consequences of a round-trip are squarely a kernel concern, and they explain
most of what the healing stack exists to undo.

## What survives a round-trip, and what doesn't

| Property | STEP (AP203/214/242) | IGES |
|---|---|---|
| Analytic surfaces (plane/cyl/cone/sphere/torus) | Preserved | Usually preserved |
| NURBS surfaces | Preserved | Preserved |
| Ellipsoid, paraboloid, hyperboloid, helicoid | Nameable, but OCCT historically approximated them — now `GeomEval` can keep them exact | Not representable |
| Topology (shells, solids, sharing) | Preserved (`ADVANCED_BREP`) | **Often lost** — IGES entity 144 is a trimmed surface, and connectivity between them is implicit |
| **Tolerances** | **Not transmitted.** The importer must invent them. | Not transmitted |
| Seams on periodic surfaces | Present but often inconsistent | **Frequently absent** |
| Pcurves | Optional; often absent or inconsistent with the 3D curves | Often absent |
| `SameParameter` | Not a concept in either format | Not a concept |
| Full 360° faces | **Not representable** — must be split | Not representable |
| Assembly structure | Preserved (AP214/242) | Poorly |
| Colours, names, materials | AP214/242 via XCAF | Limited |

The two entries in bold are the root of nearly everything:

1. **Tolerance is not part of the interchange.** The exporting kernel's tolerances are
   discarded; the importer assigns new ones based on the actual measured gaps. Those gaps come
   from the exporter having written finite-precision numbers for geometry that only agreed to
   *its* tolerance. So imported edges routinely have tolerances of 1e-4 or worse where the
   original had 1e-7.

2. **`SameParameter` does not survive**, because pcurves either are absent (and must be
   recomputed by projection) or are present with their own independent parametrisation. Either
   way the invariant must be re-established, which means reapproximation or tolerance
   inflation.

## What the importer does

OCCT's STEP/IGES readers run a **`ShapeProcess` sequence** driven by resource files
(`09-healing/04`), configured by
`read.step.resource.name` / `read.step.sequence` (and the IGES equivalents). The default
`FromSTEP` sequence is roughly:

```
FixShape          — ShapeFix_Shape with import-tuned tolerances
DirectFaces       — ShapeCustom_DirectModification (redress indirect surfaces)
SameParameter     — BRepLib::SameParameter
```

plus, depending on settings, `SplitAngle`, `BSplineRestriction`, `SplitClosedFaces`,
`ElementaryToRevolution`, `SplitContinuity`.

Reader parameters worth knowing (all via `Interface_Static::SetIVal`/`SetRVal`):

| Parameter | Effect |
|---|---|
| `read.precision.mode` / `read.precision.val` | Whether to use the file's declared precision or a user value as the base tolerance. |
| `read.maxprecision.mode` / `read.maxprecision.val` | **The `MaxTolerance` clamp** for import healing. Set it. |
| `read.step.product.mode`, `read.step.assembly.level` | Assembly handling. |
| `read.surfacecurve.mode` | Preference when an entity has both 2D and 3D representations. `0` (default) = take both; **`3` (`3DUse_Preferred`) = rebuild the pcurves from the 3D curves.** Setting `3` is a common fix for imported models whose pcurves are inconsistent and which then fail booleans. |
| `read.encoderegularity.angle` | The angle passed to `BRepLib::EncodeRegularity`, called at the end of STEP/IGES translation. Determines which shared edges are flagged tangent — and hence how fillets later propagate. |
| `read.stdsameparameter.mode` | Use the standard `BRepLib::SameParameter` rather than the reader's own. |
| `write.precision.mode` / `val` | Export tolerance. |
| `write.step.schema` | AP203 / AP214 / AP242. |
| `write.surfacecurve.mode` | Whether to write pcurves at all. |

## What the exporter must do

The kernel's model is *more* expressive than the formats in some ways, so export must
transform:

- **Split full-360° faces** — `ShapeUpgrade_ShapeDivideAngle`. A whole cylinder must become
  two or four faces.
- **Split closed faces** to remove seams — `ShapeUpgrade_ShapeDivideClosed`.
- **Split at C0** where the target requires continuity — `ShapeUpgrade_ShapeDivideContinuity`.
- **Redress indirect surfaces** — `ShapeCustom_DirectModification`.
- **Split common vertices between wires** — `ShapeFix_SplitCommonVertex`: legal in B-Rep,
  not in STEP.
- **Restrict NURBS degree/segments** for consumers with limits —
  `ShapeCustom_BSplineRestriction`.
- Optionally **convert everything to NURBS** — `BRepBuilderAPI_NurbsConvert`. Usually a
  mistake; see below.

## The advice that follows from all this

**Keep analytic geometry analytic.** This is the highest-leverage thing you can do for
downstream robustness:

- Analytic surfaces take the `IntAna` closed-form intersection path (`04-intersection/02`),
  which is exact and adds **no tolerance**.
- They are compact and stable.
- Once converted to NURBS, they never come back on their own.

So: prefer AP214/AP242 STEP over IGES; do not run `NurbsConvert` "to be safe"; and if you
receive a NURBS-ified model, consider **recovering** the analytic forms with
`ShapeAnalysis_CanonicalRecognition` + `ShapeCustom_Surface` (`09-healing/02`, `04`). That
recovery genuinely changes whether subsequent booleans succeed.

**Set the max-tolerance clamp.** Import healing without a cap will happily produce a model
with 1 mm edge tolerances that is "valid" and unusable.

**Check before trusting.** `ShapeAnalysis_ShapeContents` (what is in here?),
`ShapeAnalysis_ShapeTolerance::OverTolerance` (what is loose?),
`ShapeAnalysis_FreeBounds` (where are the gaps?), `BRepAlgoAPI_Check` (is it
self-intersecting?). Five lines of code that save a great deal of time.

**Sew, then check, then unify.** The standard import pipeline (`09-healing/03`):

```
read → ShapeFix_Shape (with MaxTolerance) → BRepBuilderAPI_Sewing →
ShapeFix_Solid → BRepLib::SameParameter → BRepLib::EncodeRegularity →
ShapeUpgrade_UnifySameDomain → BRepCheck_Analyzer
```

`EncodeRegularity` matters more than it looks: fillet propagation and offset edge
classification both read the stored edge continuity. The STEP/IGES readers do call it (with
`read.encoderegularity.angle`), but if you rebuild the shape afterwards you must call it
again — a rebuilt shape has no regularity flags.

## Mesh formats

STL, OBJ, PLY, glTF carry **only triangulations**. Importing them gives you a
`Poly_Triangulation`, not a B-Rep. `BRepBuilderAPI_MakeShapeOnMesh` will build a face per
facet (`10-meshing/02`), which is a legitimate route for faceted parts and a poor one for
anything else — you get thousands of tiny planar faces with no analytic content, and every
subsequent operation is slow.

Reverse-engineering a real B-Rep from a mesh (segmentation, surface fitting, boundary
extraction) is not something OCCT does.
