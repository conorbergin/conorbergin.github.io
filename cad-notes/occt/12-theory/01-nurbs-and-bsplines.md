# NURBS and B-splines, as OCCT Represents Them

The mathematics behind `BSplCLib`/`BSplSLib`/`PLib` and `Geom_BSplineCurve/Surface`, stated
so the code is readable. Nothing here is OCCT-specific except the storage conventions, which
are.

## B-spline basis functions

Given a non-decreasing **knot sequence** `t₀ ≤ t₁ ≤ … ≤ tₘ` and a degree `p`, the basis
functions are defined by the Cox–de Boor recursion:

```
N_{i,0}(t) = 1 if t_i ≤ t < t_{i+1}, else 0

N_{i,p}(t) =  (t - t_i)/(t_{i+p} - t_i)      · N_{i,p-1}(t)
            + (t_{i+p+1} - t)/(t_{i+p+1} - t_{i+1}) · N_{i+1,p-1}(t)
```

Properties that everything else depends on:

- **Local support.** `N_{i,p}` is nonzero only on `[t_i, t_{i+p+1})`. Therefore at any
  parameter, at most `p+1` basis functions are nonzero — evaluation is `O(p)`, not `O(n)`,
  and moving one pole changes only a bounded stretch of the curve.
- **Partition of unity.** `Σ N_{i,p}(t) = 1`, so the curve is an affine combination of its
  poles and is therefore affinely invariant.
- **Non-negativity** ⇒ the curve lies in the convex hull of its local poles.

The curve is

```
C(t) = Σ_i  N_{i,p}(t) · P_i
```

with `n+1` poles and `m+1 = n+p+2` knots.

## Rational: NURBS

```
C(t) = ( Σ w_i N_{i,p}(t) P_i ) / ( Σ w_i N_{i,p}(t) )
```

**The implementation trick OCCT uses everywhere:** lift to homogeneous coordinates. Treat the
rational 3D curve as a *non-rational 4D* curve with poles `(wᵢxᵢ, wᵢyᵢ, wᵢzᵢ, wᵢ)`, run every
algorithm (evaluation, knot insertion, degree elevation, splitting) in 4D, and divide through
at the end. This is exactly why `BSplCLib`'s core routines take `double*` + `Dimension` and
why the rational entry points are thin wrappers — see `01-foundation/07`.

Derivatives of a rational curve are *not* the projection of the 4D derivatives; the quotient
rule introduces extra terms, which is `PLib::RationalDerivative`'s job.

## Knot storage: OCCT's convention

**Most literature and most file formats use the flat knot sequence.** OCCT stores
**distinct knots + multiplicities.**

```
flat:        [0, 0, 0, 0,  1,  2,  3, 3, 3, 3]      (degree 3)
OCCT:        Knots = [0, 1, 2, 3]   Mults = [4, 1, 1, 4]
```

Conversions: `BSplCLib::KnotSequence()`, `BSplCLib::Knots()`, with the length helpers
`KnotSequenceLength()` / `KnotsLength()`. Getting this wrong on import/export is the classic
NURBS interop bug.

Pole count, non-periodic: `nbPoles = Σ mults − degree − 1`.

**Clamped** (the usual case) means the first and last knots have multiplicity `degree + 1`,
which forces the curve to interpolate its first and last poles.

## Multiplicity and continuity

At an interior knot of multiplicity `k`, the curve is `C^{p−k}`. So:

| `k` | Continuity at that knot |
|---|---|
| 1 | `C^{p−1}` — the maximum |
| `p−1` | `C¹` |
| `p` | `C⁰` — a corner is possible |
| `p+1` | the curve is split |

`Geom_BSplineCurve::Continuity()` reports the minimum over interior knots.
`GeomAbs_Shape` (`C0/G1/C1/G2/C2/C3/CN`) is the vocabulary.

**`C` versus `G`:** `C¹` means the parametric derivative is continuous; `G¹` means only the
*direction* is. A curve can be `G¹` but not `C¹` if the speed jumps at the joint. Geometric
continuity is what matters for appearance and for most modelling operations; parametric
continuity is what matters for the numerics. OCCT tracks both.

## Periodic curves

A periodic B-spline wraps: the last `p` poles are the first `p` poles again, conceptually.
OCCT stores it with a periodic flag rather than duplicated poles, and `SetNotPeriodic()`
converts by *unwrapping* — which **changes the pole count**. Any cached index is invalid
afterwards.

`BSplCLib::Unperiodize` / `PrepareUnperiodize` are the array-level operations. Many algorithms
silently require non-periodic input and call this first.

## The core algorithms

### de Boor evaluation

To evaluate at `t` in span `[t_j, t_{j+1})`:

1. gather the `p+1` poles `P_{j−p} … P_j`;
2. repeat `p` times, each time replacing consecutive pairs by an affine combination with a
   coefficient derived from the local knots;
3. the single remaining point is `C(t)`.

`BSplCLib::Eval`. The full triangle of intermediates is `BSplCLib::BoorScheme` — needed for
splitting, not just evaluation.

### Knot insertion (Boehm)

Insert a knot value; the curve is unchanged but has one more pole. Each affected pole is
replaced by an affine combination of itself and its predecessor. Repeatedly inserting the same
value raises its multiplicity, and inserting to multiplicity `p` gives you the point on the
curve *as a pole* — which is how **exact splitting** works (`BSplCLib::Trimming`).

`BSplCLib::InsertKnot(s)`, with the two-phase `PrepareInsertKnots` first to size the output.

### Knot removal

The inverse, and **it is not always possible** — removing a knot changes the curve unless the
poles happen to be consistent. `BSplCLib::AntiBoorScheme` runs de Boor backwards and reports
whether the result is within tolerance; `RemoveKnot` returns `false` if not. This is the basis
of curve simplification.

### Degree elevation

Raise `p` while keeping the curve identical. Pole count grows by (number of spans).
`BSplCLib::IncreaseDegree`.

### Blossoming

The theoretical device that unifies all of the above: every polynomial of degree `p` has a
unique symmetric multi-affine "blossom" `b(u₁,…,u_p)` with `b(t,…,t) = C(t)`, and the poles
are `P_i = b(t_{i+1}, …, t_{i+p})`. Knot insertion, evaluation and degree elevation all become
statements about evaluating the blossom at different argument tuples. OCCT's headers cite
Böhm's and Goldman's blossoming papers for exactly this reason.

## Surfaces: tensor product

```
S(u,v) = Σ_i Σ_j  N_{i,p}(u) · M_{j,q}(v) · P_{ij}
```

with independent degrees, knot vectors, multiplicities and periodicity in each direction.
Poles form a 2D array; OCCT uses **rows = U, columns = V** (`NCollection_Array2`).

Everything reduces to the curve case by applying the curve algorithm along one direction with
the other direction's coordinates carried as extra dimensions — which is literally how
`BSplSLib` is implemented.

**Consequence worth internalising:** a tensor-product surface's knot lines run all the way
across. You cannot refine a single region; refining anywhere adds a full row or column of
poles. This is why trimmed NURBS (rather than hierarchical or T-splines) forces the "trim,
don't subdivide" style of B-Rep modelling, and why intersection curves are stored as trimming
boundaries rather than being built into the surfaces.

## Exact representation of conics

A circle, ellipse, hyperbola or parabola is *exactly* a rational Bezier/B-spline. A circle
needs weights `≠ 1` and at minimum 7 poles with degree 2 (three arcs), or fewer with higher
degree. `Convert_CircleToBSplineCurve` and friends do this, and
`Convert_ParameterisationType` chooses among the standard parametrisations
(`TgtThetaOver2`, `QuasiAngular`, `RationalC1`, `Polynomial`), which trade pole count against
how uniformly the parameter advances along the arc.

**A helix, a spiral and a general offset are *not* exactly representable.** That is why
`TKHelix` exists and why `Geom_OffsetCurve`/`OffsetSurface` are evaluator classes rather than
converted B-splines.

## Degree limits

`BSplCLib::MaxDegree() == 25`, checked at runtime. In practice, degrees above 7 or 9 are
numerically unpleasant and most approximation code defaults to a maximum of 8–14.
