# Intersection — the Theory

Why surface intersection is the hardest primitive in a geometry kernel, and what the
structural choices in `04-intersection/` are responding to.

## The three cases, by algebraic type

Write a surface either **implicitly** as `f(x,y,z) = 0` or **parametrically** as `S(u,v)`.
Elementary quadrics have both forms; NURBS have only the parametric one (their implicit form
exists in principle but has astronomical degree).

| Pair | System | Unknowns | Equations | Solution set |
|---|---|---|---|---|
| implicit ∩ implicit | `f₁ = 0`, `f₂ = 0` | 3 (x,y,z) | 2 | a curve in ℝ³ |
| implicit ∩ parametric | `f(S(u,v)) = 0` | 2 (u,v) | 1 | a curve in the `(u,v)` domain |
| parametric ∩ parametric | `S₁(u₁,v₁) − S₂(u₂,v₂) = 0` | 4 | 3 | a curve in ℝ⁴ |

**In every case the system is underdetermined by exactly one.** That is not an accident: the
intersection of two surfaces in 3-space is generically 1-dimensional. It is also the reason
every general intersection algorithm is a *marching* algorithm — you add one constraint
(fix a coordinate, or step along the tangent) to get a square system, solve it, and repeat.

## Why quadric ∩ quadric is special

Two quadrics intersect in a **degree-4 space curve** in general. Sometimes it factors:

| Pair | Result |
|---|---|
| plane ∩ plane | line |
| plane ∩ quadric | a conic (circle, ellipse, parabola, hyperbola) |
| coaxial cylinders/cones/spheres | circles |
| parallel cylinders | lines |
| general cylinder ∩ cylinder (skew axes) | irreducible quartic — **no closed form** |

`IntAna_QuadQuadGeo` enumerates the cases with a closed form and returns
`IntAna_NoGeometricSolution` for the rest. The payoff of getting this right is large: an
exact `Geom_Ellipse` edge instead of a 200-pole approximated B-spline, with **zero tolerance
inflation** (see `12-theory/02`). Almost all prismatic mechanical CAD lands in this path,
which is why OCCT's booleans behave far better on machined parts than on free-form ones.

## Marching: the standard method and its parameters

```
1. find a starting point on the intersection
2. estimate the tangent direction
3. step along it
4. project back onto the intersection (Newton)
5. check the step size against a deflection criterion; adjust
6. repeat until you leave the domain or return to the start
```

The **tangent** is the geometric fact everything rests on: at a transversal intersection,

```
T = n̂₁ × n̂₂
```

the cross product of the two surface normals. Where the surfaces are tangent, `n̂₁ ∥ n̂₂` and
`T = 0` — the method has no direction to go. That single degeneracy is the source of most
intersection failures in every kernel.

### Adding the missing constraint

For the parametric–parametric case (4 unknowns, 3 equations) OCCT's answer is
`IntImp_ConstIsoparametric`: **freeze one of the four parameters** and solve the resulting
3×3 system. Which one to freeze is re-chosen at every step — pick the parameter that is
changing fastest, equivalently the choice that keeps the Jacobian best conditioned.

The alternative used by other kernels is to add the constraint "the step is orthogonal to the
tangent", giving a 4×4 system. Both work; OCCT's has the advantage that the frozen coordinate
gives a natural, monotone marching parameter.

### The step-control loop

Deflection (how far the chord from the previous point deviates from the true curve) drives
step adaptation. `IntWalk_StatusDeflection` names the outcomes: step too large, step
underflowed, no progress, stop here, stop at the previous point.

Too coarse a step ⇒ the polyline misrepresents the curve and the subsequent approximation is
wrong. Too fine ⇒ tens of thousands of points, and the approximation produces a
high-pole-count curve that poisons every later operation. **This is a quality trade-off, not
just a speed one.**

## Starting points: the fundamental incompleteness

Marching needs a seed. Two sources:

1. **Boundary crossings.** Walk each surface's boundary arcs and find where they cross the
   other surface. This is a 1D root-find, and it is complete *for intersection branches that
   touch a boundary*.
2. **Interior points.** A **closed intersection loop** entirely inside both domains touches no
   boundary. It can only be found by *sampling*: evaluate on a grid and look for sign changes
   or minima.

> **A loop smaller than the sampling grid is invisible, and no amount of numerical care
> recovers it.**

This is a real, unavoidable incompleteness of the marching approach, shared by every kernel
that uses it. Increasing the sampling density reduces the probability but never eliminates it.
It is why a small boss just barely intersecting a large face is a classic boolean failure, and
why `IntPolyh` (discrete intersection of triangulations, which *cannot* miss an intersection
larger than a triangle) exists as a starting-point provider.

## The hard cases, ranked

### 1. Tangential contact

`n̂₁ ∥ n̂₂` along the intersection. The Jacobian is singular; Newton does not converge; the
tangent direction is undefined. Worse, the solution set may be **2-dimensional** (the surfaces
coincide over a patch), so there is no curve to march at all.

Detection is by monitoring the Jacobian's condition number against `TolTangency`, which is a
threshold with no correct value: too tight and the algorithm thrashes near tangency, too loose
and genuine intersections are truncated.

The `MathSys_Newton2D` policy — "ill-conditioned ⇒ SVD, singular ⇒ gradient descent" — is a
direct response to this.

### 2. Near-tangential (grazing)

Worse than exact tangency in practice, because nothing triggers the degenerate path. The
intersection curve is long, the surfaces nearly parallel along it, the step control degenerates
and the walker either crawls or jumps to a different branch.

### 3. Singular points of the parametrisation

Cone apex, sphere pole, degenerate B-spline rows: `Su × Sv = 0`, so the surface normal is
undefined by the ordinary formula (`CSLib::Normal` handles the limit). Marching must not step
onto them; walking lines are split there (`IntPatch_WLineTool`).

### 4. Branch points and self-intersections of the intersection curve

The intersection of two surfaces can cross itself. At the crossing, several branches pass
through one point, and the marcher must decide which to follow. `IntWalk_IWalking` tracks
multiplicities for this; `IntPatch_Point::SetMultiple` records it.

### 5. Coincident surfaces

The solution set is 2-dimensional. Screened for before marching; if missed, the walker
produces garbage.

## From polyline to geometry

The marched result is a polyline of `IntSurf_PntOn2S` — each point carrying `(P, u₁,v₁,
u₂,v₂)`. Producing usable geometry requires fitting **three** curves (the 3D curve and two
pcurves) **with a shared parametrisation**, because otherwise the resulting edge fails
`SameParameter` and its tolerance must be inflated to compensate.

That requirement is what the MultiLine machinery in `AppParCurves`/`AppDef` exists for, and
why `IntSurf_PntOn2S` stores all three parametrisations rather than just the point. It is a
good example of a data-structure decision made to enable a downstream algorithm.

Knot placement for the fit is curvature-driven (`ApproxInt_KnotTools`): uniform knots waste
poles on straight stretches and under-resolve sharp turns.

## Why intersection quality determines everything downstream

An intersection edge is the input to:

- the boolean's face splitting,
- any subsequent boolean on the result,
- filleting along that edge,
- meshing of the adjacent faces.

An edge that is *accurate but has 800 poles* is as much a failure as an inaccurate one: it
makes the next operation slow and the one after that fail. So the intersection stack is
optimising three things at once — accuracy, pole count, and the `SameParameter` property —
and the analytic fast path wins on all three simultaneously. That is why so much of the
architecture is organised around detecting when it applies.
