# `IntTools` and `BOPTools` — the Geometric Layer of Booleans

`IntTools` is where the pure-geometry intersection stack (`04-intersection/`) meets **shapes
with tolerances**. `BOPTools` is the shared toolbox. Both live in `TKBO`.

---

## `IntTools` — tolerance-aware intersection of sub-shapes

The distinction from `04-intersection/` in one line: **`IntPatch` intersects surfaces;
`IntTools` intersects faces, and a face has a tolerance, a boundary, and a shared identity
with its neighbours.**

### `IntTools_Context` — the cache

```cpp
Handle(IntTools_Context) aCtx = new IntTools_Context;
aCtx->FClass2d(aFace);          // cached BRepTopAdaptor_FClass2d
aCtx->ProjPS(aFace);            // cached GeomAPI_ProjectPointOnSurf
aCtx->ProjPC(anEdge);           // cached GeomAPI_ProjectPointOnCurve
aCtx->SurfaceAdaptor(aFace);    // cached BRepAdaptor_Surface
aCtx->SolidClassifier(aSolid);  // cached BRepClass3d_SolidClassifier
aCtx->Hatcher(aFace);
aCtx->IsValidPointForFace(...), IsVertexOnLine(...), ComputePE(...), ComputeVE(...) ...
```

A per-operation cache of classifiers, projectors and adaptors, keyed by shape. It matters
enormously: building a `BRepTopAdaptor_FClass2d` involves discretising every wire of the face
into a polygon, and a boolean asks "is this point in that face?" tens of thousands of times.
**Threading the `Context` through everything is the reason BOP is as fast as it is** — and
it is why almost every `IntTools`/`BOPTools` signature has a trailing
`const Handle(IntTools_Context)&`.

### `IntTools_ShrunkRange`

Computes the **working range** of an edge's 3D curve: the full range shrunk at each end by
enough to escape the end vertices' tolerance spheres.

Why: the endpoints of an edge are *already known* to touch whatever the adjacent edges touch.
Testing the full range would report those as new interferences, producing spurious splits at
the very ends of edges. Every interference test in BOP works on shrunk ranges.

An edge whose shrunk range is empty is "too small" — `BOPAlgo_AlertTooSmallEdge`. This is the
single most common complaint about imported geometry.

### The pairwise intersectors

| Class | Job |
|---|---|
| **`IntTools_EdgeEdge`** | Edge ∩ Edge. Works by recursive bounding-box subdivision of the two curves' parameter ranges (`IntTools_CurveRangeSample`, `IntTools_BaseRangeSample`, `IntTools_MarkedRangeSet`) until boxes separate or a common part is isolated. Robust for tangential and partially-coincident edges, which is where analytic methods struggle. Result: `IntTools_CommonPrt` — the *common part*, which may be a point or a **range** (coincident sub-segments), with its parameter ranges on both edges. |
| **`IntTools_EdgeFace`** | Edge ∩ Face. Also range-subdivision based (`IntTools_SurfaceRangeSample`, `IntTools_SurfaceRangeLocalizeData`), with `IntTools_BeanFaceIntersector` doing the work for one "bean" (a sub-range of the edge). Result: `IntTools_CommonPrt`s. |
| **`IntTools_FaceFace`** | Face ∩ Face. Wraps `IntPatch_Intersection` + `GeomInt`-style approximation, but supplies **`IntTools_TopolTool`** as the domain (which overrides sample-point generation for better starting points) and post-processes the walking lines with **`IntTools_WLineTool`** (purge, split at singularities, handle seam crossings). Result: `IntTools_Curve`s and `IntTools_PntOn2Faces`. |
| `IntTools_FClass2d` | Point-in-face classification in UV. |

**`IntTools_Curve`** is the section-curve container: one 3D curve, two pcurves (one per face),
and **two tolerance values** (the deviation of the 3D curve from each surface). Those
tolerances become the tolerance of the resulting section edge — this is exactly where
tolerance inflation enters a boolean, and it traces back to the approximation quality
discussed in `04-intersection/04`.

### Why range subdivision rather than Newton

`IntTools_EdgeEdge` and `IntTools_EdgeFace` deliberately use interval/box subdivision instead
of the `Extrema`/Newton approach. The reason is the *common part* case: two edges that
coincide over an interval have a continuum of solutions, and Newton-type methods either
return one arbitrary point or fail to converge. Box subdivision naturally produces the
interval. Since coincident edges are ubiquitous in real assemblies, this robustness is worth
the cost.

---

## `BOPTools` — the shared toolbox

| Class | Contents |
|---|---|
| **`BOPTools_AlgoTools`** | The big one. `ComputeVV`, `ComputeVE`, `MakeNewVertex` (merge several vertices into one with a covering tolerance), `MakeVertex`, `IsHole`, `IsSplitToReverse` (does this split face need reversing to match the original?), `AreFacesSameDomain`, `ComputeState` (classify a shape against a solid), `MakeConnexityBlocks`, `CorrectTolerances`, `CorrectShapeTolerances`, `CorrectCurveOnSurface`, `IsMicroEdge`, `Dimension`. |
| **`BOPTools_AlgoTools2D`** | Everything pcurve: `BuildPCurveForEdgeOnFace`, `CurveOnSurface`, `HasCurveOnSurface`, `AdjustPCurveOnFace`, `Make2D`, `IsEdgeIsoline`, `AttachExistingPCurve`, `PointOnSurface`. The 2D-side counterpart of `BRepLib::BuildCurve2d`, with BOP's tolerance conventions. |
| **`BOPTools_AlgoTools3D`** | Normals and sides: `GetNormalToFaceOnEdge`, `GetApproxNormalToFaceOnEdge` (the normal *just inside* the face near an edge — the key primitive for deciding which side of an edge material lies on), `OrientEdgeOnFace`, `DoSplitSEAMOnFace`, `GetNormalToSurface`, `PointNearEdge`. |
| `BOPTools_BoxTree`, `BOPTools_BoxSelector`, `BOPTools_PairSelector` | The `BVH`-based broad phase used by `BOPDS_Iterator`. |
| `BOPTools_ConnexityBlock` | A connected group of shapes. |
| `BOPTools_Set`, `BOPTools_CoupleOfShape` | A set of shapes with a hash based on its *content* — used to detect "same domain" faces (two faces bounded by exactly the same edges). |
| `BOPTools_Parallel` | The `OSD_Parallel` wrappers that let PaveFiller run the pairwise intersections concurrently. |

`BOPTools_AlgoTools3D::GetApproxNormalToFaceOnEdge` deserves a mention: many topological
decisions ("is this face on the inside or the outside?", "in which order do these faces wrap
around this edge?") reduce to comparing normals sampled slightly *inside* the face next to a
shared edge. Sampling exactly on the edge is unreliable (tolerance, singularities), so the
approximate-normal helper is used pervasively. The angular sort of faces around an edge that
`BOPAlgo_ShellSplitter` performs is built on it.

---

## `BRepAlgoAPI` — the public façade

| Class | Operation |
|---|---|
| `BRepAlgoAPI_Fuse` / `Cut` / `Common` | The booleans. |
| `BRepAlgoAPI_Section` | Section curves. `ComputePCurveOn1/2`, `Approximation` flags. |
| `BRepAlgoAPI_Splitter` | Split objects by tools. |
| `BRepAlgoAPI_BuilderAlgo` | General Fuse at API level. |
| `BRepAlgoAPI_Defeaturing` | Feature removal (over `BOPAlgo_RemoveFeatures`). |
| `BRepAlgoAPI_Check` | Validity + self-interference diagnosis. |
| `BRepAlgoAPI_BooleanOperation`, `_Algo` | Roots providing history and options. |

Standard usage, including the parts people skip:

```cpp
BRepAlgoAPI_Cut anOp(aTool, aBlank);
anOp.SetFuzzyValue(1.e-5);       // extra tolerance for imported geometry
anOp.SetRunParallel(true);
anOp.SetGlue(BOPAlgo_GlueShift); // only if you KNOW coincidences are exact
anOp.SetUseOBB(true);            // oriented boxes in the broad phase
anOp.Build();
if (anOp.HasErrors()) { anOp.DumpErrors(std::cerr); return; }
if (anOp.HasWarnings()) { anOp.DumpWarnings(std::cerr); }
const TopoDS_Shape& aRes = anOp.Shape();

// history — see 02-modeling-data/05
const TopTools_ListOfShape& aMod = anOp.Modified(aFace);
const TopTools_ListOfShape& aGen = anOp.Generated(anEdge);
bool                        aDel = anOp.IsDeleted(aFace);
anOp.SimplifyResult();           // unify same-domain faces in the result
```

`SetToFillHistory(false)` is a meaningful saving when history is not needed.
`SimplifyResult()` merges coplanar adjacent faces that the split produced —
worth calling, because GFA is deliberately conservative about merging.

## The practical failure taxonomy

When a boolean fails, it is nearly always one of:

1. **Self-intersecting input.** Check with `BRepAlgoAPI_Check` / `BOPAlgo_CheckerSI` first.
2. **Tolerance mismatch** between nearly-coincident faces. Try `SetFuzzyValue`, or heal first.
3. **`SameParameter` violations** on input edges. `BRepLib::SameParameter` / `ShapeFix`.
4. **Missing or wrong pcurves.** `ShapeFix_Face`/`BRepLib::BuildCurves3d`.
5. **Micro edges / tiny faces** below the tolerance scale — `BOPAlgo_AlertTooSmallEdge`.
   Remove with `ShapeUpgrade`/`ShapeFix_Wire::FixSmall`.
6. **Genuine tangential contact**, where the intersection is a region not a curve.
   This is the one with no good answer.
