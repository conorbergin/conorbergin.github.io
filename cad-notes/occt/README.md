# OCCT — Architecture and Computational-Geometry Notes

Notes on the **geometry kernel** of Open CASCADE Technology, read from `master` at commit
`37dd5686` ("Bump version to 8.0.1.dev"), July 2026.

**Scope.** `FoundationClasses` + `ModelingData` + `ModelingAlgorithms`. Deliberately excluded:
`Visualization`, `ApplicationFramework`/OCAF, `DataExchange` internals, `Draw` internals, and
code that has been superseded (with one exception, noted below, that is still load-bearing).

**Purpose.** To let you understand the architecture and the underlying computational geometry
without reading 1.5 million lines of repetitive C++.

---

## Read in this order

### Start here

| | |
|---|---|
| [`00-orientation/01-what-occt-is.md`](00-orientation/01-what-occt-is.md) | The structure in one page: modules, toolkits, the geometry/topology/binding split. |
| [`00-orientation/02-reading-the-source.md`](00-orientation/02-reading-the-source.md) | File extensions, naming conventions, the handle/RTTI idiom, where the documentation actually is. |
| [`00-orientation/03-whats-new-in-master.md`](00-orientation/03-whats-new-in-master.md) | **What changed recently.** The `src/` reorganisation, deprecated `Standard_*` types, `BRepGraph`, the `Math*` split, `GeomEval`/`GridEval`/`Hash`. Read this if you learned OCCT before 2024. |
| [`00-orientation/04-dependency-map.md`](00-orientation/04-dependency-map.md) | The toolkit dependency graph, derived from `EXTERNLIB.cmake`. The authoritative layering. |

### The three conceptual keys

If you read only three notes beyond the orientation, read these:

1. [`01-foundation/03-precision-and-tolerance.md`](01-foundation/03-precision-and-tolerance.md)
   and [`12-theory/02-tolerance-model.md`](12-theory/02-tolerance-model.md)
2. [`02-modeling-data/01-topods-shape-model.md`](02-modeling-data/01-topods-shape-model.md)
   and [`02-modeling-data/02-brep-representations.md`](02-modeling-data/02-brep-representations.md)
3. [`02-modeling-data/04-adaptors.md`](02-modeling-data/04-adaptors.md)

---

## `01-foundation/` — TKernel and TKMath

| Note | Covers |
|---|---|
| [01 Standard: memory, RTTI](01-foundation/01-standard-memory-rtti.md) | `Standard_Transient`, handles, RTTI, exceptions, signals, the memory manager |
| [02 NCollection](01-foundation/02-ncollection.md) | Containers, arena allocators, `CellFilter`, `UBTree`, `PackedMap` |
| [03 Precision and tolerance](01-foundation/03-precision-and-tolerance.md) | **The conceptual key.** Real vs parametric space; the shape tolerance model |
| [04 TKernel support](01-foundation/04-tkernel-support.md) | `Message` (progress + alerts), `OSD`, `TCollection`, `Units`, `Resource` |
| [05 gp primitives](01-foundation/05-gp-primitives.md) | Value types, placements, `gp_Trsf` vs `gp_GTrsf` |
| [06 TopLoc locations](01-foundation/06-toploc-locations.md) | Why assemblies are cheap; the shared-tail location list |
| [07 Spline core](01-foundation/07-spline-core.md) | `PLib`, `BSplCLib`, `BSplSLib`, `Convert`. de Boor, knot insertion/removal, exact conics |
| [08 ElCLib / ElSLib](01-foundation/08-elclib-elslib.md) | Canonical parametrisations of every analytic curve and surface, and their singularities |
| [09 math (legacy)](01-foundation/09-math-legacy.md) | The classic numerics, and the function-class abstraction that states every geometric equation |
| [10 Math* (modern)](01-foundation/10-math-modern.md) | The 2025–26 rewrite: `MathUtils/Root/Poly/Lin/Opt/Sys/Integ` |
| [11 Bnd and BVH](01-foundation/11-bnd-bvh.md) | Bounding volumes, OBB, BVH builders and traversal |
| [12 Poly, CSLib, GeomAbs](01-foundation/12-poly-cslib-geomabs.md) | Triangulation containers, normals at singularities, the shared enums |

## `02-modeling-data/` — the data model

| Note | Covers |
|---|---|
| [01 TopoDS shape model](02-modeling-data/01-topods-shape-model.md) | The shape triple, `TShape`, orientation algebra, iteration |
| [02 BRep representations](02-modeling-data/02-brep-representations.md) | `BRep_TVertex/TEdge/TFace`, the representation list, `SameParameter` |
| [03 Geom hierarchy](02-modeling-data/03-geom-hierarchy.md) | Every `Geom`/`Geom2d` class and what to know about it |
| [04 Adaptors](02-modeling-data/04-adaptors.md) | **The central abstraction.** `GetType`, `NbIntervals`, `Resolution`, `TopolTool` |
| [05 BRepTools, history, I/O](02-modeling-data/05-breptools-history-io.md) | `Modification`/`Modifier`, `ReShape`, the history vocabulary, `TopExp` |
| [06 GeomEval / GridEval / Hash](02-modeling-data/06-geom-eval-grid-hash.md) | The three new packages: exact analytic forms, batched evaluation, dedup hashing |
| [07 BRepGraph — why](02-modeling-data/07-brepgraph-why.md) | The new topology store, and the `TopoDS` limitations it answers |
| [08 BRepGraph — data model](02-modeling-data/08-brepgraph-data-model.md) | Ids, UIDs, entity definitions, CoEdge, the assembly DAG |
| [09 BRepGraph — traversal and caches](02-modeling-data/09-brepgraph-traversal-caches.md) | Explorers, split-generation change propagation, layers vs caches |
| [10 The .brep format](02-modeling-data/10-brep-file-format.md) | The grammar as a data-model specification |
| [11 PCurves, seams, periodicity](02-modeling-data/11-pcurves-seams-periodicity.md) | The 2D world; where most subtle bugs live |

## `03-geometry-base/` — TKGeomBase

| Note | Covers |
|---|---|
| [01 Extrema](03-geometry-base/01-extrema.md) | Distances and extremal points; the three-tier analytic/specialised/generic pattern |
| [02 Approximation framework](03-geometry-base/02-approximation-framework.md) | `AppCont`/`AppDef`/`AppParCurves`/`Approx`/`AdvApprox`/`AdvApp2Var`; the MultiLine idea |
| [03 ProjLib, GeomConvert, GeomLib](03-geometry-base/03-projlib-geomconvert-geomlib.md) | Projection, representation conversion, the utility grab-bag |
| [04 GProp, GCPnts, LProp, BndLib, IntAna, GC](03-geometry-base/04-gprop-gcpnts-lprop-bndlib.md) | Mass properties, curve sampling, local differential properties, analytic intersection |

## `04-intersection/` — the intersection stack

| Note | Covers |
|---|---|
| [00 Map of the stack](04-intersection/00-map-of-the-stack.md) | All 15 `Int*` packages and how they relate |
| [01 Results vocabulary](04-intersection/01-results-vocabulary.md) | `IntSurf`, `IntRes2d`, `IntPatch_Line`; transitions |
| [02 Surface ∩ surface](04-intersection/02-surface-surface.md) | `IntPatch`: the dispatcher and the three cases |
| [03 Starting points and walking](04-intersection/03-starting-points-and-walking.md) | `IntStart`, `IntWalk`, `IntImp`. The numerical core |
| [04 Approximating results](04-intersection/04-approximating-results.md) | `ApproxInt`, `GeomInt`: polyline → geometry with shared parametrisation |
| [05 Curves and discrete](04-intersection/05-curves-and-discrete.md) | 2D, curve/surface, polyhedral |

## `05-boolean/` — TKBO

| Note | Covers |
|---|---|
| [01 Architecture](05-boolean/01-architecture.md) | General Fuse, the two phases, and every builder on top |
| [02 BOPDS](05-boolean/02-bopds-data-structure.md) | Paves, pave blocks, common blocks, face info |
| [03 IntTools and BOPTools](05-boolean/03-inttools-and-boptools.md) | The tolerance-aware geometric layer; `BRepAlgoAPI` |
| [04 Legacy TopOpeBRep](05-boolean/04-legacy-topopebrep.md) | The superseded engine, and why 110 kLOC of it survives |
| [05 Debugging booleans](05-boolean/05-debugging-booleans.md) | Practical failure diagnosis |

## `06-topology-algos/` — TKTopAlgo

| Note | Covers |
|---|---|
| [01 BRepBuilderAPI and BRepLib](06-topology-algos/01-brepbuilderapi-breplib.md) | Building shapes; sewing; the repair utilities |
| [02 Classification and checking](06-topology-algos/02-classification-and-checking.md) | 2D/3D classification, `BRepCheck` |
| [03 Measurement and proximity](06-topology-algos/03-measurement-and-proximity.md) | `BRepGProp`, `BRepExtrema`, `BRepBndLib` |
| [04 The medial axis](06-topology-algos/04-medial-axis.md) | `Bisector`, `MAT`, and why 2D offsetting works |

## `07-construction/` — TKPrim, TKOffset, GeomFill

| Note | Covers |
|---|---|
| [01 Primitives and sweeps](07-construction/01-primitives-and-sweeps.md) | `BRepPrim`, the `BRepSweep` topological product, `BRepFill` |
| [02 GeomFill](07-construction/02-geomfill-surface-construction.md) | Trihedron laws, Coons patches, Gordon surfaces, `Plate`/`GeomPlate` |
| [03 Offsets and thickness](07-construction/03-offsets-and-thickness.md) | The offset pipeline, join types, the "simple" alternative |
| [04 Lofting and compatibility](07-construction/04-lofting-and-compatibility.md) | `ThruSections` and the curve-correspondence problem |

## `08-fillets-features/`

| Note | Covers |
|---|---|
| [01 Fillets and chamfers](08-fillets-features/01-fillets-and-chamfers.md) | The five-layer blend stack, from `Blend` to `ChFi3d` |
| [02 Features and local ops](08-fillets-features/02-features-and-local-ops.md) | `BRepFeat`, `LocOpe`, and local vs global operations |

## `09-healing/` — TKShHealing

| Note | Covers |
|---|---|
| [01 Overview](09-healing/01-shape-healing-overview.md) | The package split, `ReShape` context, the `MaxTolerance` clamp |
| [02 ShapeAnalysis](09-healing/02-shapeanalysis.md) | Diagnosis — what "wrong" means, operationally |
| [03 ShapeFix](09-healing/03-shapefix.md) | Repair, hierarchically |
| [04 Upgrade, Custom, Process](09-healing/04-upgrade-custom-process.md) | Splitting, conversion, configurable pipelines |
| [05 Import and interop](09-healing/05-import-and-interop.md) | What a STEP/IGES round-trip does to geometry |

## `10-meshing/` — TKMesh

| Note | Covers |
|---|---|
| [01 BRepMesh architecture](10-meshing/01-brepmesh-architecture.md) | The pluggable pipeline, Delaunay core, range splitters |
| [02 Consuming triangulations](10-meshing/02-consuming-triangulations.md) | Reading the output without the four standard mistakes |

## `11-hlr-misc/`

| Note | Covers |
|---|---|
| [01 Hidden line removal](11-hlr-misc/01-hidden-line-removal.md) | `HLRBRep`, and `Contap`'s silhouette computation |
| [02 GeomAPI, Gcc, Law, Helix](11-hlr-misc/02-geomapi-gcc-law-helix.md) | The public façade, 2D constraint solving, evolution laws, the new helix toolkit |

## `12-theory/` — the mathematics, standalone

| Note | Covers |
|---|---|
| [01 NURBS and B-splines](12-theory/01-nurbs-and-bsplines.md) | Cox–de Boor, blossoming, OCCT's knot convention, exact conics |
| [02 The tolerance model](12-theory/02-tolerance-model.md) | Per-entity tolerance, `SameParameter`, why models degrade |
| [03 Topology theory](12-theory/03-topology-theory.md) | Orientation as an algebra, the two-sided-edge rule, Euler operators and why OCCT lacks them |
| [04 Intersection theory](12-theory/04-intersection-theory.md) | The three algebraic cases, marching, and the starting-point incompleteness |
| [05 Approximation theory](12-theory/05-approximation-theory.md) | Parametrisation, knot placement, MultiLine, variational fairing |
| [06 Numerical methods](12-theory/06-numerical-methods.md) | Which systems arise, in which dimension, and why |
| [07 Degeneracies and singularities](12-theory/07-degeneracies-and-singularities.md) | The catalogue of hard cases |
| [08 Classification theory](12-theory/08-classification-theory.md) | Ray casting, caching, and doing it once |
| [09 Offsets and blends theory](12-theory/09-offsets-and-blends-theory.md) | The curvature obstruction shared by both |
| [10 Meshing theory](12-theory/10-meshing-theory.md) | Delaunay, the parameter-space/3D mismatch, watertightness |
| [11 History and persistent naming](12-theory/11-history-and-persistent-naming.md) | What OCCT provides, and what it cannot |

## `13-appendix/`

| Note | Covers |
|---|---|
| [01 Build and layout](13-appendix/01-build-and-layout.md) | CMake options, `src/` structure, where the docs are |
| [02 Draw and testing](13-appendix/02-draw-and-testing.md) | The Tcl harness, the test corpus, the new GTests |
| [03 Package index](13-appendix/03-package-index.md) | Every package → its toolkit → the note covering it |
| [04 Parallelism](13-appendix/04-parallelism.md) | Where OCCT is parallel, and what is thread-safe |
| [05 Task index](13-appendix/05-task-index.md) | **"I want to do X" → the API.** |
| [06 Glossary](13-appendix/06-glossary.md) | Including the French terms in the source |
| [07 Further reading](13-appendix/07-further-reading.md) | The papers the headers cite, and the standard references |

---

## Conventions in these notes

- Code paths are given relative to `src/`, in the current module/toolkit/package form.
- Class and function names are verbatim from `master` at the stated commit. Where the
  API changed recently, the note says so.
- Cross-references use the note's path, e.g. `12-theory/02`.
- Where a design decision has a clear rationale or a clear cost, the note states it rather
  than just describing the code. Where OCCT is weak, the note says so.
