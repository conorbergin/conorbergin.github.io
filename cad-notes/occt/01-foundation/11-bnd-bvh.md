# `Bnd` and `BVH` — Bounding Volumes and Acceleration

`src/FoundationClasses/TKMath/{Bnd,BVH}/`

## `Bnd` — bounding volume types

| Class | Notes |
|---|---|
| `Bnd_Box` | Axis-aligned 3D box. Stores 6 bounds **plus a `Gap`** and per-side "open" flags. |
| `Bnd_Box2d` | 2D analogue. |
| `Bnd_B3<T>`, `Bnd_B2<T>` | Lightweight templated box (centre + half-diagonal). No gap, no open flags, no `Standard_Transient`. Used in inner loops where `Bnd_Box`'s features are dead weight. |
| `Bnd_OBB` | **Oriented** bounding box: centre, three axes, three half-sizes. |
| `Bnd_Sphere` | Bounding sphere, with a `U`/`V` index — designed for `Extrema`'s sphere-tree over surface sample grids. |
| `Bnd_Range` | 1D interval, possibly void. Small but used pervasively for parameter ranges (union, intersection, `IsOut`, splitting). |
| `Bnd_BoundSortBox`, `Bnd_BoundSortBox2d` | Broad phase: compare one box (or a plane) against a set. Grid/hash based. |
| `Bnd_Tools` | Static helpers, notably conversion to `BVH_Box`. |

### Two `Bnd_Box` details that matter

**The `Gap`.** `Bnd_Box::Enlarge(tol)` does not modify the stored bounds; it raises a separate
gap value which is added to every bound on query. This is how shape tolerance is folded into
bounding boxes without accumulating error over repeated enlargements.

**Open sides / infinite boxes.** A `Bnd_Box` can be open in any of ±X/±Y/±Z, representing an
unbounded region — how an infinite plane or a full cylinder is bounded. `IsWhole()`,
`IsVoid()`, `IsOpenXmin()` … Code that reads `Get(xmin,…,zmax)` without checking openness gets
`±Precision::Infinite()` values.

### `Bnd_OBB`

Built either from a point set (by covariance analysis: compute the inertia tensor, take its
eigenvectors as the axes — `math_Jacobi`) or, optionally, by the more expensive
DiTO-style algorithm for a tighter fit. `IsOut(other)` uses the **separating axis theorem**
(15 candidate axes: 3 + 3 + 9 cross products).

OBBs matter because AABBs of long thin diagonal features (a rotated pipe) are terrible, and
that is exactly the case where boolean broad-phase falls over. `BRepBndLib::AddOBB` builds
them for shapes.

## `BVH` — bounding volume hierarchies

A properly engineered, templated BVH library (`BVH_Tree<T, N>`, where `T` is the scalar and
`N` the dimension). Structure-of-arrays node layout — `MinPoint`/`MaxPoint` arrays plus
`NodeInfoBuffer` — so it is cache- and GPU-friendly. This is what feeds the ray tracer.

### Builders (`BVH_Builder` hierarchy)

| Builder | Strategy |
|---|---|
| `BVH_BinnedBuilder` | **SAH with binning.** The quality default. |
| `BVH_SweepPlaneBuilder` | Full-sweep SAH — better trees, slower build. |
| `BVH_SpatialMedianBuilder` | Split at the spatial median. Fast, mediocre. |
| `BVH_LinearBuilder` | **LBVH**: Morton codes + radix sort (`BVH_RadixSorter`). Near-linear build time; the choice when the geometry changes every frame. |
| `BVH_QueueBuilder` + `BVH_BuildQueue`/`BVH_BuildThread` | Parallel build infrastructure shared by the above. |

### Content abstraction

`BVH_Set<T,N>` is "a collection of things with boxes" — you implement `Size()`, `Box(i)`,
`Center(i, axis)`, `Swap(i,j)` and the builders can sort it in place.
`BVH_ObjectSet`, `BVH_PrimitiveSet`, `BVH_BoxSet`, `BVH_IndexedBoxSet`, `BVH_Triangulation`
are the concrete ones. `BVH_Geometry` aggregates object BVHs into a two-level hierarchy
(top-level over objects, bottom-level per object) — the standard TLAS/BLAS split.

### Queries

- `BVH_Traverse` — CRTP base for "descend the tree, reject by box, accept by leaf". You
  override `RejectNode` and `Accept`.
- `BVH_Distance`, `BVH_PairDistance` — nearest point / closest pair of two trees.
- `BVH_Ray`, `BVH_Tools` — ray/box, ray/triangle, point/box/triangle primitives.
- `BVH_DistanceField` — voxelised signed distance field built from a BVH.

### Where it is used in the kernel

- `BRepExtrema_TriangleSet`/`ShapeProximity`/`SelfIntersection` — mesh-based proximity.
- `IntTools`/BOP broad phase (`BOPTools_BoxTree`, built on `BVH_BoxSet`).
- `BRepMesh` for point location.
- Visualization selection and the OpenGL ray tracer (out of scope here).

## Choosing between the acceleration structures

| Need | Use |
|---|---|
| "Is there already a node/vertex within tolerance of this point?" | `NCollection_CellFilter` |
| "Which of these N boxes overlap this box?" | `BOPTools_BoxTree` / `BVH_BoxSet`, or legacy `Bnd_BoundSortBox` |
| Ray casting, closest-pair, mesh proximity | `BVH_Tree` + a `BVH_Traverse` subclass |
| Tight bound on a rotated/elongated shape | `Bnd_OBB` |
| Interval arithmetic on parameters | `Bnd_Range` |
