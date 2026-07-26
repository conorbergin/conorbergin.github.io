# PCurves, Seams and Periodicity

The 2D world. Under-documented, disproportionately responsible for bugs, and impossible to
avoid once you go past reading geometry.

## Why pcurves exist

A face is a **bounded region of a surface**. The bound must be expressed in the surface's own
`(u,v)` domain, because:

- **classification** ("is this point in the face?") is a 2D point-in-polygon problem
  (`12-theory/08`);
- **meshing** triangulates in `(u,v)` (`12-theory/10`);
- **trimming** in 3D would require intersecting the boundary curve with the surface at every
  query.

So each edge of a face carries a **pcurve**: a `Geom2d_Curve` in that face's parameter space,
such that `S(Cuv(t)) ≈ C3d(t)`.

An edge shared by two faces therefore has **two** pcurves, one per surface, plus one 3D curve.
Keeping the three consistent is the `SameParameter` invariant (`12-theory/02`).

## Where a pcurve comes from

Three routes, in decreasing order of quality:

1. **Analytically**, when both operands are elementary. A line on a cylinder projects to a
   `gp_Lin2d` (a helix's pcurve is a straight line in UV!); a circle on a plane to a
   `gp_Circ2d`. `ProjLib_Plane`, `ProjLib_Cylinder`, `ProjLib_Cone`, `ProjLib_Sphere`,
   `ProjLib_Torus`. Exact, no tolerance.
2. **By approximation.** `ProjLib_ComputeApprox` (analytic surface) or
   `ProjLib_ComputeApproxOnPolarSurface` (general/NURBS). Fits a 2D B-spline.
   `ProjLib_ProjectedCurve` is the dispatcher: "try the particular case if possible, otherwise
   approximate".
3. **As a by-product of an intersection.** The best case: `IntSurf_PntOn2S` carries
   `(u₁,v₁)` and `(u₂,v₂)` alongside the 3D point, so both pcurves are fitted together with
   the 3D curve in one MultiLine pass (`04-intersection/04`) and come out
   `SameParameter`-clean.

`BRepLib::BuildCurve2d` and `BOPTools_AlgoTools2D::BuildPCurveForEdgeOnFace` are the usual
entry points; `ShapeConstruct_ProjectCurveOnSurface` is the robust version used by healing.

## Why projection is genuinely hard

### Multi-valuedness on a periodic surface

`u` and `u + 2πk` denote the same 3D point. Projecting point by point gives no way to choose
`k`, and choosing inconsistently produces a pcurve that jumps by a period mid-way. The fix is
to make the projector **stateful**: track the previous point and pick the lift closest to it.
That is why `ProjLib_CompProjectedCurve` and `ShapeAnalysis_Curve::NextProject` exist and why
naive "project each sample independently" code fails on cylinders.

### The projection may not be a single connected curve

A curve can leave the surface and come back, or project to several disjoint pieces.
`ProjLib_CompProjectedCurve` returns a set of **intervals**. Code assuming one output curve is
wrong.

### Singularities

At a cone apex or sphere pole, `(u,v)` is not unique — every `u` maps to the same point. A
pcurve approaching the pole must be *routed* along the `v = π/2` line rather than converging to
a single UV point, which is exactly what a **degenerate edge** is (`12-theory/07`).

## Seams

On a periodic surface, the face's UV boundary must include the seam where the parametrisation
wraps.

**A seam edge appears twice in the same wire, with two pcurves on the same surface** — one at
`u = 0`, one at `u = 2π`. Stored as a single `BRep_CurveOnClosedSurface` representation
holding both, plus the continuity between the two sides.

```cpp
bool isSeam = BRep_Tool::IsClosed(anEdge, aFace);
Handle(Geom2d_Curve) pc1, pc2;
double f, l;
BRep_Tool::CurveOnSurface(anEdge, pc1, pc2, aFace, f, l);   // the two-pcurve overload
```

Things that break on seams:

- Any code assuming one pcurve per (edge, face). This is the most common seam bug.
- Wire traversal: the seam edge is visited twice, once FORWARD and once REVERSED, and you must
  pick the matching pcurve by orientation.
- Outer-wire determination: a wire wrapping the seam encloses the whole surface, so the
  area-sign test is ambiguous. `ShapeFix_Face::FixAddNaturalBound` and `FixMissingSeam`.
- Booleans: `BOPTools_AlgoTools3D::DoSplitSEAMOnFace` exists solely to handle splitting a seam.

`ShapeFix_Face::FixMissingSeam` adding an absent seam is one of the most-used IGES import
repairs, because IGES has no seam concept.

## Periodic parameter arithmetic

Comparing parameters on a periodic curve or surface requires modular arithmetic, and OCCT
provides the primitives:

| Function | Purpose |
|---|---|
| `ElCLib::InPeriod(U, UFirst, ULast)` | Bring `U` into `[UFirst, ULast)`. |
| `ElCLib::AdjustPeriodic(UFirst, ULast, prec, U1, U2)` | Normalise a **pair** so `U1 < U2`, handling the seam. The number of trimming bugs this prevents is large. |
| `Geom_Curve::Period()`, `IsPeriodic()` | |
| `Geom_Surface::UPeriod()`, `IsUPeriodic()`, … | |
| `MathUtils_Domain` | The modern helpers: contains / clamp / normalise / equality. |

Two traps:

- `Geom_TrimmedCurve` on a periodic basis can have `First > Last`, or a range spanning the
  seam. `SetTrim` has an `theAdjustPeriodic` flag.
- `Geom_BSplineCurve::SetNotPeriodic()` **changes the pole count**. Any cached index is stale.
- `Geom_BSplineCurve::SetOrigin(u)` rotates a periodic curve's seam — useful for making two
  periodic curves compatible before lofting.

## `SameParameter` again, from the 2D side

The invariant is `dist(C3d(t), S(Cuv(t))) ≤ tol` **using the same `t`**. That means the pcurve
cannot be reparametrised freely: it must be *parametrised by the 3D curve's parameter*.

A pcurve produced by an independent projection generally is *not*, because the projection has
its own natural parametrisation. `Approx_SameParameter` reparametrises it to match; when it
cannot within tolerance, `BRepLib::SameParameter` raises the edge tolerance instead.

Measuring the deviation is `GeomLib_CheckCurveOnSurface` / `BRepLib_ValidateEdge`
(the latter offering a fast sampled method and an exact one).

## Practical checklist when you have pcurve trouble

1. Does the edge have a pcurve on this face at all?
   `BRep_Tool::CurveOnSurface(E, F, f, l)` returning null usually means the *face was moved*
   after the pcurve was built — the lookup matches on surface **and location**.
2. Is it a seam? `BRep_Tool::IsClosed(E, F)`.
3. Is it degenerate? `BRep_Tool::Degenerated(E)` — then there is no 3D curve.
4. Is `SameParameter` actually true, or just flagged?
   `BRepLib_ValidateEdge` / `GeomLib_CheckCurveOnSurface` measures it.
5. Is the surface periodic, and does the pcurve stay in one period?
6. Are the ranges consistent? `BRep_Tool::Range(E, F)` versus `BRep_Tool::Range(E)`.
