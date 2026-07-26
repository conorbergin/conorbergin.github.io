# Numerical Methods in a Geometry Kernel

Which numerical problems actually arise, in what dimension, and why the choices in `math` /
`Math*` are what they are.

## The recurring problems and their dimensions

Almost every geometric query in OCCT reduces to one of these:

| Problem | Unknowns | Equations | Where |
|---|---|---|---|
| Point on curve at arc length `s` | 1 | 1 | `GCPnts_AbscissaPoint`, `CPnts_AbscissaPoint` |
| Root of `f(t)` along a curve | 1 | 1 | boundary crossings in `IntStart` |
| **Point → curve projection / extremum** | 1 | 1 | `Extrema_ExtPC` |
| **Point → surface projection** | **2** (u,v) | 2 | `Extrema_ExtPS`, `ProjLib_PrjResolve` |
| Curve ∩ curve (2D) | 2 | 2 | `Geom2dInt_GInter` |
| Curve ↔ curve extremum | 2 | 2 | `Extrema_ExtCC` |
| Implicit ∩ parametric surface step | 2 | 1 (+1 frozen) | `IntWalk_IWalking` |
| **Curve ∩ surface** | **3** (t,u,v) | 3 | `IntCurveSurface_TheExactHInter` |
| Curve ↔ surface extremum | 3 | 3 | `Extrema_ExtCS` |
| **Surface ∩ surface marching step** | **4** (u₁,v₁,u₂,v₂) | 3 (+1 frozen) | `IntWalk_PWalking` |
| Surface ↔ surface extremum | 4 | 4 | `Extrema_ExtSS` |
| **Blend (fillet) section** | **4** | 4 | `BlendFunc_ConstRad` |

So the kernel is, numerically, **a machine for solving small dense nonlinear systems of
dimension 1 to 4, many millions of times.** That single observation explains most of the
design:

- Why `MathSys_Newton2D/3D/4D` are specialised and allocation-free — a `math_Vector` heap
  allocation dominates a 2×2 solve.
- Why `math_FunctionSetWithDerivatives` is the pervasive base class: reading a subclass's
  `Value`/`Derivatives` *is* reading the geometry.
- Why the analytic fast paths (`IntAna`, `ElSLib`, `ProjLib_Cylinder`, `ChFiKPart`) matter so
  much: they replace an iteration with a formula.

## Newton and its failure modes

`J(X)·ΔX = −F(X)`, iterate. Quadratic convergence near a simple root. The failure modes, all
of which occur geometrically:

| Failure | Geometric meaning | Remedy in OCCT |
|---|---|---|
| **Singular Jacobian** | Tangential contact; the surfaces touch rather than cross. | `MathSys_Newton2D` falls back to gradient descent. `math_FunctionSetRoot` damps. |
| **Ill-conditioned Jacobian** | Near-tangential; the solution is poorly determined along one direction. | SVD solve with rank detection (`MathLin_SVD::NumericalRank`). |
| **Divergence / overshoot** | Step leaves the parameter domain. | Step limiting + box bounds (`NewtonBoundsN`), Armijo backtracking line search. |
| **Oscillation between two points** | The residual surface has a narrow valley. | Line search; bisection safeguard (`math_BissecNewton`). |
| **Converges to the wrong root** | There are several intersections/extrema and you found a different one. | Better starting points; global methods. |
| **Continuum of solutions** | Coincident geometry. Newton wanders. | Detect and handle as a *segment* result (`IntRes2d_IntersectionSegment`, `IntTools_CommonPrt`) rather than a point. |

The last one is worth dwelling on: **geometric problems routinely have non-isolated
solutions**, which most numerical libraries do not contemplate. `MathRoot_All`'s
"roots and null intervals" and `IntTools_EdgeEdge`'s interval-subdivision approach both exist
for this.

## Why interval subdivision, not Newton, in some places

`IntTools_EdgeEdge` and `IntTools_EdgeFace` deliberately use recursive **bounding-box
subdivision** of the parameter ranges rather than Newton. The reason is exactly the
non-isolated-solution case: two coincident edges have a continuum of intersections, and
subdivision naturally yields the interval where Newton yields nonsense. Since coincident
geometry is ubiquitous in assemblies, the robustness is worth the extra cost.

This is a general lesson: **use a method whose output type matches the problem's solution
structure.**

## Safeguarding: the standard combination

The pattern that appears throughout:

```
bracket the root  →  bisect to guarantee progress  →  Newton to converge fast
```

`math_BissecNewton` is exactly this and is the 1D workhorse. The guarantee is that you never
leave the bracket, so you cannot diverge; the Newton step gives quadratic convergence when it
behaves. `MathRoot_BisectionNewton` is the modern version.

For minimisation the analogue is Brent's method: golden-section (guaranteed) plus parabolic
interpolation (fast).

## Global versus local

Newton finds *a* solution near the guess. Many geometric queries want *all* solutions, or the
*global* optimum:

- **All roots in an interval**: sample, detect sign changes, refine each
  (`math_FunctionRoots`, `MathRoot_Multiple`). Incomplete if two roots fall between samples.
- **Global minimum**: `math_GlobOptMin` implements **Evtushenko's non-uniform-mesh
  algorithm** — a deterministic branch-and-bound using a Lipschitz constant estimate, so it
  can *prove* it has the global minimum on the domain. Used by `Extrema_GGenExtCC`.
  `MathOpt` adds PSO, differential evolution and multi-start as stochastic alternatives.

Sampling density is the recurring incompleteness. It is the same limitation as
starting-point search in intersection (`12-theory/04`), and it is fundamental to the approach
rather than a bug.

## Closed forms matter more than they look

Degree ≤ 4 polynomials have closed-form real roots (Cardano, Ferrari). This is not a micro-
optimisation:

- Line ∩ torus is a **quartic**. `IntAna_IntLinTorus` solves it exactly.
- Quadric ∩ quadric reduces to a quartic. `IntAna_QuadQuadGeo`.
- `math_TrigonometricFunctionRoots` solves
  `a cos²x + 2b cos x sin x + c cos x + d sin x + e = 0` in closed form — this equation falls
  out of intersecting analytic surfaces and appears all over `IntAna`.

Exact roots mean no iteration, no tolerance, no convergence failure, and — critically — no
tolerance inflation downstream. `MathPoly` is the modern home (Cardano, Ferrari, Laguerre
with deflation for higher degree).

## Quadrature

Arc length (`∫‖C'‖dt`), area, volume and moments are all integrals. Gauss–Legendre is the
default (exact for polynomials of degree `2n−1` with `n` points, so a degree-`p` B-spline
patch integrates exactly with `⌈(p+1)/2⌉` points per span — which is why `BRepGProp_Face`
reports the required order per surface type).

Where fixed-order Gauss is inadequate:

- **Adaptive** subdivision with error control (`MathInteg_Gauss::GaussAdaptive`).
- **Gauss–Kronrod**, which embeds a lower-order rule to give an error estimate for free
  (`BRepGProp_VinertGK`).
- **Double-exponential (tanh-sinh)** for integrands with **endpoint singularities** —
  exactly the case of a surface with a singular parametrisation (cone apex, sphere pole),
  where the Jacobian `‖Su × Sv‖` vanishes. `MathInteg_DoubleExp`.

## Linear algebra

Small and dense: LU with partial pivoting (`math_Gauss`, `MathLin_Gauss`), LDLᵀ for symmetric
(`Crout`), QR for least squares (`Householder`), SVD for rank-deficient and ill-conditioned
(`math_SVD`, `MathLin_SVD`), Jacobi for symmetric eigenproblems (used for OBB axes from an
inertia tensor).

The one **large** system is approximation: fitting `n` poles to `m` points. It is **banded**
because B-spline basis functions have local support, so band LU is `O(n·p²)` —
`BSplCLib::FactorBandedMatrix`. Recognising and exploiting the band structure is what makes
interpolation of 10⁵ points tractable.

## Condition-number awareness as a feature

`MathLin_SVD::ConditionNumber()` and `NumericalRank()` are new capability, not repackaging.
They let a solver *detect* a degenerate geometric configuration — tangency, coincidence,
a nearly-planar patch — and take a different branch, rather than diverging and reporting
failure. Given how many of a kernel's hard cases are degeneracies, this is the right place to
invest.
