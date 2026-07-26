# Parallelism and Threading

Where OCCT is parallel, where it is thread-safe, and where it is neither.

## The abstraction: `OSD_Parallel`

```cpp
OSD_Parallel::For(0, aNb, [&](int i) { /* work on item i */ }, isNoParallel);
OSD_Parallel::ForEach(begin, end, functor, isNoParallel);
```

Backed by **Intel TBB** when built with `USE_TBB=ON`, otherwise by an internal thread pool
(`OSD_ThreadPool`). Every parallel loop in the kernel goes through this, so TBB availability
is a build-time performance decision that affects BOP, meshing and `BRepGraph` population.

`OSD_ThreadPool::DefaultPool()` is the shared pool; algorithms that need their own use
`Launcher`.

## Where the kernel is actually parallel

| Area | What is parallelised | Switch |
|---|---|---|
| **Boolean operations** | The pairwise interference computations in `BOPAlgo_PaveFiller` (V/V, V/E, E/E, V/F, E/F, F/F), via `BOPTools_Parallel`. The building phase is largely sequential. | `BRepAlgoAPI_*::SetRunParallel(true)`, `BOPAlgo_Options::SetParallelMode` |
| **Meshing** | Per-face triangulation in `BRepMesh_FaceDiscret`, and edge discretisation. Faces are independent once edges are done — a clean parallel decomposition. | `IMeshTools_Parameters::InParallel` |
| **`BRepGraph` population** | Parallel face extraction; registration is sequential. | `BRepGraph_ParallelPolicy` |
| **BVH construction** | `BVH_QueueBuilder` + `BVH_BuildQueue` + `BVH_BuildThread`. | builder choice |
| **`GeomLib_CheckCurveOnSurface`** | The sampled deviation measurement. | internal |
| **Visualization** | Out of scope here. |

Note the pattern in the first three: **compute independently in parallel, then register/merge
sequentially.** That is the only shape that works when the output is a shared graph with
identity semantics.

## Thread-safety rules

### Handles and refcounts

`Standard_Transient::myRefCount_` is a `std::atomic_int`, so **copying handles from multiple
threads is safe**. The *pointee* is not protected — concurrent mutation of the same object is
a data race like any other.

### `Geom` objects

Const evaluation (`Value`, `D0`…`DN`) of a `Geom_Curve`/`Surface` is thread-safe **except**
where the object caches. `Geom_BSplineCurve` historically kept a mutable span cache; check
before sharing one across threads in a hot loop. The safe pattern is one adaptor
(`GeomAdaptor_Curve`) **per thread** over the same `Geom` object — adaptors are cheap and own
their own caches.

This is also part of why `GeomGridEval` exists: batch evaluation avoids the per-point cache
entirely.

### `TopoDS` shapes

Reading a shape's topology concurrently is safe. **Any operation that writes to a `TShape` is
not**, and several apparently-read-only operations write:

- `BRep_Builder::UpdateEdge`/`UpdateVertex` — obviously.
- **Triangulation storage** — meshing writes `Poly_Triangulation` into `BRep_TFace`. This is
  why parallel meshing must partition by face.
- Tolerance updates during booleans (unless `SetNonDestructive(true)` / safe-processing mode).

`BRepAlgoAPI_BuilderAlgo::SetNonDestructive(true)` and
`BOPAlgo_Options`' safe-processing mode exist precisely so a boolean does not mutate its
inputs, which matters when the same shape is an argument to several concurrent operations.

### Allocators

`NCollection_IncAllocator` is **not thread-safe by default** (`SetThreadSafe()` opts in). The
documented recommendation is **one arena per worker thread**, which is what the parallel
algorithms do.

### `IntTools_Context`

The classifier/projector cache is **per-operation, not shared across threads**. Parallel BOP
creates one context per thread (`BOPAlgo_Options::myContext` handling).

### `BRepGraph`

Explicitly documented:

- const query paths are designed for concurrent read;
- the shape cache is protected by a `shared_mutex`;
- **mutation must be externally serialised**;
- `BeginDeferredInvalidation()`/`EndDeferredInvalidation()` batches invalidation for bulk
  edits — it batches *invalidation only*, and does not make concurrent `Mut*()` calls safe.

## Global state to be aware of

| Global | Effect |
|---|---|
| `BRepBuilderAPI::Precision(p)` | The default tolerance for builders. Process-wide. |
| `UnitsMethods::SetCasCadeLengthUnit` | Consulted by data exchange. |
| `Message::DefaultMessenger()` | Shared sink; printers must be thread-safe. |
| `Standard_ErrorHandler` / `OSD::SetSignal()` | Signal handlers are per-thread; `SetSignal` must be called on each thread that needs them. |
| `Standard_CLocaleSentry` | Changes the C locale — **process-wide**, so using it concurrently with locale-dependent code in another thread is unsafe. |
| Memory manager env vars (`MMGT_OPT`, …) | Read once at startup. |

## Practical guidance

- Turn on `SetRunParallel(true)` for booleans on non-trivial shapes; it is a real win and the
  results are deterministic.
- Parallel meshing scales well because faces are independent after the edge pass.
- To parallelise your *own* code over a shape: partition by face, give each worker its own
  adaptors, its own `IntTools_Context`, and its own `NCollection_IncAllocator`; write results
  into per-worker containers and merge at the end. Never write into shared `TShape`s.
- Do not assume an OCCT class is thread-safe because its methods are `const`. Look for
  `mutable` members.
