# The Intersection Stack — Map

There are ~15 `Int*` packages and they are the hardest part of OCCT to navigate. This page
is the map; the following notes go into each layer.

## The organising principle

Intersection in OCCT is decided by a **two-axis classification of the operands**:

- **Implicit / analytic** (`I`) — a plane, cylinder, cone, sphere, torus, i.e. something with
  an equation `f(x,y,z) = 0`.
- **Parametric** (`P`) — a B-spline, Bezier, swept or offset surface. You can evaluate
  `S(u,v)` but there is no equation.

That gives three cases, and OCCT has a distinct algorithm for each:

| Case | Method | Class |
|---|---|---|
| **Implicit ∩ Implicit** | Closed form. Substitute one equation into the other; solve. | `IntPatch_ImpImpIntersection` → `IntAna_QuadQuadGeo` |
| **Implicit ∩ Parametric** | Substitute the parametrisation into the implicit equation: `f(S(u,v)) = 0`. One equation, two unknowns → a curve in `(u,v)`. March it. | `IntPatch_ImpPrmIntersection` |
| **Parametric ∩ Parametric** | `S₁(u₁,v₁) − S₂(u₂,v₂) = 0`. Three equations, four unknowns → a 1-dimensional solution set. March it. | `IntPatch_PrmPrmIntersection` → `IntWalk_PWalking` |

Everything else in the stack is either (a) finding starting points for the marching,
(b) representing the results, or (c) converting the marched polylines into real geometry.

## The layer diagram

```
                       user-facing
  BRepAlgoAPI_Section, GeomAPI_IntSS, BRepAlgoAPI_* (booleans)
        │                     │                 │
        ▼                     ▼                 ▼
   IntTools_*  ◄──────── GeomInt_IntSS      BRepIntCurveSurface
   (BOP: face/face,           │              IntCurvesFace
    edge/face, edge/edge,     │
    with tolerances)          │
        └──────────┬──────────┘
                   ▼
          IntPatch_Intersection            <── the surface/surface dispatcher
             ├── IntPatch_ImpImpIntersection   ──► IntAna_QuadQuadGeo   (analytic)
             ├── IntPatch_ImpPrmIntersection   ──┐
             └── IntPatch_PrmPrmIntersection   ──┤
                                                 ▼
                       IntStart (starting points) + IntWalk (marching)
                                                 │
                                                 ▼
                       IntSurf (result points/lines)  +  IntImp (implicit solving)
                                                 │
                                                 ▼
                       ApproxInt / GeomInt (polyline → B-spline)

  2D:  IntRes2d (results) ← Intf/IntCurve/Geom2dInt (curve∩curve in 2D)
  Discrete: IntPolyh, Intf (polyhedron/polygon interference)
```

## Package-by-package, one line each

| Package | Role |
|---|---|
| `IntAna`, `IntAna2d` | **Closed-form** analytic intersections. (In `TKGeomBase` — see `03-geometry-base/04`.) |
| `IntPatch` | **The surface–surface engine.** Dispatcher + the three case algorithms + line/point representations + line construction. |
| `IntStart` | **Starting-point search.** Finds where an intersection line crosses a surface's boundary, and interior points on closed intersection loops. `.gxx` generics. |
| `IntWalk` | **Marching / walking.** `IntWalk_PWalking` (parametric–parametric), `IntWalk_IWalking` (implicit–parametric). |
| `IntImp` | The generic implicit-function solver used by the walkers (`IntImp_Int2S`, `IntImp_ZerImpFunc`). `.gxx`. |
| `IntImpParGen` | Generic implicit ∩ parametric in 2D. |
| `IntSurf` | **Result vocabulary** for surface intersections: `PntOn2S`, `LineOn2S`, `PathPoint`, `InteriorPoint`, `Transition`, `Quadric`. |
| `IntRes2d` | **Result vocabulary** for 2D curve intersections: `IntersectionPoint`, `IntersectionSegment`, `Transition`, `Domain`. |
| `IntCurve` | 2D curve ∩ curve on analytic curves (`IntCurve_IntConicConic`, `IntCurve_IntImpConicParConic`). |
| `Geom2dInt` | 2D intersection of `Geom2d` curves (instantiations of `IntRes2d`/`IntCurve` generics). Used by `Geom2dAPI_InterCurveCurve` and by every 2D classification. |
| `IntCurveSurface` | Curve ∩ surface. |
| `IntCurvesFace` | Curve ∩ *face* (adds the trimming test). Used by classification via ray casting. |
| `IntPolyh` | **Polyhedral** (triangulated) surface intersection — the "hard case" fallback and the starting-point provider for difficult parametric pairs. |
| `Intf` | Interference of **polygons/polyhedra**: `Intf_InterferencePolygonPolygon`, `Intf_InterferencePolygon2d`, `Intf_Tool`. Low-level discrete. |
| `Intrv` | 1D interval algebra (`Intrv_Interval`, `Intrv_Intervals`) — used by HLR. |
| `ApproxInt` | Convert a marched polyline (`IntSurf_LineOn2S`) into B-spline geometry: the 3D curve **and** both pcurves, fitted together. |
| `GeomInt` | The `Geom`-level façade: `GeomInt_IntSS`. Owns the whole pipeline for untrimmed surfaces. |
| `IntTools` | **The BOP-level intersection layer**: face/face, edge/face, edge/edge, with shape tolerances, in `TKBO`. |
| `IntStart`/`IntPatch` `TopolTool` usage | Domain restriction — see `02-modeling-data/04-adaptors.md`. |

## Why so many packages for one operation

Three forces:

1. **The `.gxx` generic mechanism.** Before templates, code reuse meant textual inclusion with
   macro-substituted type names. `IntWalk_TheInt2S`, `IntPatch_TheSurfFunction`,
   `Geom2dInt_TheDistBetweenPCurvesOfTheIntPCurvePCurveOfGInter` are *generated instantiation
   names*. There are far fewer real algorithms than there are classes.
2. **The results have rich topology.** An intersection is not a curve; it is a set of curves
   and points, each carrying **transition** data (does the line enter or leave? is the contact
   tangential?), each possibly closed, each possibly needing to be split at surface
   boundaries. `IntSurf`/`IntRes2d`/`IntPatch_Line` exist to carry that.
3. **Each layer must work both trimmed and untrimmed.** The same engine serves
   "intersect these two infinite surfaces" (`GeomAPI_IntSS`) and "intersect these two faces
   respecting their wires and tolerances" (`IntTools_FaceFace`). The `Adaptor3d_TopolTool`
   indirection is how.

## Reading order

1. `01-results-vocabulary.md` — the types, so the rest is readable.
2. `02-surface-surface.md` — `IntPatch`, the dispatcher and the three cases.
3. `03-starting-points-and-walking.md` — `IntStart`, `IntWalk`, `IntImp`. The core numerics.
4. `04-approximation-of-results.md` — `ApproxInt`, `GeomInt`.
5. `05-curves-and-discrete.md` — 2D, curve/surface, polyhedral.
6. `05-boolean/` — `IntTools` and how BOP uses all of it.
