# Starting Points and Marching — `IntStart`, `IntWalk`, `IntImp`

The numerical core. Three small packages, almost entirely `.gxx` generics, that implement
"find somewhere on the intersection, then follow it".

---

## `IntStart` — finding somewhere to start

Two files, both `.gxx`, and between them they solve the whole starting-point problem:

### `IntStart_SearchOnBoundaries.gxx`

Walk each **boundary arc** of the domain (supplied by the `TopolTool` as
`Adaptor2d_Curve2d`s) and find where it crosses the other surface. Along an arc this is a
1D root-find of `f(S(arc(t))) = 0` — solved with `math_FunctionRoots` / `math_BissecNewton`
via `IntPatch_ArcFunction`.

Each crossing is a point where an intersection line **enters or leaves** the domain, so it
is both a starting point and a terminator, and it carries an `IntSurf_Transition`.

Handles: the arc lying entirely on the other surface (tangential), crossings exactly at
arc vertices, and multiple crossings per arc.

### `IntStart_SearchInside.gxx`

Boundary scanning cannot find a **closed intersection loop** that never touches a boundary —
think of a small cylinder poking part-way into a large planar face, or two spheres
intersecting in a circle strictly inside both patches.

So: sample the parametric domain on a grid, evaluate the implicit function at each sample,
find local minima of `|f|`, and refine those to points on the intersection
(`IntSurf_InteriorPoint`). Each becomes the seed of a closed loop.

**The grid density is the robustness limit.** A loop smaller than the sample spacing is
invisible. This is a fundamental, not incidental, limitation of the approach — every kernel
that marches has some version of it.

`IntStart_SITopolTool` is the template topological tool used for the classification during
the search.

---

## `IntImp` — the implicit function machinery

Generic (`.gxx`) function classes that state the equations being solved:

| File | Equation |
|---|---|
| `IntImp_ZerImpFunc.gxx` | `f(S(u,v)) = 0` — parametric surface against an implicit one. 1 equation, 2 unknowns. |
| `IntImp_ZerParFunc.gxx` | `S₁(u₁,v₁) − S₂(u₂,v₂) = 0` — 3 equations, 4 unknowns. |
| `IntImp_ZerCSParFunc.gxx` | curve ∩ parametric surface: `C(t) − S(u,v) = 0`, 3 equations, 3 unknowns. |
| `IntImp_Int2S.gxx` | The **solver** wrapping `ZerParFunc` — takes a step and converges to a point on the intersection. |
| `IntImp_IntCS.gxx` | Solver for the curve/surface case. |
| `IntImp_ComputeTangence` | Detects and characterises tangential contact (singular Jacobian). |

### `IntImp_ConstIsoparametric` — the key trick

```cpp
enum IntImp_ConstIsoparametric {
  IntImp_UIsoparametricOnCaro1,
  IntImp_VIsoparametricOnCaro1,
  IntImp_UIsoparametricOnCaro2,
  IntImp_VIsoparametricOnCaro2
};
```

The parametric–parametric system is **underdetermined**: 3 equations, 4 unknowns. To get a
square system you add one constraint — and the constraint OCCT adds is
*"hold one of the four parameters fixed"*.

So a marching step is: pick which parameter to freeze, set it to
`current + step`, and solve the resulting **3×3 Newton system** for the other three.

Which one to freeze is re-chosen at every step, based on which parameter is changing fastest
(equivalently, which choice gives the best-conditioned Jacobian). If the intersection curve
happens to run along an iso-line of surface 1, freezing `u₁` gives a singular system —
so you freeze something else.

This "fix the fastest-varying coordinate" idea is the standard remedy for the classic
marching failure mode and is worth remembering; it recurs in `BRepBlend` (fillet marching)
and in `Contap`.

---

## `IntWalk` — the marchers

### `IntWalk_PWalking` — parametric ∩ parametric

```cpp
IntWalk_PWalking aPW(theCaro1, theCaro2, theTolTangency,
                     theTolU1, theTolV1, theTolU2, theTolV2,
                     theFleche,      // max deflection between consecutive points
                     thePas);        // initial step, fraction of the domain
aPW.Perform(theStartingParams);
// or Perform(params, u1min, v1min, u2min, v2min, u1max, ...) to bound the walk
const IntSurf_LineOn2S& aLine = aPW.Line();
```

The loop, from `IntWalk_PWalking.cxx`:

1. From the current point, take a step of the current size along the estimated tangent
   (the tangent of the intersection curve is `n₁ × n₂`, the cross product of the two surface
   normals — that is the geometric fact the whole method rests on).
2. Choose the constant isoparametric (`IntImp_ConstIsoparametric`).
3. Newton-solve the 3×3 system for the new point.
4. **Check the deflection** — how far the chord from the previous point deviates from the
   curve — and adjust the step.
5. Detect termination: left the domain, returned to the start (closed line), hit a tangency,
   or failed.

Step control is reported by `IntWalk_StatusDeflection`, whose (partly French) enumerators
are a good summary of what can go wrong:

| Status | Meaning |
|---|---|
| `IntWalk_OK` | step accepted |
| `IntWalk_PasTropGrand` | "step too big" — deflection exceeded; halve and retry |
| `IntWalk_StepTooSmall` | step underflowed; give up on this direction |
| `IntWalk_PointConfondu` | "coincident point" — the new point equals the previous one; no progress |
| `IntWalk_ArretSurPoint` | "stop at point" — terminate here (boundary or tangency) |
| `IntWalk_ArretSurPointPrecedent` | terminate at the *previous* point (the new one is bad) |

The tuning parameters `theFleche` (deflection, from French *flèche* = sagitta) and `thePas`
(step, French *pas*) are the accuracy/speed dial for every free-form boolean in OCCT.

### `IntWalk_IWalking.gxx` — implicit ∩ parametric

Same idea, one dimension lower: the solution lives in a single `(u,v)` domain, so the system
is 1 equation in 2 unknowns with one frozen — a 1×1 Newton per step. Marches from
`IntSurf_PathPoint`s, produces `IntWalk_TheIWLine`-style polylines.

Additional job: because several lines can pass through one starting point (a self-crossing
of the intersection, at a singular point of the implicit function), `IWalking` tracks
multiplicities and marches each branch.

### `IntWalk_TheInt2S`, `IntWalk_TheFunctionOfTheInt2S`

The concrete instantiations of `IntImp_Int2S`/`IntImp_ZerParFunc` used by `PWalking`.

---

## What determines quality

For a free-form boolean, the accuracy and robustness of the result is set almost entirely by
this layer, through four numbers:

| Parameter | Effect |
|---|---|
| `TolTangency` | When is the Jacobian "singular enough" to declare tangency and stop? Too small ⇒ the walker thrashes near tangential contact; too large ⇒ real intersections are truncated. |
| `Fleche` (deflection) | Polyline fidelity. Directly sets how many points the subsequent approximation has to fit. |
| `Pas` (step) | Initial step as a fraction of the domain. Adaptive afterwards. |
| `TolU/TolV` per surface | Parametric confusion — when are two parameter values "the same point"? Must come from `Adaptor::Resolution`, not be guessed. |

And by one structural choice: the **starting-point sampling density**, which decides whether
small features are seen at all.
