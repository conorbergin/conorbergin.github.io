# `Geom` / `Geom2d` — the Parametric Geometry Hierarchy

`src/ModelingData/TKG3d/Geom/`, `src/ModelingData/TKG2d/Geom2d/`

Handle-managed, polymorphic, **transformable** parametric geometry. This is what a
`BRep_TFace` points at. Pure functions of parameters — no trimming by wires, no tolerance,
no topology.

## Class tree (3D)

```
Geom_Geometry                                    Transform/Transformed, Copy, Mirror/Rotate/Scale/Translate
├── Geom_Point ── Geom_CartesianPoint
├── Geom_Vector ── Geom_Direction, Geom_VectorWithMagnitude
├── Geom_AxisPlacement ── Geom_Axis1Placement, Geom_Axis2Placement
├── Geom_Curve
│   ├── Geom_Conic ── Geom_Line*, Geom_Circle, Geom_Ellipse, Geom_Hyperbola, Geom_Parabola
│   ├── Geom_BoundedCurve ── Geom_BezierCurve, Geom_BSplineCurve, Geom_TrimmedCurve
│   └── Geom_OffsetCurve
└── Geom_Surface
    ├── Geom_ElementarySurface ── Geom_Plane, Geom_CylindricalSurface,
    │                             Geom_ConicalSurface, Geom_SphericalSurface,
    │                             Geom_ToroidalSurface
    ├── Geom_SweptSurface ── Geom_SurfaceOfLinearExtrusion, Geom_SurfaceOfRevolution
    ├── Geom_BoundedSurface ── Geom_BezierSurface, Geom_BSplineSurface,
    │                          Geom_RectangularTrimmedSurface
    └── Geom_OffsetSurface
```

*`Geom_Line` derives directly from `Geom_Curve`, not from `Geom_Conic`.*

`Geom2d` mirrors this exactly minus the surfaces: `Geom2d_Curve`, `Geom2d_Conic`,
`Geom2d_Line/Circle/Ellipse/Hyperbola/Parabola`, `Geom2d_BoundedCurve`,
`Geom2d_BezierCurve/BSplineCurve/TrimmedCurve`, `Geom2d_OffsetCurve`, plus
`Geom2d_Point/CartesianPoint`, `Geom2d_Vector/Direction/VectorWithMagnitude`,
`Geom2d_AxisPlacement`, `Geom2d_Transformation`.

## The `Geom_Curve` interface

```cpp
// domain
double FirstParameter() const;   double LastParameter() const;
bool   IsClosed()  const;        bool   IsPeriodic() const;   double Period() const;
GeomAbs_Shape Continuity() const;  bool IsCN(int N) const;

// evaluation — pure virtual in master are the Eval* forms (see 00-orientation/03)
gp_Pnt EvalD0(double U) const;
ResD1  EvalD1(double U) const;    // { gp_Pnt Point; gp_Vec D1; }
ResD2  EvalD2(double U) const;    ResD3 EvalD3(double U) const;
gp_Vec EvalDN(double U, int N) const;
void   D0/D1/D2/D3(...) const;    // non-virtual wrappers
gp_Pnt Value(double U) const;

// modification
void   Reverse();                 double ReversedParameter(double U) const;
void   Transform(const gp_Trsf&); double TransformedParameter(double U, const gp_Trsf&) const;
double ParametricTransformation(const gp_Trsf&) const;
```

`ReversedParameter` / `TransformedParameter` exist because reversing or scaling a curve
changes the *parameter mapping* differently per type: a `Geom_Line` scaled by 2 has its
parameters halved; a `Geom_Circle` does not change parametrisation at all. Any code that
transforms geometry and keeps parameters must go through these.

`Geom_Surface` is analogous with `Bounds(u1,u2,v1,v2)`, `IsUClosed/IsVClosed`,
`IsUPeriodic/IsVPeriodic`, `UPeriod/VPeriod`, `UIso(u)`/`VIso(v)` (returning a
`Handle(Geom_Curve)`), `UReverse`/`VReverse`, `EvalD0(u,v)`…`EvalDN(u,v,Nu,Nv)`.

## The concrete types, and what to know about each

### Analytic curves (`Geom_Conic` family)

Wrap a `gp_` shape plus `gp_Ax2` placement; all evaluation delegates to `ElCLib`. Exact,
cheap, and **the reason OCCT can intersect a cylinder and a plane analytically instead of
marching.** `Geom_Line` is infinite; the conics are infinite (hyperbola, parabola) or
naturally periodic (circle, ellipse).

### `Geom_BezierCurve`

Poles + optional weights, degree = nbPoles − 1, parametrised on `[0,1]`. Degree is capped
(`MaxDegree() == 25`). Supports `Increase`, `InsertPoleAfter`, `RemovePole`, `Segment`.
Mostly an intermediate: intersection and approximation results are produced as Bezier
segments and then joined into B-splines (`Convert_CompBezierCurvesToBSplineCurve`).

### `Geom_BSplineCurve` — the general case

Poles, optional weights, **distinct knots + multiplicities** (see `01-foundation/07`),
degree, periodic flag. All real work forwards to `BSplCLib`. Editing API:
`InsertKnot(s)`, `RemoveKnot`, `IncreaseDegree`, `IncreaseMultiplicity`,
`Segment`, `SetPeriodic`/`SetNotPeriodic`, `SetOrigin` (rotate a periodic curve's seam),
`MovePoint`, `MovePointAndTangent`.

Facts that catch people:
- Knots/poles are **1-based** arrays.
- `SetNotPeriodic()` changes the pole count. Do not cache indices across it.
- `IsRational()` is false when *all* weights are equal, not when weights are absent.
- Continuity is `CN` unless a knot has multiplicity ≥ degree − k; `Continuity()` reports
  the minimum over interior knots.

### `Geom_TrimmedCurve`

**A wrapper, not a new curve.** Holds a basis curve and `[u1,u2]`. Evaluation forwards.
Nesting them is legal and happens (a trim of a trim); `BasisCurve()` may itself be trimmed.
Most algorithms want the basis + range instead, which is what `GeomAdaptor` gives you.

Note it can *extend* a periodic curve's usable range, and `SetTrim` has a `theAdjustPeriodic`
flag controlling seam handling.

### `Geom_OffsetCurve`

Basis curve + offset distance + a **reference direction** `V`. The offset is taken in the
direction `V × T` where `T` is the basis tangent — i.e. it is a *planar-style* offset that
needs a plane normal. Evaluation requires the basis curve to be at least C1 and its
derivative non-zero; at inflections/cusps the offset self-intersects. `Geom_OffsetCurve` is
happy to represent a self-intersecting curve — the header says so explicitly.

Offset derivatives need one more order than the basis: `EvalD1` on the offset calls `EvalD2`
on the basis. This is why offsets of C1 B-splines throw at knots.

### Analytic surfaces (`Geom_ElementarySurface`)

`Geom_Plane`, `CylindricalSurface`, `ConicalSurface`, `SphericalSurface`, `ToroidalSurface`.
`gp_Ax3` placement, parametrisation delegated to `ElSLib` (see `01-foundation/08` for the
formulas and the singularities). All are infinite or periodic; **trimming to a finite patch is
the job of `Geom_RectangularTrimmedSurface` or, in a B-Rep, of the face's wires.**

### `Geom_SurfaceOfLinearExtrusion`

`S(u,v) = C(u) + v · D`. Infinite in `v`. Degenerate if the basis curve has a point where
its tangent is parallel to `D`.

### `Geom_SurfaceOfRevolution`

`S(u,v)` = the meridian `C(v)` rotated by `u` about an axis. `u` periodic. **Singular
wherever the meridian meets the axis** — this is the general form of the sphere-pole problem
and it is where most surface-of-revolution bugs live. Note the parameter order: `u` is the
rotation angle, `v` is the meridian parameter.

### `Geom_BezierSurface` / `Geom_BSplineSurface`

Tensor product; `NCollection_Array2` of poles with rows = U. Everything forwards to
`BSplSLib`. Same editing API doubled per direction (`InsertUKnots`/`InsertVKnots`,
`ExchangeUV`, `SetUPeriodic`, `UMultiplicities`, …).

### `Geom_RectangularTrimmedSurface`

Wrapper restricting `(u,v)` to a box. Same caveats as `Geom_TrimmedCurve`.

### `Geom_OffsetSurface`

Basis surface + distance, offset along the normal. **The hard one.** The offset of anything
but a plane/cylinder/sphere is not representable in the same class, so evaluation is done by
differentiating the normal field (`CSLib::DNNormal`) — expensive, and undefined where the
basis is singular or where the offset distance exceeds a principal radius of curvature (the
offset degenerates/self-intersects there). `Geom_OffsetSurface` caches an "equivalent
surface" (`osculating surface`, `Geom_OsculatingSurface` internally) to handle the
degenerate spots: it holds a `std::unique_ptr<Geom_OsculatingSurface>` and exposes
`UOsculatingSurface`/`VOsculatingSurface`, which substitute a locally-osculating surface where
the basis normal is unusable. Anything consuming offset surfaces at scale converts them to
B-splines first (`GeomConvert`, `BRepOffset`).

## Transformations

`Geom_Transformation` wraps `gp_Trsf` as a `Standard_Transient` so it can be handle-shared.
`Geom_Geometry::Transform()` mutates in place; `Transformed()` copies. Note that transforming
a `Geom_BSplineCurve` transforms every pole — O(n) — whereas transforming a shape usually
only changes a `TopLoc_Location`, which is O(1). That asymmetry is why the topology layer
prefers locations.

## What `Geom` deliberately does *not* have

- No trimming by arbitrary boundaries (that is a `TopoDS_Face`).
- No tolerance.
- No intersection, projection, or extremum methods — those are free-standing algorithm
  packages, so that `Geom` stays a leaf dependency.
- No "is this B-spline really a cylinder?" — that is `GeomConvert`/`ShapeCustom`.
- No ellipsoid, paraboloid or general quadric class — recently added to `GeomEval` instead;
  see `02-modeling-data/06-geom-eval-grid-hash.md`.
