# The Tolerance Model

The deepest idea in B-Rep modelling, and the one that most distinguishes kernels from each
other. OCCT's version is a **per-entity tolerance** model.

## The problem it solves

Two faces meet at an edge. Mathematically, the edge should be the exact intersection curve of
the two surfaces. But:

- The intersection of two B-spline surfaces is not a B-spline. It has no exact
  representation, so it must be approximated.
- Even for analytic surfaces, once you offset, fillet, or transform, exactness is lost.
- Data arriving from another kernel was computed with different tolerances entirely.

So the two surfaces do **not** actually share a curve. The kernel must decide how far apart
they may be while still being "the same edge".

Two families of answer exist:

| Approach | How | Used by |
|---|---|---|
| **Global tolerance** | One epsilon for the whole model. Simple; forces all geometry to be recomputed to that accuracy. | Some solid modellers, most mesh libraries |
| **Per-entity tolerance** | Each vertex, edge and face carries its own. Geometry is never forced; the tolerance records the achieved accuracy. | **OCCT**, Parasolid (differently), ACIS |

## OCCT's model, precisely

Each `TopoDS_Vertex`, `TopoDS_Edge`, `TopoDS_Face` stores a tolerance
(`BRep_Tool::Tolerance`). The semantics:

| Entity | Meaning of tolerance `t` |
|---|---|
| **Vertex** | A **sphere** of radius `t` around the stored point. Every curve and surface incident on the vertex must pass within it. |
| **Edge** | A **pipe** (tube) of radius `t` around the stored 3D curve. Every pcurve of the edge, evaluated on its surface, must lie within it — and so must the adjacent faces' surfaces. |
| **Face** | A **thickened surface**, half-width `t`. |

So a "solid" in OCCT is not a closed 2-manifold in the exact sense. It is a collection of
geometry that is *within its declared tolerances* of being one. The boundary is a thin shell
of finite thickness, and the model is only meaningful at scales larger than that thickness.

## The nesting invariant

```
tol(vertex) ≥ tol(edge) ≥ tol(face)     for incident entities
```

Tolerances grow **upward** toward lower dimension. A vertex where three sloppy edges meet must
have a sphere large enough to contain all three curve endpoints.

`BRepCheck_Analyzer` verifies this; `BRepLib::UpdateTolerances` restores it (and is one of the
few operations that can legitimately *reduce* a tolerance, by recomputing bottom-up).

## `SameParameter` — the invariant that makes algorithms possible

An edge carries a 3D curve `C(t)` and, per adjacent face, a pcurve `Cuv(t)`. The edge is
**`SameParameter`** if

```
dist( C(t), S(Cuv(t)) ) ≤ tol(edge)      for all t in the edge's range
```

using the **same** `t` on both sides.

Why this matters so much: it means the 3D parameter is directly usable as the 2D parameter.
An algorithm walking an edge can evaluate the 3D point and the UV point at the same `t`
without any inversion. Essentially every OCCT algorithm assumes it.

Restoring it (`BRepLib::SameParameter`, `Approx_SameParameter`, `ShapeFix_Edge::FixSameParameter`)
has two possible outcomes:

1. **Reapproximate the pcurve** so it matches at the current tolerance. Preferred; costs
   accuracy in the pcurve's own representation.
2. **Increase the edge tolerance** to cover the discrepancy. Cheap; **degrades the model**.

`SameRange` is the weaker companion: all representations agree on `[first, last]`.

## Tolerance inflation and why models degrade

Every operation that cannot represent its result exactly must either reapproximate or widen a
tolerance. In practice:

- A boolean's section edge gets the tolerance of the *approximation error* of the intersection
  curve against both surfaces (`IntTools_Curve` carries exactly these two numbers).
- Sewing sets a merged edge's tolerance to cover both original edges' positions.
- Healing widens tolerances wherever it cannot reapproximate.
- Offsetting by the "simple" method absorbs *all* the gaps into tolerances by design.

Because tolerances only ever grow, a model degrades monotonically under a chain of
operations. The observable symptom is that the fifth boolean on a part fails when the first
four succeeded.

Countermeasures, in order of preference:

1. Keep analytic geometry analytic (the `IntAna` fast path produces exact results with no
   inflation). This is why `ShapeAnalysis_CanonicalRecognition` and `ShapeCustom_Surface`
   matter.
2. Reapproximate rather than widen (`BRepLib::SameParameter` without `forced`).
3. Clamp: **always set `ShapeFix_*::SetMaxTolerance`**.
4. Recompute from parametric history rather than operating on the degraded B-Rep.

## The two-space problem

A tolerance in 3D is a distance. A tolerance in parameter space is dimensionless. They convert
through the **parametric resolution** `T ≈ |dP/dt|`:

```
parametric_tol = 3d_tol / T
```

`Adaptor3d_Curve::Resolution(R3d)` and `Geom_Curve::Resolution` implement this per type
(a circle of radius `r` returns `R3d/r`; a line returns `R3d`).

`Precision::Parametric(P, T)` is the general form. `Precision::PConfusion()` with no argument
returns `1e-9`, which silently assumes `T ≈ 100` — a convenience, not a correct answer.

**Passing a 3D tolerance where a parametric one is expected (or vice versa) is the single most
common tolerance bug in OCCT code.** The symptom is either an algorithm that never converges
(tolerance far too tight) or one that merges distinct features (far too loose).

## The default constants and their rationale

| Constant | Value | Rationale |
|---|---|---|
| `Confusion` | `1e-7` | Two points are the same. In millimetres this is 0.1 nm — below any manufacturing scale, but comfortably above `double` noise for coordinates of order 10³. |
| `Angular` | `1e-12` | Directions. Dimensionless, so it can be much tighter. |
| `Intersection` | `1e-9` | Tighter than Confusion, so intersection output sits comfortably inside the tolerance its consumers use. |
| `Approximation` | `1e-6` | Looser than Confusion, because demanding 1e-7 from a fitter explodes the pole count for no modelling benefit. |
| `Computational` | `DBL_EPSILON` | Machine epsilon. **Not a geometric tolerance** — for divide-by-zero guards only. |

Note that these are tuned for **millimetre-scale mechanical CAD**. OCCT coordinates are
dimensionless; if your unit is the kilometre, `Confusion()` is 0.1 mm and everything below
that merges. If your unit is the micron, `Confusion()` is far below `double` precision at
coordinates of order 10⁶ and comparisons become noise. **Model in millimetres.**

## Fuzzy value — tolerance as an operation parameter

`BOPAlgo_Options::SetFuzzyValue(f)` adds `f` to every tolerance during a boolean, without
modifying the shapes. This is the right way to say "treat these imported faces as coincident
even though they are 10 µm apart" — better than editing tolerances, because it is scoped to
the one operation and leaves the model unchanged.

## What a different design would look like

Worth stating for contrast: a kernel with **exact arithmetic** (rational coordinates, exact
predicates) has no tolerance model but cannot represent the intersection of two general
NURBS surfaces at all, so it either restricts the geometry or falls back to approximation
anyway. A kernel with **one global tolerance** must recompute all geometry to that accuracy
whenever it changes, which makes import of foreign data a full re-approximation.

OCCT's per-entity model is the pragmatic middle: it can *represent* anything, at the cost of
never being able to guarantee anything globally, and of accumulating error over a session.
