# `GProp`, `GCPnts`/`CPnts`, `LProp`/`GeomLProp`, `BndLib`/`GeomBndLib`, `IntAna`, `GC`/`gce`

The remaining `TKGeomBase` packages: measurement, sampling, local analysis, bounding,
analytic intersection, and construction helpers.

---

## `GProp` — global (mass) properties

Computes mass, centre of mass and the inertia matrix of point sets, curves, surfaces and
solids, **by integration**, and composes them.

| Class | Domain |
|---|---|
| `GProp_GProps` | The accumulator: mass, `CentreOfMass()`, `MatrixOfInertia()`, `MomentOfInertia(axis)`, `RadiusOfGyration`, `StaticMoments`, and `Add(other, density)` for composition. |
| `GProp_PGProps` | Weighted point sets. |
| `GProp_CelGProps` | Bounded **el**ementary curves (`gp_Lin`, `Circ`, `Elips`, `Parab`, `Hypr`) — closed form. |
| `GProp_SelGProps` | Bounded elementary **s**urfaces. |
| `GProp_VelGProps` | Elementary **v**olumes. |
| `GProp_PrincipalProps` | Diagonalises the inertia matrix → principal axes and moments; reports `HasSymmetryAxis`/`HasSymmetryPoint`. |
| `GProp_PEquation` | Given a point cloud and a tolerance, decide: coincident / collinear / coplanar / spatial, and return the line or plane. Useful far beyond mass properties. |

The general (non-elementary) case is in `BRepGProp` (`TKTopAlgo`) — see
`06-topology-algos/`. The essential idea: volume properties of a solid are computed by the
**divergence theorem**, integrating over the *faces* rather than the interior. Each face
contributes `∫∫ (P · n) dS`-style terms, evaluated by Gauss quadrature over the face's UV
domain, with the wire boundary handled by integrating along the pcurves. That is why
`BRepGProp_Face`/`_Domain` exist and why volume computation cost scales with face count and
requested accuracy, not with volume.

`GProp_ValueType` tags what is being accumulated. Composition works because all the
quantities are additive integrals — a compound's properties are the sum of its parts', and a
void is subtracted by giving it negative density.

---

## `GCPnts` / `CPnts` — sampling a curve

Turning a parametric curve into points, which is the first step of meshing, of drawing, and
of many approximations.

| Class | Distribution |
|---|---|
| `GCPnts_UniformAbscissa` | Points **equally spaced by arc length**. Requires solving `∫|C'| dt = s` repeatedly — that's `CPnts_AbscissaPoint`. |
| `GCPnts_QuasiUniformAbscissa` | Cheaper approximation of the same. |
| `GCPnts_UniformDeflection` | Spacing chosen so the chord never deviates from the curve by more than a given **deflection**. Requires C2. |
| `GCPnts_QuasiUniformDeflection` | Same criterion, not requiring C2 — subdivides and tests. |
| **`GCPnts_TangentialDeflection`** | **The one meshing uses.** Respects *both* a chordal deviation (`‖P1P3‖ ≤ deflection`) and an *angular* deviation between successive tangents. The angular criterion is what stops a large circle from being sampled with too few points despite meeting the chordal test. Parameters: `theAngularDeflection`, `theCurvatureDeflection`, `theMinimumOfPoints`, `theUTol`, `theMinLen`. |
| `GCPnts_AbscissaPoint` | Single point at a given arc-length distance from another. |
| `GCPnts_DistFunction`, `GCPnts_DistFunction2d` | `math_Function` giving the squared distance from `C(u)` to the chord line — the objective maximised to find the worst deviation in a span. |

`CPnts_AbscissaPoint` + `CPnts_MyGaussFunction` do the arc-length integration
(`∫ |C'(t)| dt` by Gauss quadrature) and its inversion (Newton on the integral).

`GeomAbs`-style enums `GCPnts_AbscissaType`, `GCPnts_DeflectionType` select internal
strategies (`Linear`, `Circular`, `Curved`) — analytic shortcuts again.

---

## `LProp` / `Geom2dLProp` / `GeomLProp` — local properties

Differential geometry at a point.

- `LProp_CLProps` / `LProp_SLProps` (`.gxx` generics) instantiated as
  `GeomLProp_CLProps`, `GeomLProp_SLProps`, `Geom2dLProp_CLProps2d`, and via
  `BRepLProp_CLProps`/`SLProps` for topology.
- Curve: `Tangent`, `Normal`, `Curvature`, `CentreOfCurvature`.
- Surface: `Normal`, `MinCurvature`, `MaxCurvature`, `CurvatureDirections`, `MeanCurvature`,
  `GaussianCurvature`, `IsUmbilic`, `IsCurvatureDefined`.
- `LProp_AnalyticCurInf` / `GeomLProp_CurveTool` — inflection points and curvature extrema
  in closed form for analytic curves.
- `Geom2dLProp_NumericCurInf2d`, `LProp_NumericCurInf` — the numeric fallback.
- `LProp_CurAndInf` — the result container (points of inflection and of curvature extremum).

Curvature extrema and inflections matter because they are where offsets degenerate and where
fillets change behaviour, so several algorithms split at them.

---

## `BndLib` / `GeomBndLib` / `Bnd` usage

`BndLib` computes bounding boxes of `gp_` shapes:
`BndLib::Add(gp_Lin, ...)`, `Add(gp_Circ, ...)`, `Add(gp_Cylinder, u1,u2,v1,v2, ...)`, etc. —
**tight** boxes for analytic geometry, exploiting the parametrisation rather than sampling.

`BndLib_Add2dCurve`, `BndLib_Add3dCurve`, `BndLib_AddSurface` handle adaptors: analytic
types get the exact box; B-splines get the **pole hull** (a valid but loose bound, then
optionally tightened by evaluation). `BndLib_AddSurface::AddOptimal` does the tightening.

`GeomBndLib` is the `Geom`-level façade. `BRepBndLib` (`TKTopAlgo`) lifts it to shapes,
adding `AddOBB`, `AddOptimal`, `AddClose`, and triangulation-based bounding.

The precision distinction matters: a loose box makes boolean broad-phase report false
overlaps and costs real time; too-tight a box that ignores tolerance causes missed
intersections. `Bnd_Box::Enlarge(tol)` with the shape's tolerance is the standard reconciliation.

---

## `IntAna` / `IntAna2d` — analytic intersections

Closed-form intersection of analytic geometry. **The fast path of the whole intersection
stack.**

| Class | Problem |
|---|---|
| `IntAna_IntConicQuad` | conic ↔ plane, and conic ↔ quadric |
| `IntAna_QuadQuadGeo` | **quadric ↔ quadric, when the result is expressible analytically** — plane/plane → line, plane/cylinder → line, ellipse or circle, cylinder/cylinder (coaxial or parallel) → circles/lines, sphere/plane → circle, and so on. Returns `IntAna_ResultType` (`Empty`, `Point`, `Line`, `Circle`, `Ellipse`, `Parabola`, `Hyperbola`, `Same`, `NoGeometricSolution`). |
| `IntAna_QuadQuadGeo` (cont.) | When there is no closed form (two general skew cylinders → a quartic space curve), it reports `NoGeometricSolution` and the caller falls back to marching. |
| `IntAna_Int3Pln` | three planes → point |
| `IntAna_IntLinTorus`, `IntAna_IntQuadQuad` | line ↔ torus (quartic, via `math_DirectPolynomialRoots`/`MathPoly`), general quadric pair |
| `IntAna_Curve`, `IntAna_ListOfCurve` | the analytic intersection curve representation |
| `IntAna2d_AnaIntersection` | 2D conic ↔ conic, all combinations, in closed form |

This package is the reason `plane ∩ cylinder` in OCCT gives you an exact `Geom_Ellipse`
rather than a 200-pole B-spline, which in turn is why chains of boolean operations on
prismatic parts stay clean.

---

## `GC`, `GCE2d`, `gce` — construction helpers

"Make me the circle through three points" and similar. Three layers of the same idea:

- **`gce`** — returns `gp_` value objects. `gce_MakeCirc`, `gce_MakeLin`, `gce_MakePln`,
  `gce_MakeRotation`, `gce_MakeMirror`, `gce_MakeDir`, …
- **`GC`** — returns `Handle(Geom_*)`. `GC_MakeArcOfCircle`, `GC_MakeSegment`,
  `GC_MakeCircle`, `GC_MakeTrimmedCone`, `GC_MakeEllipse`, …
- **`GCE2d`** — returns `Handle(Geom2d_*)`.

All derive from a `*_Root` with `IsDone()` and a `gce_ErrorType` status
(`gce_ConfusedPoints`, `gce_NullAxis`, `gce_NegativeRadius`, `gce_ColinearPoints`, …), so
they never throw for a geometrically-degenerate input — you check. This makes them the
right thing to use when the input comes from a user or a file.

The heavyweight version of "construct geometry from constraints" is `Gcc`/`Geom2dGcc`
(tangency constraint solving) in `TKGeomAlgo` — see `11-hlr-misc/`.
