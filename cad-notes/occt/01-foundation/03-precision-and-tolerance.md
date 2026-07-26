# `Precision` and the Tolerance Model

`src/FoundationClasses/TKernel/Precision/Precision.hxx`

**Read this before anything else.** Nearly every surprising behaviour in a B-Rep kernel is a
tolerance behaviour, and OCCT's tolerance design is opinionated.

## The constants

All `static constexpr double`:

| Function | Value | Meaning |
|---|---|---|
| `Precision::Confusion()` | `1e-7` | Two 3D points are the same point. The base unit of everything else. |
| `Precision::SquareConfusion()` | `1e-14` | Convenience, avoids `sqrt`. |
| `Precision::Angular()` | `1e-12` | Two angles/directions are the same. Note: **much tighter than Confusion**, and dimensionless. Usable on dot products because `sin θ ≈ θ` for small θ. |
| `Precision::Intersection()` | `Confusion() * 0.01` = `1e-9` | "A solution has been reached" for intersection iterations — deliberately *tighter* than Confusion so that intersection output is comfortably inside the tolerance its consumers will use. |
| `Precision::Approximation()` | `Confusion() * 10` = `1e-6` | Target for approximation/fitting — deliberately *looser*, because demanding 1e-7 from a fitter explodes the pole count for no modelling benefit. |
| `Precision::Computational()` | `DBL_EPSILON` ≈ `2.22e-16` | Machine epsilon. **Explicitly documented as not for geometric comparison** — it is for divide-by-zero guards and convergence floors. (Recent addition; before it, code open-coded `RealEpsilon()`.) |
| `Precision::Infinite()` | `2e+100` | The "infinite" marker. `IsInfinite(x)`, `IsPositiveInfinite`, `IsNegativeInfinite`. |
| `Precision::PConfusion()` | `Confusion()*0.01` = `1e-9` | Parametric confusion, *default* form. |
| `Precision::PConfusion(T)` | `Confusion()/T` | Parametric confusion given a *parametric resolution* `T`. |
| `Precision::Parametric(P, T)` | `P / T` | The general conversion. |
| `Precision::PIntersection()`, `PApproximation()` | analogous | |

## The two-space idea

This is the conceptual core and the header spends a page on it.

There are two spaces:

- **Real space** — millimetres (by convention; OCCT coordinates are dimensionless, but every
  default is tuned as if 1.0 = 1 mm).
- **Parametric space** — 1D along a curve, 2D on a surface. Parameters have no units.

A tolerance in one does **not** translate to the other by a constant. If a curve is `P(t)`,
then

```
|t2 - t1| < ParametricTolerance      means "same parameter"
dist(P(t1), P(t2)) < RealTolerance   means "same point"
```

These agree only if `|P'(t)|` is ~1. The bridge is the **parametric resolution** `T`:
roughly `T = |dP/dt|`, i.e. how much real distance one unit of parameter buys you. Then

```
ParametricTolerance = RealTolerance / T          // Precision::Parametric(P, T)
```

Every `Geom_*` and `Adaptor*` class implements `Resolution(R3d)` — "give me the parametric
tolerance corresponding to real tolerance `R3d`". A circle of radius `r` returns `R3d / r`.
A line returns `R3d`. A B-spline returns an estimate from the pole polygon.

**The single most common source of bugs when writing OCCT code is passing a 3D tolerance
where a parametric one is wanted, or vice versa.** The no-argument `PConfusion()` returning
`1e-9` is a hardcoded guess that assumes `T ≈ 100`; it is a convenience, not a correct answer.

## What `Precision` is *not*

The header is explicit: low-level geometric algorithms take tolerances **as arguments**, and
should not call `Precision::` directly. `Precision::` values are **defaults for high-level
callers to seed with**. The real tolerance in a modelling operation comes from the shape.

## The shape tolerance model

This is where B-Rep tolerance actually lives, and it is the reason OCCT can represent
"nearly valid" solids at all.

Every `TopoDS_Vertex`, `TopoDS_Edge` and `TopoDS_Face` stores its own tolerance
(`BRep_Tool::Tolerance(...)`). The semantics:

- **Vertex tolerance `tv`** — a *sphere* of radius `tv` around the vertex point. Every curve
  and surface incident on that vertex must pass within that sphere.
- **Edge tolerance `te`** — a *pipe* of radius `te` around the 3D curve. Every pcurve of that
  edge, evaluated on its surface, must lie inside the pipe. Also, the adjacent faces' surfaces
  must be within `te` of the curve.
- **Face tolerance `tf`** — a *thickened surface* of half-width `tf`.

Invariants OCCT tries to maintain (`BRepCheck` verifies them):

```
tol(vertex) >= tol(edge) >= tol(face)      for incident shapes
```

i.e. tolerances grow *upward* toward vertices. A vertex where three sloppy edges meet must
have a tolerance large enough to contain all of them.

Consequences you will meet constantly:

- **Tolerance inflation.** Every boolean, fillet or healing pass can only ever *increase*
  tolerances (or rebuild geometry). Repeated operations on the same solid degrade it.
  `ShapeFix` and `BRepLib::SameParameter` exist to fight this.
- **`SameParameter`.** An edge is "same parameter" if, for every parameter `t`,
  `C3d(t) ≈ S(Cuv(t))` for all its pcurves, within `te`. This makes the parameter of the 3D
  curve directly usable as the parameter of every pcurve — enormously simplifying every
  algorithm that walks an edge. Nearly all OCCT algorithms *assume* it. `BRepLib::SameParameter`
  restores the property by enlarging `te`, or by reapproximating.
- **`SameRange`.** The first/last parameters agree across all representations of the edge.
- A "valid" solid in OCCT means *valid within its tolerances*, not exactly closed. Two faces
  meeting at an edge do not share a mathematical curve — they share an edge whose tolerance
  pipe contains both surface boundaries.

See `12-theory/02-tolerance-model.md` for the deeper discussion and
`02-modeling-data/brep-representations.md` for how it is stored.

## Practical numbers

- Default vertex tolerance for a freshly-built shape: `Precision::Confusion()` = 1e-7.
- `BRepBuilderAPI::Precision(t)` sets the global default used by the builders.
- STEP import routinely produces shapes with edge tolerances of 1e-3 or worse; this is
  the normal cause of "boolean fails on imported geometry".
- `Precision::Infinite()` (2e100) is used to represent unbounded surfaces/`Bnd_Box`es.
  Do not compare against `HUGE_VAL`; OCCT will never produce it.
