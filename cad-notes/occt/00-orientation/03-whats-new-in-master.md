# What Changed Recently (state of `master`, mid-2026)

If you learned OCCT from documentation older than ~2024, this page is the diff. All of these
are visible in the tree at `37dd5686`.

## 1. `src/` is now module/toolkit structured

`src/<Module>/<Toolkit>/<Package>/`. Previously `src/<Package>/`. The mapping is in
`src/MODULES.cmake` and each toolkit's `PACKAGES.cmake`.

## 2. The `Standard_*` scalar layer is deprecated

`src/FoundationClasses/TKernel/Standard/Standard_TypeDef.hxx`:

```cpp
Standard_DEPRECATED("Standard_Integer is deprecated, use int directly")
typedef int Standard_Integer;
// ... same for Standard_Real -> double, Standard_Boolean -> bool,
//     Standard_True/False -> true/false
```

Read new signatures as plain `int`/`double`/`bool`. Old code still compiles (with warnings).

## 3. `TColStd_*`, `TColgp_*`, `TColGeom_*` … are deprecated aliases

They now live in `src/Deprecated/NCollectionAliases/` as one-line typedef headers:

```cpp
typedef NCollection_Array1<double> TColStd_Array1OfReal;   // deprecated since 8.0.0
```

New code writes `NCollection_Array1<double>`, `NCollection_Array1<gp_Pnt>` directly.
`TColStd_` still exists as a real package for `TColStd_PackedMapOfInteger` and friends.

## 4. `occ::` namespace

`occ::handle<T>` and `occ::down_cast<T>(h)` (in `Standard_Handle.hxx` /`Standard_Type.hxx`)
are the modern spellings of `Handle(T)` and `Handle(T)::DownCast(h)`. `opencascade::handle`
is the older alias of the same thing.

## 5. `Geom_Curve` / `Geom_Surface` evaluation was inverted

The **pure virtuals are now the value-returning `Eval*` methods**; the classic out-parameter
`D0/D1/D2/D3/DN` are non-virtual inline wrappers:

```cpp
// Geom_Curve.hxx
struct ResD1 { gp_Pnt Point; gp_Vec D1; };
struct ResD2 { gp_Pnt Point; gp_Vec D1, D2; };
struct ResD3 { gp_Pnt Point; gp_Vec D1, D2, D3; };

[[nodiscard]] virtual gp_Pnt EvalD0(double U) const = 0;
[[nodiscard]] virtual ResD1  EvalD1(double U) const = 0;   // etc.

inline void D1(double U, gp_Pnt& P, gp_Vec& V1) const { const ResD1 r = EvalD1(U); ... }
```

Practical consequence: **if you subclass `Geom_Curve`/`Geom_Surface` you now override
`Eval*`, not `D*`.**

## 6. `BRepGraph` / `BRepGraphInc` — a second topology representation

The largest single new thing in the tree (~56 kLOC in `TKBRep`). It is an
**incidence-table / arena-based graph store** for B-Rep, sitting *beside* the classic
`TopoDS`/`BRep` handle-graph rather than replacing it. It adds first-class assembly
(Product/Occurrence), persistent UIDs, generation counters for cache invalidation, an
extensible layer/cache plugin system, and O(1) bulk teardown.

Covered in `02-modeling-data/brepgraph-*.md`. Both READMEs
(`BRepGraph/README.md`, `BRepGraphInc/README.md`) are excellent and worth reading in full.

## 7. The `math` package was split into seven modern header-only packages

`math_*` (the classic 1990s Fortran-transliterated numerics) still exists and is still what
most algorithms call. Alongside it now sit template/namespace-based replacements:

| New package | Replaces / adds |
|---|---|
| `MathUtils` | shared types, config, convergence tests, functor concepts, quadrature weights, bracketing, numerical derivatives, line search |
| `MathRoot` | Newton, bounded Newton, Brent, bisection, bisection-Newton, secant, multi-root scanning, trigonometric solver |
| `MathPoly` | closed-form linear/quadratic/cubic (Cardano)/quartic (Ferrari); Laguerre + deflation for higher degree |
| `MathLin` | LU/Gauss, Crout (LDLᵀ), SVD + pseudo-inverse + condition number, Householder QR, Jacobi eigen, least squares |
| `MathOpt` | Brent/golden 1D; Powell, PSO, differential evolution, multi-start; BFGS, L-BFGS, FRPR, Newton; Uzawa constrained LSQ |
| `MathSys` | generic Newton for `F(X)=0`, plus **allocation-free specialised 2D/3D/4D Newton** with SVD fallback, step limiting, Armijo backtracking; Levenberg–Marquardt |
| `MathInteg` | Gauss-Legendre (fixed/adaptive/composite), Gauss-Kronrod (+ semi-infinite/infinite), tanh-sinh/exp-sinh/sinh-sinh double-exponential, N-D and vector-valued |

Each has a `README.md`. `MathSys_Newton2D` matters most for the geometry kernel: extrema,
projection and surface–surface intersection are all 2D or 4D Newton problems and this is the
allocation-free path for them.

## 8. `GeomEval`, `GeomGridEval`, `GeomHash` (and 2D twins)

Three orthogonal concerns carved out of `Geom`:

- **`GeomEval`** — *analytic representations that `Geom` does not have classes for*:
  ellipsoid, paraboloid, hyperboloid, hyperbolic paraboloid, circular helicoid, circular helix,
  sine wave, and "AHT"/"T" Bezier variants. Plus `GeomEval_RepCurveDesc`/`RepSurfaceDesc`, a
  descriptor + affine parameter-map (`uRep = Scale*u + Offset`) layer that lets a
  `Geom_*` object delegate evaluation to one of these exact forms instead of to
  approximated B-spline poles. This is the mechanism by which OCCT keeps an exact analytic
  representation of surfaces STEP can name but `Geom` cannot.
- **`GeomGridEval`** — batched evaluation of a curve/surface over a **grid of parameters**
  (`NCollection_Array1<double>` in, `NCollection_Array2<gp_Pnt>` out), specialised per
  concrete type. This exists for meshing and tessellation, where per-point virtual dispatch
  and per-point span location were the bottleneck.
- **`GeomHash`** — polymorphic, tolerance-aware hashers and equality comparators for every
  `Geom_Curve`/`Geom_Surface`/`Poly_*` type. Exists for **geometry deduplication**, notably
  `BRepGraph_Deduplicate`. Note the two tolerances: `HashTolerance` (quantisation used to
  build the hash) and `CompTolerance` (used by the equality predicate).

## 9. `TKHelix`

A new toolkit: `HelixGeom` (analytic helix adaptor + B-spline approximation, with taper and
multi-segment/spiral support) and `HelixBRep` (wire construction). Small, self-contained,
and a good worked example of "adaptor + approximation + topological builder".

## 10. Per-toolkit GoogleTest suites

Every toolkit now has a `GTests/` directory (`TKMath/GTests` alone is 45 kLOC). These are the
best executable documentation in the tree — far more approachable than the Draw Tcl tests.

## What has *not* changed

The core model — `TopoDS` + `BRep_TShape` + per-shape tolerance, `Geom` handle hierarchy,
`Adaptor` abstraction, the `BOPAlgo` boolean engine, `BRepMesh`, the healing stack — is
architecturally the same. The reorganisation is real but it is a *repackaging*, not a rewrite.

## What is genuinely legacy in the tree

- `TopOpeBRep`, `TopOpeBRepDS`, `TopOpeBRepBuild`, `TopOpeBRepTool` (~110 kLOC in `TKBool`):
  the pre-2010 boolean engine, superseded by `BOPAlgo`/`TKBO`. Its old API classes
  (`BRepAlgo_Fuse`/`Cut`/`Common`/`Section`) have already been **deleted** from master. What
  keeps the engine alive is the **fillet** code: `ChFi3d`/`ChFiKPart`/`FilletSurf` use
  `TopOpeBRepDS_DataStructure` and `TopOpeBRepBuild_HBuilder` as their own working structures.
  Do not study it to learn how OCCT does booleans. Details in `05-boolean/04`.
- `Standard_Persistent`, `Storage`, `FSD` — the pre-OCAF object database.
- `src/Deprecated/` — nothing but typedef headers.
