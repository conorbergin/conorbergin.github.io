# Offsets, Shelling, Draft — `BRepOffset`, `BRepOffsetAPI`, `BiTgte`, `Draft`

`src/ModelingAlgorithms/TKOffset/`

Offsetting is, along with filleting, the hardest routine operation in a B-Rep kernel. This
package is where OCCT is most fragile, and understanding *why* is instructive.

## Why offsetting is hard

Offsetting a single surface is easy: `S'(u,v) = S(u,v) + d·n̂(u,v)`, i.e. a
`Geom_OffsetSurface`. Offsetting a *solid* is not, because:

1. **Adjacent offset faces no longer touch.** Two faces meeting at a convex edge, when offset
   outward, leave a **wedge-shaped gap**. Offset inward at a concave edge, they **overlap**.
   Something must fill or trim.
2. **Faces disappear.** Offsetting inward by more than a feature's half-width removes it
   entirely, changing the topology.
3. **Self-intersection.** The offset of a face self-intersects wherever the offset distance
   exceeds the local radius of curvature. Detecting and removing these "loops" is the core
   difficulty and the source of the name `MakeLoops`.
4. **Offset surfaces are expensive.** `Geom_OffsetSurface` evaluation differentiates the
   normal field; it is not a nice B-spline unless you approximate it.

## `BRepOffset_MakeOffset` — the full algorithm

The pipeline, readable from the class list:

| Step | Class |
|---|---|
| 1. **Analyse** the shape: classify every edge as convex, concave or tangent between its two faces. | `BRepOffset_Analyse` (with `BRepOffset_Interval`, `BRepOffset_ListOfInterval`) |
| 2. **Offset each face** independently, producing a `Geom_OffsetSurface` or an exact analytic offset (offset of a plane is a plane; of a cylinder, a cylinder). Also offset edges (→ cylindrical/toroidal patches) and vertices (→ spherical patches) where corners must be filled. | `BRepOffset_Offset` |
| 3. **Intersect the offset faces** with each other, according to the connection type from step 1. Results go into a `BRepAlgo_AsDes` (descendant) structure. | `BRepOffset_Inter3d` |
| 4. **Intersect the resulting edges within each face**, in 2D. | `BRepOffset_Inter2d` |
| 5. **Rebuild the wires** from the intersected edges, choosing which loops are valid. | `BRepOffset_MakeLoops` → `BRepAlgo_Loop` |
| 6. Assemble faces, shells, solids; remove invalid parts. | `BRepOffset_MakeOffset` |

`BRepOffset_Tool` holds the geometric utilities (`EnLargeFace`, `Inter3D`, `TryProject`,
`ExtentFace`, `MkFace`, `Deboucle3D`, …). `BRepOffset_SimpleOffset`/`_MakeSimpleOffset` is
the alternative described below.

### The join types (`GeomAbs_JoinType`)

At a convex edge, the gap must be filled. The options:

- **`GeomAbs_Arc`** — insert a cylindrical patch along the edge and a spherical patch at each
  vertex. Always geometrically valid; adds faces. This is the default and the robust choice.
- **`GeomAbs_Intersection`** — extend the two offset faces until they intersect, and trim.
  Preserves the face count and gives sharp corners, but fails whenever the extended surfaces
  do not intersect, or intersect in the wrong place.
- **`GeomAbs_Tangent`** — tangent extension.

### Modes (`BRepOffset_Mode`)

- `BRepOffset_Skin` — the classic offset/shell: a new shell parallel to the original.
- `BRepOffset_Pipe` — for open wires/shapes.
- `BRepOffset_RectoVerso` — offset in both directions, producing a thickened shell.

## The API classes

```cpp
// offset a whole shape
BRepOffsetAPI_MakeOffsetShape anOff;
anOff.PerformByJoin(aShape, theOffset, theTol, BRepOffset_Skin,
                    /*Intersection*/ false, /*SelfInter*/ false, GeomAbs_Arc,
                    /*RemoveIntEdges*/ false);

// hollow out a solid: offset, then remove some faces to open it
BRepOffsetAPI_MakeThickSolid aThick;
aThick.MakeThickSolidByJoin(aSolid, theFacesToRemove, theThickness, theTol);
```

| Class | Purpose |
|---|---|
| `BRepOffsetAPI_MakeOffsetShape` | Offset a shape. `PerformByJoin` (full algorithm) or `PerformBySimple` (below). |
| `BRepOffsetAPI_MakeThickSolid` | **Shelling / hollowing.** Offset the solid and remove the designated faces to open it. The most-used and most-complained-about function in the package. |
| `BRepOffsetAPI_MakeOffset` | **2D**: offset wires inside a planar face. Completely different implementation — `BRepFill_OffsetWire` using `Bisector`/`MAT2d` (see `06-topology-algos/03`). Much more reliable than the 3D case. |
| `BRepOffsetAPI_MakeEvolved` | Sweep a profile along a planar spine while offsetting (`BRepFill_Evolved`). |
| `BRepOffsetAPI_MakeDraft` | Draft surface along a wire. |
| `BRepOffsetAPI_DraftAngle` | **Taper faces** for moulding: rotate each designated face about a neutral plane by a draft angle and re-intersect with its neighbours. Implemented in the `Draft` package (`Draft_Modification`, a `BRepTools_Modification` subclass). |
| `BRepOffsetAPI_MiddlePath` | The "spine" of a pipe-like solid — reverse-engineer the path from the shape. |
| `BRepOffsetAPI_NormalProjection` | Project wires onto a shape along its normals (over `BRepAlgo_NormalProjection`). |
| `BRepOffsetAPI_FindContigousEdges` | Find edges shared between faces and report their actual continuity — the sewing-verification tool. |
| `BRepOffsetAPI_MakeFilling` | N-sided filling (`BRepFill_Filling` → `GeomPlate`). See `07-construction/02`. |
| `BRepOffsetAPI_MakePipe`, `MakePipeShell`, `ThruSections` | Sweeping/lofting; see `07-construction/01`. |

## `BRepOffset_MakeSimpleOffset` — the honest alternative

Worth knowing about, because the header states its trade-off unusually frankly:

> Builds simple offset **without intersection**.
> Algorithm: (1) build source→image maps for vertices, edges and faces using
> `BRepTools_Modification`; (2) run `BRepTools_Modifier`; (3) ensure topological integrity.
> Limitations: the result depends on the smoothness of the input. Smooth (G1) input leads to a
> good result. The possible drawback is that it leads, in general, to **tolerance increasing** —
> tolerances have to grow to cover the gaps between neighbouring faces in the output.

So: instead of intersecting the offset faces, it moves each face and **absorbs the resulting
gaps into the edge tolerances**. Topology is preserved exactly (same face/edge/vertex count,
same connectivity), and it never fails combinatorially. The price is a shape whose tolerances
may be large.

For a smooth input shell and a modest offset, this is often the better choice — it is fast,
predictable, and history-preserving. `PerformBySimple` on `BRepOffsetAPI_MakeOffsetShape`
selects it.

This "preserve topology, pay in tolerance" versus "recompute topology, risk failure" trade-off
is the central design tension of the whole package, and OCCT is one of the few kernels that
exposes both options explicitly.

## `BiTgte` — bi-tangent fillets by rolling ball

`BiTgte_Blend`, `BiTgte_HCurveOnEdge`, `BiTgte_HCurveOnVertex`, `BiTgte_CurveOnEdge`,
`BiTgte_CurveOnVertex`, `BiTgte_DataMapOf*`.

Constructs fillets by **offsetting**: offset each face by the fillet radius, intersect the
offsets to get the locus of the rolling ball's centre, then generate the fillet surface as the
envelope. Independent of the `ChFi3d` fillet engine (`08-fillets-features/`), and used for the
cases `ChFi3d` cannot do — notably filleting between faces that do not share an edge.

## Practical notes

- Offsetting **outward** is far more reliable than inward, because outward offsets do not
  self-intersect on convex geometry.
- The offset distance relative to the smallest feature size determines success. As a rule of
  thumb, if `|offset|` approaches the minimum radius of curvature or the smallest face
  dimension, expect failure.
- `BRepOffsetAPI_MakeThickSolid` on an imported STEP solid usually needs healing first —
  `ShapeFix` + `BRepLib::EncodeRegularity`, because step 1 (`BRepOffset_Analyse`) depends on
  correct continuity information at edges.
- `RemoveIntEdges` merges the artificial edges the algorithm introduces; worth enabling.
