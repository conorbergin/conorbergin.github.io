# Classification — the Theory

"Where is this point relative to this shape?" is asked more often than any other query in a
B-Rep kernel, and its cost and correctness dominate booleans.

## The question and its answers

`TopAbs_State` ∈ {`IN`, `OUT`, `ON`, `UNKNOWN`}.

`UNKNOWN` is not a failure code so much as an honest one: with a tolerance model
(`12-theory/02`), a point within `tol` of a boundary is genuinely neither in nor out, and
`ON` is a band, not a set of measure zero.

## 2D: point in face

Given `(u,v)` and a face, is it inside the wires?

### The algorithm

Ray crossing (the Jordan curve theorem, computationally): shoot a ray from the point in an
arbitrary direction, count boundary crossings, odd = inside. For a face with holes, sum over
all wires with orientation as sign.

### The two implementations, and why the fast one wins

- **`BRepClass_FaceClassifier`** — intersects the ray with the *exact* pcurves. Correct to
  the geometry's own accuracy, and slow: each query is `n_edges` curve-line intersections.
- **`BRepTopAdaptor_FClass2d`** — **discretises each wire into a polygon once**, caches it,
  and then answers each query by polygon containment (`CSLib_Class2d`). One-time cost,
  then O(edges) trivial arithmetic per query.

**The second is what is actually used**, by BOP, meshing, and every `Adaptor3d_TopolTool`.
That is the right engineering answer: booleans issue tens of thousands of queries against the
same face, so amortising the discretisation is worth orders of magnitude.

The accuracy limit is the discretisation: a wire sampled too coarsely misclassifies points in
narrow features. The constructor tolerance controls it, and it is a genuine
accuracy-versus-speed dial.

### The degenerate rays

A ray through a vertex, or collinear with an edge, gives an ambiguous count. The standard
remedies — perturb the ray, or use a consistent "count only upward crossings" rule — are both
present in the code paths. `CSLib_Class2d` handles the on-boundary band explicitly.

### Periodicity

On a periodic surface, `u` and `u + 2π` are the same point and must classify identically.
`BRepTopAdaptor_FClass2d` normalises before testing. Forgetting this is a classic bug, and it
interacts badly with seam edges (`12-theory/07`).

## 3D: point in solid

`BRepClass3d_SolidClassifier`. Also ray casting, one dimension up:

1. Choose a ray from the point.
2. Intersect with every face (pruned by a bounding-volume tree,
   `BRepClass3d_BndBoxTree`); each hit is tested against the face's wires
   (`IntCurvesFace_Intersector` → `FClass2d`).
3. Count crossings, **using face orientation to distinguish entry from exit**.
4. Odd count (or net non-zero) ⇒ inside.

### Choosing the ray is the hard part

`BRepClass3d_SolidExplorer` exists almost entirely for this. A ray that:

- passes through an **edge** — is that one crossing or two?
- passes through a **vertex** — ambiguous;
- runs **tangentially along a face** — the intersection is a curve, not a point;

gives an unusable count. The explorer tries a sequence of directions and retries on a
degenerate hit. There is no way to choose a guaranteed-good ray in advance, so this is
retry-until-clean.

### Voids

A solid with an internal void has an inner shell whose faces are oriented inward. The
orientation-aware crossing count handles this automatically — which is why the orientation
convention (`12-theory/03`) is load-bearing rather than cosmetic.

### `PerformInfinitePoint`

Classify "a point at infinity". If it comes out `IN`, the shell's orientation makes it the
*complement* of a solid rather than a solid — an inside-out solid. This is how
`BRepLib::OrientClosedSolid` and `BOPAlgo_BuilderSolid` detect and fix inversion, and how
`BRepPrimAPI_MakeHalfSpace` is made to work at all.

## Classification in booleans: doing it once

The reason `BOPDS_FaceInfo` exists. During the intersection phase, every pave block and vertex
is classified against every relevant face **once**, and the results are stored as three sets
(`IN`, `ON`, `OUT`). The building phase then performs **no geometric classification at all** —
it reads the sets.

This is the payoff of the two-phase design (`05-boolean/01`): the expensive, tolerance-
sensitive, occasionally-wrong operation happens once per pair, in one place, where it can be
reasoned about, rather than being scattered through the assembly logic.

## Caching as an architectural concern

`IntTools_Context` caches, per shape:

- `BRepTopAdaptor_FClass2d` per face (each of which caches its discretised wires),
- `GeomAPI_ProjectPointOnSurf` / `OnCurve` per face/edge,
- `BRepAdaptor_Surface` per face,
- `BRepClass3d_SolidClassifier` per solid,
- `Geom2dHatch_Hatcher` per face.

Threading this context through every function in `IntTools`/`BOPTools`/`BOPAlgo` is visually
noisy but it is the difference between a boolean that takes a second and one that takes a
minute. If you write algorithms against OCCT that classify repeatedly, build the equivalent.

## The general shape of the answer

Both 2D and 3D classification follow the same pattern, and it generalises:

```
expensive exact predicate
  → replace with a cheap cached approximation (polygon / triangulated proxy)
  → accept a bounded, controllable accuracy loss
  → prune with a spatial index before doing any work at all
```

The accuracy loss is bounded by the discretisation tolerance and is *chosen*, not accidental —
which is the right relationship to have with an approximation in a kernel that already has a
tolerance model.
