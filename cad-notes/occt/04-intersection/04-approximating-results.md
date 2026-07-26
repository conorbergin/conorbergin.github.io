# Turning Polylines into Geometry — `ApproxInt`, `GeomInt`

A walking line is a sequence of `IntSurf_PntOn2S`. An edge needs a `Geom_Curve` and two
`Geom2d_Curve` pcurves. This layer bridges the two, and it is where the quality of a boolean's
output is finally determined.

## The requirement

Given `N` points, each carrying `(P, u₁, v₁, u₂, v₂)`, produce:

- a 3D B-spline `C(t)`,
- a 2D B-spline `Cuv₁(t)` on surface 1,
- a 2D B-spline `Cuv₂(t)` on surface 2,

**all with the same parameter `t`**, such that `C(t) ≈ S₁(Cuv₁(t)) ≈ S₂(Cuv₂(t))` within
tolerance.

If the three are fitted independently they get different parametrisations, the edge fails
`SameParameter`, and `BRepLib::SameParameter` must later inflate the edge tolerance to
compensate. That inflation is precisely what makes subsequent booleans fail. So this shared-
parametrisation fit is not a refinement — it is the mechanism that keeps a modelling session
from degrading.

## `ApproxInt`

The MultiLine machinery of `AppParCurves`/`AppDef` (see `03-geometry-base/02`) applied to
intersection lines: the 3D curve and both pcurves are the "lines" of one MultiLine, so the
least-squares fit optimises one shared parametrisation for all three.

| Class | Role |
|---|---|
| `ApproxInt_SvSurfaces` | Abstract: "given `(u₁,v₁,u₂,v₂)` near the intersection, give me the exact 3D point, the 2D points, and the **tangents**". Concrete subclasses exist per surface-type pair; `GeomInt_TheImpPrmSvSurfacesOfWLApprox` etc. are the instantiations. Tangents matter — fitting with tangent constraints halves the pole count for the same tolerance. |
| `ApproxInt_KnotTools` | **Knot placement.** Described in the header: (1) compute discrete curvature over the point set, (2) place knots according to curvature so that high-curvature regions get more; then filter and adjust for the requested continuity. |
| `ApproxInt_Approx`, `ApproxInt_PrmPrmSvSurfaces`, `ApproxInt_ImpPrmSvSurfaces` | `.gxx` generics; the drivers. |
| `ApproxInt_WLApprox` (as instantiated in `GeomInt`) | The concrete "approximate a `WLine`" entry point. |

`ApproxInt_KnotTools` is worth singling out. Uniform knots on a curvature-varying
intersection curve are wasteful where the curve is straight and inadequate where it turns
sharply. Curvature-driven placement is the difference between a 30-pole and a 300-pole
result for the same tolerance — and pole count propagates into every later operation.

## `GeomInt` — the `Geom`-level pipeline

`GeomInt_IntSS` is the façade that ties everything together for untrimmed `Geom_Surface`s:

```cpp
GeomInt_IntSS anInt(theS1, theS2, theTol, theApprox, theApproxS1, theApproxS2);
for (int i = 1; i <= anInt.NbLines(); ++i) {
  Handle(Geom_Curve)   aC3d = anInt.Line(i);
  Handle(Geom2d_Curve) aP1  = anInt.LineOnS1(i);   // if requested
  Handle(Geom2d_Curve) aP2  = anInt.LineOnS2(i);
}
```

Internally: `IntPatch_Intersection` → `GeomInt_LineConstructor` (split at domain bounds) →
per line, either

- **`IntPatch_GLine`** → build the exact `Geom_Circle`/`Ellipse`/`Line`/… directly. No
  approximation, no error. Pcurves obtained by `ProjLib` analytically.
- **`IntPatch_ALine`** → sample and approximate, or convert via `IntPatch_ALineToWLine`.
- **`IntPatch_WLine`** → `ApproxInt` multi-line fit.

The `theApproxS1`/`theApproxS2` flags control whether pcurves are produced at all —
skipping them is a meaningful saving when only the 3D curve is wanted (e.g. `Section`
without pcurves).

The long generated names (`GeomInt_TheComputeLineOfWLApprox`,
`GeomInt_MyBSplGradientOfTheComputeLineOfWLApprox`, …) are `AppDef`/`AppParCurves`
instantiations. There are only about four distinct algorithms behind the two dozen headers.

`GeomInt_LineTool` provides uniform access over the three `IntPatch_Line` kinds
(`NbVertex`, `Vertex`, `FirstParameter`, `LastParameter`, `Value`), so the constructor and
approximator can be written once.

`GeomAPI_IntSS` is the thin public wrapper over `GeomInt_IntSS`.

## What controls the output quality

| Knob | Effect |
|---|---|
| Tolerance passed to `IntPatch` (`TolArc`, `TolTang`) | How precisely the *points* are computed. |
| Tolerance passed to `ApproxInt` (`Tol3d`, `Tol2d`) | How closely the *fit* follows the points. |
| `Fleche`/deflection in `IntWalk` | How many points there are to fit. |
| `MaxDegree`, `MaxSegments` | Caps. **When `MaxSegments` is hit the tolerance is silently not met.** |
| Continuity request | Knot multiplicity, hence pole count. |
| `ApproxInt_KnotTools` curvature analysis | Where the knots go. |

An intersection edge that is "correct but has 800 poles" is as much a failure as one that is
inaccurate — it will make the next operation slow and the one after that fail. This is the
main reason `GeomConvert_ApproxCurve`-style simplification appears in healing pipelines.
