# `ElCLib` / `ElSLib` — Analytic Evaluation

`src/FoundationClasses/TKMath/{ElCLib,ElSLib}/`

Two static-only classes that give `gp` shapes a parametrisation. They are small but they fix
the **canonical parametrisation conventions** that the entire kernel then depends on, so it is
worth knowing them exactly.

## Why they exist separately from `gp`

`gp_Circ` stores a radius and a `gp_Ax2`. It deliberately has no `Value(u)` method, so that
`gp` stays a pure data layer with no dependencies. `ElCLib::CircleValue(u, pos, radius)`
supplies the parametrisation. `Geom_Circle::EvalD0` just forwards here.

## `ElCLib` — curve parametrisations

For each of line, circle, ellipse, hyperbola, parabola (2D and 3D):

- `XxxValue(U, ...)`, `XxxD1`, `XxxD2`, `XxxD3`, `XxxDN` — evaluation.
- `XxxParameter(pos, P)` — the **inverse**: parameter of a point assumed to be on the curve.
  This is exact, not iterative — the whole point of analytic geometry.
- Generic dispatchers `Value/D1/D2/D3/DN(U, gp_Lin|gp_Circ|…)`.

The parametrisations:

| Curve | `P(u)` | Domain |
|---|---|---|
| Line | `Loc + u · Dir` | ℝ, arc-length |
| Circle | `Loc + R·(cos u · XDir + sin u · YDir)` | `[0, 2π)`, periodic |
| Ellipse | `Loc + a·cos u · XDir + b·sin u · YDir` | `[0, 2π)`, periodic. **Not arc-length**, and `u` is the *eccentric* angle, not the polar angle. |
| Hyperbola | `Loc + a·cosh u · XDir + b·sinh u · YDir` | ℝ, one branch only |
| Parabola | `Loc + (u²/(4f))·XDir + u·YDir` | ℝ, `f` = focal length |

Utilities that matter more than they look:

- `InPeriod(U, UFirst, ULast)` — bring a parameter into a period. Used *everywhere* around
  periodic curves.
- `AdjustPeriodic(UFirst, ULast, Precision, U1, U2)` — normalise a *pair* of parameters onto a
  period so that `U1 < U2`, handling the seam. The number of intersection/trimming bugs this
  function exists to prevent is large.
- `To3d` / `To2d` — lift a 2D point/curve into a plane's 3D space and back. This is the
  bridge used by everything that reduces a 3D problem on a plane to a 2D problem.

## `ElSLib` — surface parametrisations

For plane, cylinder, cone, sphere, torus:

- `XxxValue(U, V, pos, …)`, `XxxD1`, `D2`, `D3`, `DN`.
- `XxxParameters(pos, …, P, U, V)` — exact inverse projection (point → (u,v)).
- `XxxUIso` / `XxxVIso` — return the isoparametric curve as a **`gp_` analytic curve**
  (a cylinder's V-iso is a `gp_Lin`, its U-iso a `gp_Circ`). This is what makes iso-curve
  extraction on analytic surfaces exact and cheap.

The parametrisations (`pos` is a `gp_Ax3`; X/Y/Z are its directions):

| Surface | `S(u,v)` | Notes |
|---|---|---|
| Plane | `Loc + u·X + v·Y` | Both directions arc-length. |
| Cylinder | `Loc + R·(cos u·X + sin u·Y) + v·Z` | `u` periodic `[0,2π)`, `v ∈ ℝ`. |
| Cone | `Loc + (R + v·sin α)·(cos u·X + sin u·Y) + v·cos α·Z` | `α` = half-angle. **`v` is measured along the axis direction, and the apex is at `v = -R/sin α`** — a real singularity in the parametrisation. |
| Sphere | `Loc + R·cos v·(cos u·X + sin u·Y) + R·sin v·Z` | `u ∈ [0,2π)` periodic, `v ∈ [-π/2, π/2]`. **Poles at `v = ±π/2` are singular** (`Su = 0`). |
| Torus | `Loc + (R + r·cos v)·(cos u·X + sin u·Y) + r·sin v·Z` | Both periodic. Degenerate when `r > R` (self-intersecting "apple/lemon" torus) — OCCT tolerates it but many algorithms misbehave. |

## The singularities are the point

The three degeneracies above — cone apex, sphere poles, `r ≥ R` torus — are the source of a
large fraction of OCCT's difficult cases:

- `Su × Sv = 0` there, so the normal is undefined by the ordinary formula. `CSLib::Normal()`
  handles it by looking at higher derivatives and reports a `CSLib_NormalStatus`.
- Meshing must not place nodes exactly there.
- Intersection walkers must not step onto them.
- In B-Rep terms, they are represented by **degenerated edges** — an edge whose 3D curve is a
  single point but which has a real, non-degenerate pcurve on the surface. `BRep_Tool::Degenerated`.

`ElSLib` is also the fast path for `Extrema` and `BRepClass3d` classification: projecting a
point onto a cylinder is a closed form here, not a Newton iteration.
