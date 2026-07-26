# Surface ∩ Surface — `IntPatch`

`src/ModelingAlgorithms/TKGeomAlgo/IntPatch/` (~42 kLOC, 91 files)

The central engine. Everything else in the intersection stack either feeds it or consumes
its output.

## Entry point

```cpp
IntPatch_Intersection anInt;
anInt.Perform(theS1, theD1,      // Handle(Adaptor3d_Surface), Handle(Adaptor3d_TopolTool)
              theS2, theD2,
              theTolArc,          // tolerance on the domain boundary arcs
              theTolTang,         // tangency tolerance
              theIsGeomInt,       // allow geometric (exact) results?
              theRuledSurf, theIsReqToKeepRLine, theIsReqToPostWLProc);
// results:
anInt.NbLines();  anInt.Line(i);   // Handle(IntPatch_Line)
anInt.NbPnts();   anInt.Point(i);  // IntPatch_Point
anInt.TangentFaces();
```

Note the operands are **adaptor + topological tool** pairs. The adaptor supplies evaluation
and `GetType()`; the tool supplies the domain boundary and classification. Swap
`Adaptor3d_TopolTool` for `BRepTopAdaptor_TopolTool` and the same call intersects two *faces*
instead of two surfaces.

## The dispatch

`IntPatch_Intersection::Perform` classifies each surface as implicit (`I`) or parametric
(`P`) from `GetType()`:

- `GeomAbs_Plane`, `Cylinder`, `Cone`, `Sphere` → implicit.
  (**Torus is deliberately not** in the quadric fast path in most branches — it is degree 4,
  and `IntAna_QuadQuadGeo` handles only quadrics. Torus goes through the parametric path or
  through `IntAna_IntLinTorus` for the line case.)
- everything else → parametric.

Then:

### 1. `IntPatch_ImpImpIntersection` — quadric ∩ quadric

Delegates to `IntAna_QuadQuadGeo`, which returns an `IntAna_ResultType`:

| Result | Example |
|---|---|
| `IntAna_Line` | plane ∩ plane; plane ∩ cylinder (parallel) |
| `IntAna_Circle` | plane ∩ sphere; plane ⟂ cylinder axis; cylinder ∩ coaxial cylinder |
| `IntAna_Ellipse` | plane ∩ cylinder (oblique); plane ∩ cone |
| `IntAna_Parabola`, `IntAna_Hyperbola` | plane ∩ cone at the critical angles |
| `IntAna_Point` | tangential contact, apex touching |
| `IntAna_Empty`, `IntAna_Same` | disjoint / coincident |
| `IntAna_NoGeometricSolution` | e.g. two skew cylinders — the true curve is quartic. **Fall through to the parametric path.** |

Output is an `IntPatch_GLine` wrapping the exact `gp_` conic. This is the cheapest and
most accurate path and it covers the majority of real mechanical CAD.

### 2. `IntPatch_ImpPrmIntersection` — implicit ∩ parametric

Substitute: `f(S(u,v)) = 0`. One scalar equation in two unknowns → a curve in the parametric
surface's `(u,v)` domain.

- The function is `IntPatch_TheSurfFunction` (an `IntImp_ZerImpFunc` instantiation) over
  `IntSurf_Quadric`.
- Starting points come from `IntPatch_TheSearchInside` (interior points, for closed loops) and
  from scanning the parametric surface's boundary arcs (`IntPatch_ArcFunction` +
  `IntStart` machinery) for crossings.
- Marching is `IntPatch_TheIWalking` (an `IntWalk_IWalking` instantiation), producing
  `IntPatch_TheIWLineOfTheIWalking` → `IntPatch_WLine`.

### 3. `IntPatch_PrmPrmIntersection` — parametric ∩ parametric

The general and hardest case. `S₁(u₁,v₁) − S₂(u₂,v₂) = 0` — 3 equations, 4 unknowns, so the
solution set is 1-dimensional.

Strategy:

1. **Discretise both surfaces** into `IntPatch_Polyhedron` (a grid of triangles over the
   parameter domain, with its own bounding structure).
2. **Find candidate intersecting triangle pairs.** Historically
   `IntPatch_InterferencePolyhedron`; now `IntPatch_PolyhedronBVH` + `IntPatch_BVHTraversal`
   (a `BVH_PairTraverse`), which is a real improvement — the old code was a grid/octree
   (`IntPatch_PrmPrmIntersection_T3Bits` is a bit-packed 3D occupancy grid, still present).
3. **Refine each candidate** to an exact intersection point → starting points.
4. **March** from each with `IntWalk_PWalking`, which solves the 4-unknown system stepwise.

The discretisation resolution is the accuracy/robustness knob and the classic source of
missed intersections: two surfaces that touch over a region smaller than one triangle are
simply not seen.

## After the engine: `IntPatch_LineConstructor`

Raw lines are computed over the surfaces' *natural* domains. `IntPatch_LineConstructor::Perform`
then, for each line:

- walks along it, classifying each point against **both** `TopolTool` domains,
- splits it at the points where it crosses a domain boundary,
- discards the segments classified OUT,
- attaches the boundary `IntSurf_Transition`s to the retained segments' ends.

This is where "two infinite surfaces" becomes "two faces", and where most trimming bugs
live.

## Supporting classes

| Class | Role |
|---|---|
| `IntPatch_Polyhedron`, `IntPatch_Polygo`, `IntPatch_PolyLine`, `IntPatch_PolyArc` | Linear approximations of a surface / of its boundary arcs, for the discrete pre-pass. |
| `IntPatch_PolyhedronBVH`, `IntPatch_BVHTraversal` | The modern broad phase (`BVH_PrimitiveSet` + pair traversal). |
| `IntPatch_HInterTool` | Miscellaneous helpers that "did not fit into `Adaptor3d`" (the source comment says so, in French). |
| `IntPatch_ArcFunction` | `math_FunctionWithDerivative` for "where does this boundary arc cross the other surface?" |
| `IntPatch_CSFunction`, `IntPatch_CurvIntSurf` | curve-on-surface ∩ surface. |
| `IntPatch_ALineToWLine` | Sample an analytic line into a walking line. |
| `IntPatch_WLineTool` | Post-processing of walking lines: purge duplicate/degenerate points, join, split at singularities. (`theIsReqToPostWLProc` in the `Perform` signature.) |

## The hard cases, and how OCCT handles them (or doesn't)

| Case | Behaviour |
|---|---|
| **Tangential contact** | The Jacobian is singular; Newton stalls. Detected via `TolTang` and reported as `Tangency()` on the line, or as a tangent `IntPatch_Point`. `TangentFaces()` reports whole-surface tangency. This is the weakest area of any kernel. |
| **Coincident surfaces** | `IntAna_Same` in the analytic case; in the general case the walker produces garbage, so it is screened for beforehand. |
| **Closed intersection loops** | Cannot be found by boundary scanning. `IntSurf_InteriorPoint` / `IntPatch_TheSearchInside` exist purely for this. If the loop is small relative to the sampling grid, it is missed. |
| **Near-tangential ("grazing") intersections** | The intersection curve is long and the surfaces are nearly parallel along it; step control degenerates and the walker takes thousands of tiny steps or jumps off. |
| **Singular points** (cone apex, sphere pole) | The walker must not step onto them; `IntWalk` has explicit handling and `IntPatch_WLineTool` splits lines there. |
| **Self-intersecting operands** (offset surfaces, `r > R` tori) | Not handled; results are undefined. |

If you want to understand where CAD booleans fail in practice, it is nearly always one of
these six rows.
