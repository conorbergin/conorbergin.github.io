# `ShapeAnalysis` — Diagnosis

`src/ModelingAlgorithms/TKShHealing/ShapeAnalysis/`

Read-only. These classes define, operationally, what OCCT considers wrong with a shape.

## Per-entity analysers

### `ShapeAnalysis_Wire` — the big one

"Analysis of a wire to be compliant to CAS.CADE requirements." Its check methods are
one-to-one with `ShapeFix_Wire`'s fix methods, which makes the pair easy to read together:

| Check | Detects |
|---|---|
| `CheckOrder` | Edges not in connection order, or wrongly oriented. Backed by `ShapeAnalysis_WireOrder`. |
| `CheckConnected` | Consecutive edges whose endpoints do not coincide within tolerance. |
| `CheckSmall` | Edges shorter than a threshold — the "micro edge" problem. |
| `CheckEdgeCurves` | Missing/invalid 3D curve or pcurve, `SameParameter` violations. |
| `CheckDegenerated` | An edge that *should* be marked degenerate (it collapses at a surface singularity) but is not. |
| `CheckClosed`, `CheckGap3d`, `CheckGap2d` | The wire does not close, in 3D or in UV. |
| `CheckSelfIntersection`, `CheckSelfIntersectingEdge`, `CheckIntersectingEdges` | A wire crossing itself in the face's UV space — the most damaging defect, because it makes the face's inside/outside undefined. |
| `CheckLacking` | A *gap* between two consecutive edges that needs a new edge inserted to bridge it. |
| `CheckShapeConnect` | Whether a given shape connects to the wire. |
| `CheckNotchedEdges` | Degenerate "notch" configurations. |
| `CheckSeam` | Seam-edge consistency on periodic surfaces. |

`ShapeAnalysis_WireOrder` deserves separate mention: given an unordered edge list, it
determines whether a consistent ordering (and orientation) exists and computes it, reporting
the gap it had to tolerate. It handles both "3D" mode and "2D on a face" mode.

`ShapeAnalysis_WireVertex` analyses the vertices of a wire specifically.

### `ShapeAnalysis_Edge`

Queries an edge's representations: `HasCurve3d`, `Curve3d`, `HasPCurve(F)`, `PCurve(F)`,
`IsSeam`, `IsClosed3d`, plus the measurements `CheckVerticesWithCurve3d`,
`CheckVerticesWithPCurve`, `CheckCurve3dWithPCurve` (the `SameParameter` deviation),
`CheckSameParameter`, `CheckOverlapping`.

### `ShapeAnalysis_Surface` — genuinely useful beyond healing

"Complements `Geom_Surface` by providing additional functionality for detecting surface
singularities". Provides:

- **`ValueOfUV(P3d, preci)`** — robust point inversion, i.e. "what `(u,v)` gives this point?"
  with fallbacks when `Extrema` fails, and correct handling of periodic surfaces and poles.
  Cached (`myGap`, `myUVBox`) so repeated calls are cheap.
- **`IsDegenerated(...)`, `HasSingularities`, `NbSingularities`, `Singularity(i, ...)`** —
  find the parametric singularities (cone apex, sphere poles, degenerate B-spline rows).
- `IsUClosed`/`IsVClosed`, `UJoinValue`/`VJoinValue` — closure detection with tolerance.
- `Gap()` — how far the last inversion actually landed from the requested point.

Anyone writing code that projects points onto surfaces should know this class exists; it is
more robust than calling `GeomAPI_ProjectPointOnSurf` directly.

### `ShapeAnalysis_Curve`

`Project(curve, P3d, preci, proj, param)` — robust point projection onto a curve, with
`ProjectAct`/`ProjectVal` variants. Also `NextProject` (continuation from a previous
parameter — essential when walking), `IsClosed`, `IsPlanar`,
`GetSameParameter` (the deviation measure), `ValidateRange`.

### `ShapeAnalysis_Shell`, `ShapeAnalysis_Geom`, `ShapeAnalysis_ShapeTolerance`

- `ShapeAnalysis_Shell::CheckOrientedShells` — **the manifold check**: does every edge appear
  exactly twice with opposite orientation? Reports the bad faces and the free edges.
- `ShapeAnalysis_Geom` — `NearestPlane` (best-fit plane through points), `PositionShape`.
- `ShapeAnalysis_ShapeTolerance` — min/max/average tolerance over a shape, and
  `InTolerance`/`OverTolerance` to *find* the sub-shapes exceeding a threshold. The first
  thing to run on suspicious imported data.

## Whole-shape analysers

| Class | Purpose |
|---|---|
| `ShapeAnalysis_FreeBounds` | Extract the **free boundaries** — wires of edges referenced by only one face. Two modes: from an already-sewn shape, or by connecting edges within a tolerance. `ShapeAnalysis_FreeBoundsProperties` + `ShapeAnalysis_FreeBoundData` compute per-boundary area, perimeter, and whether it is a hole. **This is how you find the gaps in an imported surface model.** |
| `ShapeAnalysis_CheckSmallFace` | Detect faces that are degenerate: spot-like, strip-like, or with a very thin region. `CheckSpotFace`, `CheckStripFace`, `CheckSplittingVertices`, `CheckPin`, `CheckTwisted`. Small faces are disproportionately damaging to booleans. |
| `ShapeAnalysis_ShapeContents` | Statistics: counts of each shape type, of BSpline vs analytic surfaces, of rational geometry, of C0 curves… Run it first on unfamiliar data. |
| `ShapeAnalysis_BoxBndTree` | Bounding-box tree used for the connection searches. |
| `ShapeAnalysis_TransferParameters` / `TransferParametersProj` | Transfer a parameter from an edge's 3D curve to a pcurve and back — needed whenever an edge is split and its representations must be split consistently. The `Proj` variant does it by projection when direct transfer is unreliable. |

## `ShapeAnalysis_CanonicalRecognition` — geometry recognition

"Operators for analysis of surfaces and curves of shapes in order to find out more simple
geometry."

```cpp
ShapeAnalysis_CanonicalRecognition aRec(aShape);
gp_Pln aPln;  if (aRec.IsPlane(theTol, aPln)) { ... }
gp_Cylinder aCyl;  if (aRec.IsCylinder(theTol, aCyl)) { ... }
// also IsCone, IsSphere, IsLine, IsCircle, IsEllipse
```

**This is reverse engineering**: deciding that a B-spline surface produced by an exporter is
"really" a cylinder within tolerance, and recovering its axis and radius.

Why it matters: analytic surfaces take the `IntAna` fast path in intersections
(`04-intersection/02`), are exact, and are compact. A model round-tripped through a format
that NURBS-ifies everything loses all of that; recognition restores it.
`ShapeCustom_Surface`/`Curve2d` (see `09-healing/04`) apply the conversion.
