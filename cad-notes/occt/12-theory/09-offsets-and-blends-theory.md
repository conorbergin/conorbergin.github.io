# Offsets and Blends — the Theory

The two hardest routine operations, and the reasons they are hard are closely related: both
construct a surface defined by a *distance condition* rather than by a parametrisation, and
both degenerate when the distance exceeds a local radius of curvature.

## Offsetting a surface

```
S_d(u,v) = S(u,v) + d · n̂(u,v)
```

### Why the result is not a nice surface

- The offset of a plane is a plane; of a sphere, a sphere; of a cylinder, a cylinder; of a
  cone, a cone; of a torus, a torus. **Everything else is a new kind of object.** OCCT
  represents it as `Geom_OffsetSurface`, an evaluator, not converted geometry.
- Evaluating it requires differentiating the **normal field**: `∂S_d/∂u = Su + d·∂n̂/∂u`, and
  `∂n̂/∂u` needs the *second* derivatives of `S`. So the offset of a C¹ surface is only C⁰,
  and the offset of a C² B-spline is C¹ at best. `CSLib::DNNormal` does the work.
- Where the basis surface is **singular**, `n̂` is undefined, so the offset is too.
  `Geom_OffsetSurface` keeps a `Geom_OsculatingSurface` to substitute locally.

### Self-intersection: the fundamental obstruction

Let `κ₁, κ₂` be the principal curvatures. The offset is **degenerate** where
`1 + d·κᵢ = 0`, i.e. where the offset distance equals a principal radius of curvature.
Beyond that, the offset surface **folds through itself**.

Geometrically: offsetting a concave region inward eventually collapses it. In 2D, the locus
where this happens is exactly the **medial axis**, which is why `MAT`/`MAT2d`/`Bisector`
exist in OCCT and are used by the 2D offset (`BRepFill_OffsetWire`). The 2D case is thus
*solvable*: compute the medial axis, know exactly where the offset degenerates, trim there.

**In 3D OCCT does not compute a medial surface**, so the 3D offset detects and removes loops
after the fact (`BRepOffset_MakeLoops` → `BRepAlgo_Loop`) rather than predicting them. This is
the single biggest reason 3D offsetting is less reliable than 2D offsetting in OCCT.

## Offsetting a solid: the topological problem

Offsetting each face independently leaves the faces disconnected:

- at a **convex** edge, the offset faces separate, leaving a wedge-shaped gap;
- at a **concave** edge, they overlap.

Three ways to close the gap, exposed as `GeomAbs_JoinType`:

| Join | Construction | Trade-off |
|---|---|---|
| **`Arc`** | Insert a cylindrical patch along each convex edge and a spherical patch at each convex vertex — the surface swept by a ball of radius `d`. | Always geometrically valid; **adds faces**, changing topology. |
| **`Intersection`** | Extend both offset faces and intersect them; trim to the intersection curve. | Preserves face count, sharp corners. **Fails** when the extensions do not intersect, or intersect in the wrong branch. |
| **`Tangent`** | Tangent extension. | Intermediate. |

`Arc` is the default and the robust choice. Note that the arc construction is *literally* a
rolling ball — the same object as a fillet — which is why `TKOffset` depends on `TKFillet`.

Additionally, offsetting inward by more than a feature's half-width **removes the feature**,
changing topology in a way no local construction can anticipate. This is why inward offsets
(shelling) fail far more often than outward ones.

## The honest alternative

`BRepOffset_SimpleOffset` does not intersect anything. It moves each face and **absorbs the
resulting gaps into the edge tolerances**. Topology is preserved exactly; the operation cannot
fail combinatorially; the price is a shape with inflated tolerances.

This is a clean statement of the central trade-off in the whole area:

> **preserve topology and pay in tolerance** *versus* **recompute topology and risk failure**

OCCT is unusual in exposing both explicitly. For a smooth shell and a modest offset, the
simple method is often the better engineering choice.

## Blending: the rolling ball

A constant-radius fillet between two surfaces is the envelope of a ball of radius `r` rolling
in contact with both.

### The equations

At each position, the configuration is: a centre `C`, contact points `P₁ = S₁(u₁,v₁)` and
`P₂ = S₂(u₂,v₂)`, with

```
|C − P₁| = r,   C − P₁ ∥ n̂₁      (contact is along the normal)
|C − P₂| = r,   C − P₂ ∥ n̂₂
```

plus a constraint tying the configuration to a **guide parameter** (the section lies in the
plane normal to the guide curve). Four unknowns `(u₁,v₁,u₂,v₂)`, four equations — the same
dimension as surface–surface extremum, and solved the same way.

`BlendFunc_ConstRad::Value`/`Derivatives` states this exactly; reading it is the fastest way
to see the actual equations.

### Marching and the guide

The ball's centre traces the **spine**. Marching along it re-solves the 4×4 system at each
step, with the same step control and the same failure modes as intersection marching
(`12-theory/04`). `ChFiDS_ElSpine` exists because the real guide — a chain of edges of the
solid — is only C⁰, and the marcher needs a C² curve; so a smooth approximation is used for
marching and the real chain for topology.

### Why constant-radius circular sections are exact

A circular arc is a rational Bezier exactly (`12-theory/01`). So a constant-radius fillet
surface is a **rational** surface in the section direction, and only the spine direction needs
approximating. `BlendFunc_SectionShape` (`Rational` / `QuasiAngular` / `Polynomial` / `Linear`)
selects the representation, and `ChFiKPart` supplies fully closed-form results for the easy
configurations:

| Supports | Fillet surface |
|---|---|
| plane / plane | cylinder |
| plane / cylinder | cone or torus |
| coaxial cylinders | torus |
| plane / cone | cone |

Same architecture as `IntAna` in intersection: exact where possible, marching otherwise.

### Variable radius

`ChFiDS_FilSpine::SetRadius(Law_Function)` makes `r` a function of the spine parameter
(`BlendFunc_EvolRad`). The section is still circular at each station, so the exactness is
preserved in that direction; only the radius law is approximated.

### The corner problem

Where three or more fillets meet at a vertex, the individual blend surfaces do not meet
cleanly. The corner must be filled with a patch that is tangent to all of them and to the
remaining faces — an N-sided filling problem, which is why `ChFi3d_Builder_CnCrn` sometimes
reaches for `GeomPlate`.

This is the bulk of `ChFi3d`'s code and the majority of its failures. There is no clean
general solution; every kernel has a pile of cases here.

### Why fillets fail

1. **Radius too large** — the ball does not fit, or the blend self-intersects. Same
   curvature obstruction as offsetting: the fillet degenerates where `r` exceeds a principal
   radius of curvature of either support.
2. **Corners** with incompatible radii.
3. **Missing continuity information** — `BRepLib::EncodeRegularity` not run, so the spine
   does not propagate along tangent-continuous edges.
4. **Poor support parametrisation** making the 4×4 solve ill-conditioned.
5. **Running off the end of a support face**, which switches to the surf/rst or rst/rst
   contact modes and their inverse functions — the least-exercised code paths.

## The connection between the two

Both are **distance-constrained constructions**. Both degenerate at a curvature threshold.
Both must fill or trim at topological transitions. Both reduce, in the general case, to
marching a 4-unknown Newton system. And both have an exact analytic fast path that covers most
of mechanical CAD.

An alternative formulation makes the kinship explicit: the fillet surface between two faces is
the intersection of their **offset surfaces** (offset by `r`), giving the ball-centre locus,
followed by generating the envelope. That is exactly what `BiTgte_Blend` does — and it is
therefore able to fillet between faces that do not share an edge, which `ChFi3d` cannot.
