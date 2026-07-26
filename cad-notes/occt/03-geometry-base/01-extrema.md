# `Extrema` — Distances and Extremal Points

`src/ModelingData/TKGeomBase/Extrema/`

The distance/extremum engine. Underneath `BRepExtrema`, `GeomAPI_ProjectPointOnCurve/Surf`,
`ProjLib`, and the starting-point search of most intersection algorithms.

## The naming scheme

`Extrema_Ext<A><B>` where `A`,`B` ∈ {`P`(oint), `C`(urve), `S`(urface)}, plus modifiers:

| Class | Problem |
|---|---|
| `Extrema_ExtPC`, `ExtPC2d` | point ↔ curve |
| `Extrema_ExtPS` | point ↔ surface |
| `Extrema_ExtCC`, `ExtCC2d` | curve ↔ curve |
| `Extrema_ExtCS` | curve ↔ surface |
| `Extrema_ExtSS` | surface ↔ surface |
| `Extrema_ExtPElC`, `ExtPElC2d` | point ↔ **el**ementary (analytic) curve — closed form |
| `Extrema_ExtPElS` | point ↔ elementary surface — closed form |
| `Extrema_ExtElC`, `ExtElC2d` | analytic curve ↔ analytic curve — closed form |
| `Extrema_ExtElCS`, `ExtElSS` | analytic curve/surface pairs — closed form |
| `Extrema_ExtPExtS` | point ↔ surface of linear **ext**rusion (specialised) |
| `Extrema_ExtPRevS` | point ↔ surface of **rev**olution (specialised) |
| `Extrema_LocateExtPC`, `LocateExtCC`, `LocateExtPC2d` | **local** extremum near a supplied guess |
| `Extrema_GenExtPS`, `GenExtCS`, `GenExtSS` | **generic** (sampling + Newton) fallback |
| `Extrema_GlobOptFuncCC`, `GlobOptFuncCS`, `GlobOptFuncCQuadric`, `GlobOptFuncConicS` | objective functions for global optimisation |

## The three-tier strategy

This structure repeats throughout OCCT and `Extrema` is the clearest example:

1. **Analytic tier** (`Ext*El*`). If both operands are elementary, solve in closed form.
   Point-to-line is a projection; point-to-circle is one evaluation; line-to-line is a
   2×2 solve. No iteration, no tolerance, exact.
2. **Specialised tier** (`ExtPExtS`, `ExtPRevS`, `GlobOptFuncCQuadric`). Extrusions and
   revolutions reduce to a lower-dimensional problem on the basis curve.
3. **Generic tier** (`GenExtPS`, `GenExtCS`, `GenExtSS`). Sample the parameter domain on a
   grid, find local minima of the sampled distance, then refine each with Newton
   (`math_FunctionSetRoot` on `Extrema_FuncPSNorm`/`FuncExtCS`/`FuncExtSS`).

The dispatcher (`Extrema_ExtPS` etc.) picks the tier by `GetType()` on the adaptor. The
generic tier's grid resolution (`NbU`, `NbV`) is a constructor parameter and directly
controls whether you find all the extrema — **too coarse a grid silently misses solutions.**
This is the root cause of most "OCCT found the wrong closest point" reports.

## The functionals

| Function class | Condition solved |
|---|---|
| `Extrema_FuncPSNorm` | `(P − S(u,v)) · Su = 0`, `(P − S(u,v)) · Sv = 0` — the distance vector is **normal** to the surface. Two equations, two unknowns. |
| `Extrema_FuncPSDist` | Minimises the *squared* distance directly (used where the normal formulation is degenerate). |
| `Extrema_FuncExtCS` | `(C(t) − S(u,v))` normal to both the curve tangent and the surface tangent plane — 3 equations, 3 unknowns. |
| `Extrema_FuncExtSS` | Distance vector normal to both tangent planes — 4 equations, 4 unknowns. |

These are `math_FunctionSetWithDerivatives` subclasses. **Read them if you want the exact
equations OCCT solves** — they are short and unambiguous, unlike the prose.

Note the structural correspondence with the intersection stack: the same 2/3/4-dimensional
Newton problems appear, which is why `MathSys_Newton2D/3D/4D` (see `01-foundation/10`) is
aimed squarely at both.

## Global optimisation path

`Extrema_GGenExtCC` uses `math_GlobOptMin` (Evtushenko's non-uniform-mesh algorithm) with
`Extrema_GlobOptFuncCC` as the objective, giving a **globally** minimal curve–curve distance
rather than a local one. `Extrema_GlobOptFuncCQuadric` and `GlobOptFuncConicS` are
specialisations exploiting quadric/conic structure.

This matters because sampling-plus-Newton is a local method: it converges to *a* minimum
near each sample, and if the true minimum falls between samples it is missed. Global
optimisation trades time for a guarantee.

## Results API

Uniform across the family:

```cpp
Extrema_ExtPS anExt(aPnt, aSurfAdaptor, aTolU, aTolV);
if (anExt.IsDone() && anExt.NbExt() > 0) {
  for (int i = 1; i <= anExt.NbExt(); ++i) {
    double aSqDist  = anExt.SquareDistance(i);
    Extrema_POnSurf aPOnS = anExt.Point(i);   // has Value() and Parameter(u,v)
  }
}
```

`Extrema_POnCurv`, `Extrema_POnCurv2d`, `Extrema_POnSurf` are the solution point types
(point + parameter(s)). Sequences of them are the result containers.

Note: **`SquareDistance`, not `Distance`** — avoids a `sqrt` in comparisons, and you must
remember to take the root. `Extrema_ExtFlag` (`MIN`/`MAX`/`MINMAX`) and `Extrema_ExtAlgo`
(`Grad`/`Tree`) select what to look for and how.

`Extrema_ExtAlgo_Tree` uses a `Bnd_Sphere` tree (`Extrema_HUBTreeOfSphere`) over the sample
grid to prune — that is what `Bnd_Sphere`'s `U`/`V` fields exist for.

## `Extrema_CurveTool` / `Extrema_Curve2dTool` / `Extrema_SurfaceTool`

Static-function adapters over `Adaptor3d_Curve` etc., used to instantiate the `.gxx`
generics. When you see `Extrema_EPCOfExtPC` and similar unpronounceable names, they are
generated instantiations — `E`xtrema `P`oint `C`urve `Of` `Ext`rema`PC`. Ignore them; the
readable entry points are `Extrema_ExtPC` and friends.

## Practical notes

- The tolerances `TolU`/`TolV` are **parametric**. Use `Adaptor::Resolution(tol3d)`.
- `Extrema_ExtCC` on two curves that are *coincident over an interval* returns
  `IsParallel() == true` and no discrete extrema. Callers must check this.
- For point→surface, prefer `GeomAPI_ProjectPointOnSurf` (a thin façade over `Extrema_ExtPS`
  that also handles the "nearest" bookkeeping) unless you need all extrema.
