# `NCollection` — Containers and Allocators

`src/FoundationClasses/TKernel/NCollection/`

OCCT's own container library. It predates usable STL-across-DLL-boundaries and never went
away, because two of its features are load-bearing for the kernel: **pluggable allocators**
and **spatial indexes**.

## Why not just use the STL

1. **Allocator injection at the container level.** Every `NCollection_*` container takes a
   `Handle(NCollection_BaseAllocator)` in its constructor. Algorithms create one
   bump-pointer arena, hand it to every container they build, and free everything in O(1) at
   the end. Boolean ops, meshing and healing all do this. `NCollection_OccAllocator<T>`
   adapts an OCCT allocator to the STL allocator concept for the reverse direction.
2. **1-based, `Lower()`/`Upper()`-bounded arrays.** `NCollection_Array1<T>(1, n)` mirrors the
   Fortran-derived math code the kernel grew out of. Index arithmetic in `BSplCLib`,
   `math_Matrix` etc. assumes it.
3. **Domain-specific structures** the STL has no equivalent for (below).

## The allocators

| Class | Behaviour |
|---|---|
| `NCollection_BaseAllocator` | Interface: `Allocate`, `Free`. `CommonBaseAllocator()` = the default heap one. |
| `NCollection_IncAllocator` | **The important one.** Bump-pointer / arena. Allocates ~12 KB blocks from the OS, hands out aligned chunks, `Free()` is a no-op, destructor releases all blocks at once. Not thread-safe by default (`SetThreadSafe()` to opt in); the recommended pattern is one arena per worker thread. |
| `NCollection_AccAllocator` | Accumulating allocator that *can* actually free individual blocks; slower, used where lifetimes are irregular. |
| `NCollection_HeapAllocator` | Straight `malloc`/`free`. |
| `NCollection_AlignedAllocator` | Explicit alignment (SIMD, GPU upload buffers). |
| `NCollection_WinHeapAllocator` | Dedicated Win32 heap, for fragmentation control. |

**Reading tip:** when you see an algorithm's constructor taking or creating an
`NCollection_IncAllocator`, that is the signal that the whole algorithm's intermediate data
is arena-scoped and you should not expect individual `delete`s.

## Container catalogue

Value containers (allocator-aware, 1-based where indexed):

- `Array1<T>`, `Array2<T>` — fixed-size, optionally wrapping caller memory.
- `HArray1<T>`, `HArray2<T>`, `HSequence<T>` — `Handle`-managed (`Standard_Transient`)
  versions. The `H` prefix always means this.
- `List<T>`, `Sequence<T>` — singly-linked list; sequence = list with indexed access.
- `Vector<T>` (deprecated) → `DynamicArray<T>` — chunked growable array with stable element
  addresses (no reallocation-invalidates-pointers).
- `LinearVector<T>` — contiguous growable.
- `Map<T>`, `DataMap<K,V>`, `DoubleMap`, `IndexedMap<T>`, `IndexedDataMap<K,V>`,
  `OrderedMap`/`OrderedDataMap`, `FlatMap`/`FlatDataMap` (open addressing, newer).
  **`IndexedMap`/`IndexedDataMap` are used everywhere** — they give both O(1) lookup and a
  stable 1..N integer index, which is how OCCT algorithms turn shapes into array subscripts.
- `SparseArray<T>` — index→value with holes, block-allocated.
- `AliasedArray` — array with runtime-selected element size (used by `Poly_ArrayOfNodes`
  for single/double precision node storage).
- `UtfString`/`UtfIterator` — UTF-8/16/32 conversion; `NCollection_String`.
- `Vec2/3/4`, `Mat3`, `Mat4` — small POD linear algebra for visualization (not `gp`).
- `Lerp`, `StlIterator`, `Iterator`, `IndexedIterator`, `ItemsView`, `ForwardRange` — glue.

### `NCollection_PackedMap<IntType>`

Bitset-backed integer set. Integers are grouped into blocks of 32/64 and stored as a mask
plus a block key. Set operations (`Union`, `Intersection`, `Subtraction`, `Difference`,
`IsSubset`, …, in `NCollection_PackedMapAlgo`) are word-parallel. `TColStd_PackedMapOfInteger`
is the classic instantiation.

Used wherever a dense set of indices must be manipulated with set algebra — for example
triangle/node selection, and BOP's index sets.

## Spatial indexes

These are the kernel-relevant part of `NCollection` and are easy to miss.

### `NCollection_UBTree<TheObjType, TheBndType>`

"Unbalanced binary tree" of bounding volumes. Each node splits its object set in two; each
node stores the bounding volume of its subtree. `TheBndType` needs only `Add`, `IsOut`,
`SquareExtent`. Query is by deriving from `UBTree::Selector` and overriding `Reject(bnd)` /
`Accept(obj)` — the tree calls you back, you decide.

`NCollection_UBTreeFiller` shuffles objects with a deterministic RNG before insertion,
because inserting spatially-sorted data into an unbalanced tree degenerates it into a list.
**Always fill through the filler.**

`NCollection_EBTree` adds removal (E = "extended"), maintaining an object→node map.

This is what `Bnd_BoundSortBox`-style broad-phase queries and several older algorithms use.

### `NCollection_CellFilter<Inspector>`

**Uniform spatial hash grid.** You give it a cell size; it buckets points/objects by
`floor(coord / cellSize)` per dimension into a `DataMap` keyed by the integer cell tuple. To
query, you supply an `Inspector` with `Point()`, `Coord()`, and `Inspect(target)`, and call
`Inspect(pmin, pmax, inspector)` which visits everything in the covered cells.

This is the workhorse for **"have I already created a vertex/node here?"** — the classic
coincidence-merging problem. `BRepMesh`, `BRepBuilderAPI_Sewing` and BOP all use it. Choosing
the cell size ≈ the merge tolerance is what makes it O(n) rather than O(n²).

### `NCollection_KDTree`

k-d tree with builder policies. Newer, used for nearest-neighbour rather than range queries.

## Relationship to `BVH`

`NCollection`'s trees are *generic and small*. When you need a real, tuned BVH — SAH/binned
builds, radix-sorted LBVH, ray traversal, GPU-friendly layout — that is the separate `BVH`
package in `TKMath` (see `01-foundation/08-bnd-bvh.md`). The rough division:

- `CellFilter` → coincidence/merging within a tolerance.
- `UBTree`/`EBTree` → legacy broad-phase over boxes.
- `BVH` → modern broad-phase, ray casting, distance queries, and the visualization/selection path.
