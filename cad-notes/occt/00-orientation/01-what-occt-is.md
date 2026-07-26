# What OCCT Is, Structurally

Source: Open CASCADE Technology, `master` @ `37dd5686` ("Bump version to 8.0.1.dev"), July 2026.

## One-paragraph summary

OCCT is a **boundary-representation (B-Rep) geometric modelling kernel** written in C++98-era
C++ that has been progressively modernised. It is built as a stack of layers, each of which is
mostly usable on its own:

```
Draw / DataExchange / Visualization / ApplicationFramework   <- not covered here
──────────────────────────────────────────────────────────
ModelingAlgorithms   booleans, fillets, offsets, sweeps, meshing, healing
ModelingData         Geom (pure geometry), TopoDS/BRep (topology + geometry binding)
FoundationClasses    TKernel (memory, RTTI, collections), TKMath (gp, math, B-spline core)
```

The **geometry kernel** proper — what this note set is about — is
`FoundationClasses` + `ModelingData` + `ModelingAlgorithms`. Everything above that
(`Visualization`, `ApplicationFramework`/OCAF, `DataExchange`/STEP/IGES, `Draw`) is application
plumbing and deliberately out of scope.

## The central architectural idea

OCCT separates three concerns that many kernels conflate:

1. **Geometry** (`Geom`, `Geom2d`, `gp`) — pure parametric functions. A `Geom_Surface` knows
   how to evaluate `S(u,v)` and its derivatives. It has no notion of trimming, of adjacency,
   or of tolerance. Geometry is *unbounded or naturally bounded*, never "the actual face".
2. **Topology** (`TopoDS`, `TopAbs`) — pure combinatorics and orientation. A `TopoDS_Face`
   is a node in a tree with an orientation flag and a location. It carries *no geometry itself*.
3. **The binding layer** (`BRep`) — attaches geometry to topology and, crucially, attaches
   **tolerances**. A `BRep_TEdge` holds a list of *representations*: a 3D curve, one or more
   2D pcurves each paired with a surface, a polygon, etc. This many-representations-per-edge
   design is the single most important structural fact about OCCT.

Everything else — adaptors, intersections, booleans — is built on the ability to ask
"give me a uniform evaluator for whatever this thing is" and "how close is close enough here".

## Module → toolkit map (geometry-relevant only)

| Module | Toolkit | What lives there |
|---|---|---|
| FoundationClasses | `TKernel` | `Standard` (memory/RTTI/exceptions), `NCollection` (containers), `Precision`, `Message`, `OSD`, `TCollection`, `Quantity`, `Units`, `Storage`/`FSD` |
| FoundationClasses | `TKMath` | `gp` (primitives), `math` + `Math*` (numerics), `BSplCLib`/`BSplSLib`/`PLib` (spline core), `Convert`, `ElCLib`/`ElSLib`, `Bnd`, `BVH`, `Poly`, `TopLoc`, `CSLib`, `GeomAbs` |
| ModelingData | `TKG2d` | `Geom2d`, `Adaptor2d`, `Geom2dAdaptor`, `Geom2dEval`, `Geom2dGridEval`, `Geom2dHash` |
| ModelingData | `TKG3d` | `Geom`, `Adaptor3d`, `GeomAdaptor`, `GeomEval`, `GeomGridEval`, `GeomHash`, `TopAbs`, `AdvApprox` |
| ModelingData | `TKGeomBase` | Everything that *computes on* geometry without topology: `Extrema`, `Approx`, `AppDef`, `AppCont`, `AppParCurves`, `AdvApp2Var`, `ProjLib`, `GeomConvert`, `GeomLib`, `GCPnts`, `GProp`, `IntAna`, `BndLib`, `GC`/`gce` |
| ModelingData | `TKBRep` | `TopoDS`, `TopTools`, `TopExp`, `BRep`, `BRepAdaptor`, `BRepLProp`, `BRepTools`, `BinTools`, **`BRepGraph`/`BRepGraphInc`** |
| ModelingAlgorithms | `TKGeomAlgo` | The intersection stack (`Int*`), `GeomFill`, `GeomAPI`, `Plate`/`GeomPlate`, `Gcc*`, `Hatch`, `Law`, `FairCurve` |
| ModelingAlgorithms | `TKTopAlgo` | `BRepBuilderAPI`, `BRepLib`, `BRepCheck`, `BRepClass*`, `BRepExtrema`, `BRepGProp`, `MAT`/`Bisector` |
| ModelingAlgorithms | `TKBO` | Boolean operations: `BOPDS`, `BOPAlgo`, `BOPTools`, `IntTools`, `BRepAlgoAPI` |
| ModelingAlgorithms | `TKBool` | `BRepFill`, `BRepProj`, `BRepAlgo` (utilities only) + the **legacy** `TopOpeBRep*` boolean engine, retained for `TKFillet` |
| ModelingAlgorithms | `TKPrim` | `BRepPrim`, `BRepPrimAPI`, `BRepSweep`, `Sweep` |
| ModelingAlgorithms | `TKOffset` | `BRepOffset`, `BRepOffsetAPI`, `BiTgte`, `Draft` |
| ModelingAlgorithms | `TKFillet` | `Blend`, `BlendFunc`, `BRepBlend`, `ChFi2d`/`ChFi3d`/`ChFiDS`/`ChFiKPart`, `BRepFilletAPI` |
| ModelingAlgorithms | `TKShHealing` | `Shape*` healing stack |
| ModelingAlgorithms | `TKMesh` | `BRepMesh`, `IMeshData`, `IMeshTools`, `BRepMeshData` |
| ModelingAlgorithms | `TKHLR` | `HLRBRep`, `HLRAlgo`, `Contap` — hidden line removal |
| ModelingAlgorithms | `TKFeat` | `BRepFeat`, `LocOpe` — local feature ops |
| ModelingAlgorithms | `TKHelix` | `HelixGeom`, `HelixBRep` — recent addition |
| ModelingAlgorithms | `TKExpress` | `Expr`, `ExprIntrp` — symbolic expressions (peripheral) |

## What "recently reorganised" means concretely

Three things changed in the 8.0 timeframe and they matter a lot when reading the source:

1. **The `src/` tree is now `src/<Module>/<Toolkit>/<Package>/`.** Before, `src/` was a flat
   list of ~700 package directories. Any tutorial or blog post older than ~2024 will give you
   paths that no longer exist.
2. **The `Standard_*` scalar typedefs and the `TColStd_*`/`TColgp_*` collection typedefs are
   deprecated.** See `src/FoundationClasses/TKernel/Standard/Standard_TypeDef.hxx`: `Standard_Integer`,
   `Standard_Real`, `Standard_Boolean`, `Standard_True`/`False` are all marked
   `Standard_DEPRECATED`. New code uses plain `int`, `double`, `bool` and
   `NCollection_Array1<double>` directly. The old names survive in
   `src/Deprecated/NCollectionAliases/` as deprecated typedef headers.
3. **Several new packages were carved out of overloaded ones** — see
   `00-orientation/03-whats-new.md`. The big ones are `BRepGraph`/`BRepGraphInc`
   (a whole new topology store), the `Math*` split of the `math` package, and the
   `GeomEval`/`GeomGridEval`/`GeomHash` triple.

## How to read the rest of these notes

- `01-foundation/` — the substrate. Read `precision-and-tolerance.md` first; it is the
  conceptual key to the whole kernel.
- `02-modeling-data/` — the data model. Read `topods-shape-model.md` and
  `brep-representations.md` before any algorithm note.
- `03-geometry-base/` … `11-hlr-misc/` — algorithms, roughly in dependency order.
- `12-theory/` — the mathematics, extracted out of the code notes so it can be read
  standalone.
- `13-appendix/` — naming conventions, build layout, how to run things.
