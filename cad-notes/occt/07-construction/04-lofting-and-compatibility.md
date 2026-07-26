# Lofting, and the Curve-Compatibility Problem

`BRepOffsetAPI_ThruSections`, `BRepFill_CompatibleWires`, `GeomFill_Profiler`,
`GeomFill_NSections`, `BRepFill_NSections`, `GeomFill_Gordon`.

Lofting is "build a surface through a sequence of section curves". It looks easy and is not,
and the reason is worth a note of its own because the same problem recurs everywhere in
surface construction.

## The compatibility problem

To interpolate a surface through `n` section curves, you interpolate **pole by pole**: take
pole `i` of every section and fit a curve through them in the `v` direction. That requires
every section to have:

- the **same degree**,
- the **same knot vector**,
- the **same number of poles**,
- the **same rationality**,
- a **correspondent parametrisation** — pole `i` of section 1 must be "the same place along the
  profile" as pole `i` of section 2.

Input sections essentially never satisfy any of this.

## `GeomFill_Profiler` — geometric compatibility

Makes a group of `Geom_Curve`s compatible:

1. convert all to B-spline,
2. raise all to the maximum degree,
3. make all rational if any is,
4. **merge the knot vectors** — the union of all sections' knots, inserted into each.

Step 4 is where the cost is: the merged knot vector is the union, so lofting five sections with
20 knots each in different places gives 100 knots in every section, and the surface has
`100 × n` poles. This is the main reason lofted surfaces come out unexpectedly heavy, and the
motivation for simplifying sections *before* lofting.

## `BRepFill_CompatibleWires` — topological compatibility

The harder half, operating on **wires** rather than curves:

- give every wire the **same number of edges**, by splitting edges where necessary so the
  edge-to-edge correspondence is one-to-one;
- give every wire the **same orientation** (all clockwise or all counter-clockwise, as seen
  along the loft direction);
- choose each wire's **origin** — which vertex is "the start" — so that corresponding points
  line up.

The origin choice is the crux. Get it wrong by one edge and the loft **twists**: the surface
still passes through all the sections, but it corkscrews between them. This is the single most
common complaint about `ThruSections`, and it is a correspondence problem, not a numerical one.

The heuristics used are geometric — nearest points, angular position about the section's
centroid, and continuity of the correspondence between consecutive sections. They are good but
not infallible, particularly for sections of very different shape or when a section is
rotated relative to its neighbours.

`BRepOffsetAPI_ThruSections::CheckCompatibility(false)` disables the automatic fix — use it
when you have prepared the sections yourself with matching edge counts and origins, which is
the reliable way to get a predictable loft.

## The two modes of `ThruSections`

```cpp
BRepOffsetAPI_ThruSections aLoft(/*isSolid*/ true, /*ruled*/ false, /*pres3d*/ 1.e-6);
aLoft.AddWire(w1); aLoft.AddWire(w2); aLoft.AddVertex(vTip);
aLoft.SetSmoothing(true);           // variational smoothing
aLoft.SetParType(Approx_Centripetal);
aLoft.SetContinuity(GeomAbs_C2);
aLoft.SetMaxDegree(8);
aLoft.Build();
```

- **Ruled** (`ruled = true`) — straight ruled surfaces between consecutive sections, via
  `BRepFill_Generator`. Each pair of sections gives its own band of faces. Predictable,
  C0 between bands, never twists more than the correspondence forces.
- **Smooth** — one B-spline surface interpolating all sections in `v`. Prettier, C2 if
  requested, and much more sensitive to compatibility problems.

`AddVertex` allows a **degenerate section** — a single point — which is how a lofted tip or
apex is made. The resulting surface is singular there, with all the consequences of
`12-theory/07`.

`SetSmoothing(true)` switches from interpolation to variational approximation
(`AppDef_Variational`), trading exact section adherence for a fairer surface. Worth trying
whenever a loft has unwanted ripples.

`SetCriteriumWeight(W1, W2, W3)` exposes the three energy weights of that variational
formulation directly — **length, curvature and "jerk"** respectively, the `α`, `β`, `γ` of
`12-theory/05`. Raising `W2` gives a smoother, flatter surface; raising `W3` gives one with
gentler curvature *variation*. Only meaningful with `SetSmoothing(true)`.

## Section laws — the sweeping analogue

`GeomFill_NSections` / `BRepFill_NSections` express "the profile at parameter `v`" as an
interpolation between given sections, so a **sweep** can also vary its profile. This unifies
lofting and sweeping: `MakePipeShell` with several profiles added at different spine
parameters is a loft along a curved spine.

The compatibility requirement is identical, and `MakePipeShell` runs the same preparation.

## Gordon surfaces — the two-directional generalisation

`GeomFill_Gordon` / `GeomFill_NetworkSurface` (recent additions, `07-construction/02`).

A loft interpolates a family of curves in one direction. A **Gordon surface** interpolates a
*network* of curves in **both** directions:

```
S = L_u + L_v − T
```

where `L_u` is the loft through the u-family, `L_v` the loft through the v-family, and `T` the
tensor-product interpolant of the intersection points. Subtracting `T` removes the
double-counting.

Requirements: the network must be **compatible** — every curve of one family must intersect
every curve of the other, and the intersection points must form a proper grid. Building such a
network from arbitrary input curves is itself a hard problem, which is why `GeomFill_Gordon`
(high-level, does the network preparation) and `GeomFill_NetworkSurface` (low-level, takes an
already-compatible network) are separate classes.

This is the standard construction for hull, aerodynamic and consumer-product surfacing, and
its arrival is a genuine capability addition rather than a repackaging.

## Practical guidance

- **Prepare the sections yourself** when quality matters: same edge count, same orientation,
  matching origins, simplified geometry. Then `CheckCompatibility(false)`.
- Simplify heavy sections (`GeomConvert_ApproxCurve`) *before* lofting; the knot union
  multiplies whatever you feed in.
- Use **ruled** mode when predictability matters more than smoothness.
- A twisted loft is a correspondence bug. Look at the origins, not at the tolerances.
- `Approx_Centripetal` parametrisation usually beats chord-length for sections of varying
  size.
