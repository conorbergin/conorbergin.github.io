# Reading OCCT Source Without Losing Your Mind

## File extensions

| Ext | Meaning |
|---|---|
| `.hxx` | Header. **This is where the documentation is.** OCCT class comments (`//!`) are frequently the only spec that exists. |
| `.cxx` | Implementation. |
| `.lxx` | Inline implementations, `#include`d at the bottom of a `.hxx`. Legacy of the CDL code generator. |
| `.gxx` | "Generic" implementation — a poor man's template. Textually `#include`d into a `.cxx` after `#define`ing the type names. Used heavily in the intersection packages (`IntImp`, `IntWalk`, `IntStart`). |
| `.pxx` | Private header, included by exactly one or two `.cxx` in the same package. |
| `FILES.cmake` | The authoritative list of files in a package. If a file is not here it is not compiled. |
| `PACKAGES.cmake` | The list of packages in a toolkit. |
| `EXTERNLIB.cmake` | The toolkit's link dependencies — **the fastest way to learn the layering.** |

When you meet a `.gxx`, find the `#include <Foo.gxx>` line to see which concrete instantiation
you are looking at. e.g. `IntImp_Int2S.gxx` is instantiated several times with different
`ThePSurface`/`TheISurface` macro definitions.

## Naming conventions

OCCT has no C++ namespaces (except a small `opencascade::`). The package name is a prefix:

```
Package_ClassName
```

- `Geom_BSplineCurve` — class `BSplineCurve` in package `Geom`.
- `BRepAlgoAPI_Fuse` — class `Fuse` in package `BRepAlgoAPI`.
- A class named exactly like its package (`BSplCLib`, `BRepTools`, `Precision`, `BRepLib`) is
  a **static-method-only utility class**, the package's "free functions".

Prefix semantics you can rely on:

| Prefix pattern | Meaning |
|---|---|
| `gp_` | Value-type geometric primitive, no heap, no handle. |
| `Geom_` / `Geom2d_` | Heap-allocated, handle-managed parametric geometry. |
| `TopoDS_` | Topology. |
| `BRep_` | Geometry↔topology binding and its internal `T*` classes. |
| `BRepXxx` | An algorithm `Xxx` lifted to operate on shapes. e.g. `Extrema` → `BRepExtrema`, `GProp` → `BRepGProp`, `Bnd`/`BndLib` → `BRepBndLib`. **This is a systematic pattern.** |
| `XxxAPI_` | The user-facing façade over a messier internal engine: `BRepAlgoAPI`, `BRepPrimAPI`, `BRepOffsetAPI`, `BRepFilletAPI`, `GeomAPI`, `Geom2dAPI`, `BRepBuilderAPI`. **Start here when you want to know what an algorithm is for; go inward when you want to know how.** |
| `Adaptor2d_`/`Adaptor3d_`/`GeomAdaptor_`/`BRepAdaptor_` | The uniform-evaluator abstraction. See `02-modeling-data/adaptors.md`. |
| `TopTools_`, `TColStd_`, `TColgp_` | Instantiated collections. `TColStd_`/`TColgp_` are now deprecated aliases. |
| `_HArray1Of…`, `Handle(...)` | The "H" prefix = handle-managed (refcounted) version of a value collection. |
| `Int*` | Intersection. There are ~15 of these packages; see `04-intersection/00-map.md`. |
| `Shape*` | Shape healing (`TKShHealing`), *not* general shape utilities. |
| `TopOpeBRep*` | **Legacy** boolean engine. Superseded by `BOPAlgo`. |

## The handle/RTTI idiom

```cpp
Handle(Geom_Curve) aCurve = new Geom_BSplineCurve(...);          // refcounted, intrusive
Handle(Geom_BSplineCurve) aBS = Handle(Geom_BSplineCurve)::DownCast(aCurve);
if (aCurve->IsKind(STANDARD_TYPE(Geom_BoundedCurve))) { ... }
```

`Handle(X)` is a macro for `opencascade::handle<X>`, an intrusive refcounted pointer with the
counter living in `Standard_Transient`. Detail in `01-foundation/tkernel-standard.md`.

Classes declare their RTTI with `DEFINE_STANDARD_RTTIEXT(This, Parent)` in the header and
`IMPLEMENT_STANDARD_RTTIEXT(This, Parent)` in the `.cxx`.

## Algorithm object conventions

Almost every OCCT algorithm is a **stateful object**, not a function:

```cpp
BRepAlgoAPI_Fuse anOp(aShape1, aShape2);
anOp.Build();                    // or the ctor already built it
if (!anOp.IsDone()) { ... }
const TopoDS_Shape& aRes = anOp.Shape();
```

Common members: `Perform()`/`Build()`, `IsDone()`, `NbSolutions()`/`NbExt()`, indexed accessors.
Error reporting historically used `Standard_Failure` exceptions and boolean `IsDone`; newer code
uses `Message_Report`/`Message_Alert` (see `01-foundation/tkernel-message.md`) and
`BRepAlgoAPI` exposes `HasErrors()`/`DumpErrors()`.

**Result access is usually by reference into the algorithm object.** Destroying the algorithm
before copying the result out is a classic bug.

## Where documentation actually lives

1. Header `//!` comments — richest source, often includes the reference paper.
2. `dox/user_guides/` — Doxygen prose: `modeling_data`, `modeling_algos`, `shape_healing`,
   `mesh`, `foundation_classes`, `boolean_operations`.
3. `dox/specification/brep_format.md` — the `.brep` file format, which doubles as an exact
   spec of the data model.
4. `src/**/README.md` — a *new* convention. Only ~10 exist so far, and they cover exactly the
   recently-rewritten packages (`BRepGraph`, `BRepGraphInc`, the `Math*` split, `TKHelix`).
   These are by far the best-written docs in the tree.
5. `tests/` — Draw Tcl scripts. The definitive answer to "what is this algorithm supposed to do".
6. `**/GTests/` — a *new* convention: real GoogleTest unit tests colocated with each toolkit.
   Very useful as executable examples.
