# `ShapeUpgrade`, `ShapeCustom`, `ShapeProcess`, `ShapeBuild`, `ShapeConstruct`

The non-repair half of the healing toolkit: transformation, conversion, and pipelines.

---

## `ShapeUpgrade` — splitting and simplifying

The name is misleading: this is **transformation to satisfy an external constraint**, not
repair. Two directions — split things up, or merge things together.

### `ShapeUpgrade_UnifySameDomain` — the one you will actually use

> Tries to unify faces and edges of the shape which lie on the same geometry. Faces/edges are
> considered 'same-domain' if a group of neighbouring faces/edges lie on coincident
> surfaces/curves.

```cpp
ShapeUpgrade_UnifySameDomain aUnif(aShape, /*UnifyEdges*/ true,
                                   /*UnifyFaces*/ true, /*ConcatBSplines*/ false);
aUnif.SetLinearTolerance(...); aUnif.SetAngularTolerance(...);
aUnif.SetSafeInputMode(true);
aUnif.Build();
TopoDS_Shape aRes = aUnif.Shape();
aUnif.History();     // BRepTools_History
```

Why it matters: booleans and imports both **fragment** faces. A cylinder that arrives from
STEP as four 90° patches, or a planar face split into three by an operation whose edges are
now redundant, costs time in every subsequent operation and looks wrong to users. This merges
them back.

Details worth knowing:

- It **preserves the structure** of compsolids, solids, shells and wires. Two faces sharing an
  edge but belonging to different shells are *not* merged, because that would break the shell
  structure. Faces in different compounds *are*.
- `ConcatBSplines` additionally merges neighbouring B-spline/Bezier edges that are C1 at their
  shared vertex into one edge — a genuine simplification, and the flag is off by default
  because the concatenated curve has the union of both knot vectors.
- It produces a `BRepTools_History`, so attributes can be carried across.

### The splitters

All built on the `ShapeUpgrade_ShapeDivide` → `FaceDivide` → `WireDivide` → `EdgeDivide` →
`SplitCurve` chain, parameterised by a splitting criterion:

| Class | Criterion |
|---|---|
| `ShapeUpgrade_ShapeDivideAngle` | Split surfaces of revolution / cylinders / cones / spheres / tori so no face spans more than a given angle. **Required for STEP/IGES export**, which cannot represent a full 360° face. |
| `ShapeUpgrade_ShapeDivideClosed` | Split closed (periodic) faces so no face has a seam. Same motivation. |
| `ShapeUpgrade_ShapeDivideContinuity` | Split at C0/C1 discontinuities so every resulting face/edge meets a requested continuity. **This is what many downstream algorithms need**, and `ShapeUpgrade_SplitCurve3dContinuity` / `SplitCurve2dContinuity` / `SplitSurfaceContinuity` do the work. |
| `ShapeUpgrade_ShapeDivideArea` / `FaceDivideArea` | Split by maximum face area — for meshing/FEA. |
| `ShapeUpgrade_ShapeConvertToBezier` | Convert everything to Bezier (`ConvertCurve3dToBezier`, `ConvertCurve2dToBezier`, `ConvertSurfaceToBezierBasis`). For consumers that only accept Bezier. |
| `ShapeUpgrade_ClosedFaceDivide`, `ClosedEdgeDivide` | The divide tools for the closed case. |
| `ShapeUpgrade_SplitSurface` + `SplitSurfaceAngle` / `SplitSurfaceArea` / `SplitSurfaceContinuity` | Surface-level splitting. |

### The removers

`ShapeUpgrade_RemoveInternalWires` (drop internal wires below a minimum area),
`ShapeUpgrade_RemoveLocations` (bake all `TopLoc_Location`s into the geometry — needed by
consumers that cannot handle instancing), `ShapeUpgrade_FixSmallCurves` /
`FixSmallBezierCurves`.

---

## `ShapeCustom` — representation conversion

All implemented as `BRepTools_Modification` subclasses (see `02-modeling-data/05`), so they
rebuild the shape while preserving topology exactly.

| Class | Conversion |
|---|---|
| **`ShapeCustom_BSplineRestriction`** | **Approximate** all surfaces/curves/pcurves within a specified max degree, max segment count and tolerance, optionally converting analytic geometry to B-spline. Configured by `ShapeCustom_RestrictionParameters`. The standard "make this model acceptable to a consumer with limited NURBS support" tool. |
| **`ShapeCustom_Surface` / `ShapeCustom_Curve2d` / `ShapeCustom_Curve`** | The **reverse-engineering** direction: convert a B-spline back to analytic form if it is one within tolerance. Pairs with `ShapeAnalysis_CanonicalRecognition`. |
| `ShapeCustom_ConvertToBSpline` | Convert swept/offset surfaces to B-spline. |
| `ShapeCustom_ConvertToRevolution` | Convert elementary surfaces to surfaces of revolution. |
| `ShapeCustom_SweptToElementary` | The inverse: recognise a revolution/extrusion as a cylinder/cone/sphere/torus. |
| **`ShapeCustom_DirectModification`** | **"Redress indirect surfaces"** — a surface whose `gp_Ax3` is left-handed. Some consumers cannot handle them; this reverses a parametric direction and fixes all the dependent pcurves and orientations. |
| `ShapeCustom_TrsfModification` | Scaling that adjusts tolerances correctly (a plain `BRepTools_TrsfModification` does not scale them). |
| `ShapeCustom` (the class) | Static shortcuts: `DirectFaces`, `BSplineRestriction`, `ConvertToRevolution`, `ConvertToBSpline`, `ScaleShape`, `SweptToElementary`. |

---

## `ShapeProcess` / `ShapeProcessAPI` — configurable pipelines

Rather than hard-coding a healing sequence, `ShapeProcess` builds one from a **resource
file**:

```
# a fragment of a ShapeProcess resource
FromSTEP.exec.op:   FixShape,DirectFaces,SameParameter
FixShape.Tolerance3d:      1.e-4
FixShape.MaxTolerance3d:   1.e-2
FixShape.FixSelfIntersectionMode: 1
```

| Class | Role |
|---|---|
| `ShapeProcess_Context` | Wraps a `Resource_Manager`; provides scoped parameter lookup. |
| `ShapeProcess_ShapeContext` | Adds the shape and the shape→shape map and per-shape messages. |
| `ShapeProcess_Operator` | Abstract operation. |
| `ShapeProcess_UOperator` | Adapter making a plain static function into an operator — so you can register your own without subclassing. |
| `ShapeProcess_OperLibrary` | The registry of built-in operators: `DirectFaces`, `FixShape`, `SameParameter`, `SetTolerance`, `SplitAngle`, `BSplineRestriction`, `ElementaryToRevolution`, `SplitContinuity`, `SplitClosedFaces`, `ConvertToBSpline`, `SweptToElementary`, `ToRevolution`, `RemoveLocations`. |
| `ShapeProcess::Perform(context, seq)` | Run a named sequence. |
| `ShapeProcessAPI_ApplySequence` | The convenience front end. |

**This is the machinery behind STEP/IGES import and export healing.** The default resource
files (`ShapeProcessing.rsc` / the `read.step.resource.name` and `write.step.resource.name`
settings) define the standard sequences, and they are user-overridable — which is the
sanctioned way to tune import healing without writing code.

---

## `ShapeBuild` and `ShapeConstruct` — the low-level helpers

| Class | Purpose |
|---|---|
| `ShapeBuild_ReShape` | The tolerance-aware `BRepTools_ReShape` used as the shared healing context. |
| `ShapeBuild_Edge` | Copy an edge, replace its curves, transfer parameters, make a degenerate edge, reassign pcurves — the primitive edits `ShapeFix_Edge` performs. |
| `ShapeBuild_Vertex` | Combine several vertices into one covering vertex. |
| `ShapeConstruct` | `ConvertCurveToBSpline`, `ConvertSurfaceToBSpline`, `JoinPCurves`, `JoinCurves` — join two curves into one with a continuity target. |
| `ShapeConstruct_ProjectCurveOnSurface` | Robust pcurve construction by projection, with the periodic-surface and singularity handling that plain `ProjLib` lacks. **The workhorse of `ShapeFix_Edge::FixAddPCurve`.** |
| `ShapeConstruct_MakeTriangulation` | Triangulate a set of points/wire. |
| `ShapeConstruct_Curve` | `AdjustCurve`, `AdjustCurve2d` — force a curve's ends to given points. |
| `ShapeAlgo_AlgoContainer` / `ShapeAlgo_ToolContainer` | Pluggable façade so applications can substitute their own healing tools. |
