# The Adaptor Layer — OCCT's Central Abstraction

`Adaptor2d`, `Adaptor3d` (`TKG2d`/`TKG3d`), `Geom2dAdaptor`, `GeomAdaptor`, `BRepAdaptor`

If you understand only one architectural idea in OCCT beyond the shape triple, make it this
one. **Every geometric algorithm in the kernel is written against `Adaptor3d_Curve` /
`Adaptor3d_Surface`, not against `Geom_Curve` / `Geom_Surface`.**

## The problem it solves

An intersection routine needs to evaluate a curve. That curve might be:

- a `Geom_Curve` (heap, handle, virtual),
- a `Geom_Curve` restricted to a sub-range,
- an *edge of a face* — i.e. a pcurve evaluated on a surface, composed,
- an isoparametric curve of a surface,
- a whole wire treated as one curve,
- a curve with a transformation applied that we don't want to bake in.

Making all of those subclass `Geom_Curve` would be wrong (they aren't persistent geometry) and
would force allocation. So OCCT defines a *second*, non-owning, stack-allocatable interface.

## The interface

```cpp
class Adaptor3d_Curve
{
  virtual double FirstParameter() const;  virtual double LastParameter() const;
  virtual GeomAbs_Shape Continuity() const;
  virtual int    NbIntervals(GeomAbs_Shape S) const;      // <- key
  virtual void   Intervals(NCollection_Array1<double>& T, GeomAbs_Shape S) const;
  virtual Handle(Adaptor3d_Curve) Trim(double f, double l, double tol) const;
  virtual bool   IsClosed() const;  virtual bool IsPeriodic() const;  virtual double Period() const;

  virtual gp_Pnt Value(double U) const;
  virtual void   D0/D1/D2/D3(double U, ...) const;
  virtual gp_Vec DN(double U, int N) const;
  virtual double Resolution(double R3d) const;            // <- key

  virtual GeomAbs_CurveType GetType() const;              // <- key
  virtual gp_Lin  Line()  const;   virtual gp_Circ Circle() const;
  virtual gp_Elips Ellipse() const; ... 
  virtual Handle(Geom_BezierCurve)  Bezier()  const;
  virtual Handle(Geom_BSplineCurve) BSpline() const;
  virtual int Degree() const; virtual bool IsRational() const;
  virtual int NbPoles() const; virtual int NbKnots() const;
};
```

Three members carry the design:

### `GetType()` → `GeomAbs_CurveType` / `GeomAbs_SurfaceType`

**Type dispatch without RTTI.** An algorithm writes

```cpp
switch (theSurf.GetType()) {
  case GeomAbs_Plane:    /* exact analytic path */    break;
  case GeomAbs_Cylinder: /* exact analytic path */    break;
  default:               /* general marching path */  break;
}
```

and then calls `theSurf.Plane()` / `theSurf.Cylinder()` to get the `gp_` object. This is why
plane∩plane is exact and cheap in OCCT while B-spline∩B-spline is a marching algorithm — and
why the *same* intersection entry point handles both. `IntPatch`, `IntTools`, `Extrema`,
`BRepMesh` and `ProjLib` are all organised around this switch.

Critically, the adaptor may report a *better* type than the underlying `Geom` class: a
`GeomAdaptor_Surface` over a `Geom_RectangularTrimmedSurface` over a `Geom_Plane`
reports `GeomAbs_Plane`, unwrapping the trim. So the adaptor is also a **normalising** layer.

### `NbIntervals(continuity)` / `Intervals(...)`

"Split my parameter range into pieces on which I am at least `C1`/`C2`/…". A B-spline reports
its knots of high multiplicity; an `Adaptor3d_CurveOnSurface` reports the union of the
pcurve's discontinuities *and* the surface's; a composite curve reports its edge boundaries.

Every algorithm that requires smoothness (approximation, marching, offsetting, meshing) begins
by asking for intervals and then processing each one separately. **This is how OCCT handles
C0 input without every algorithm containing special cases.**

### `Resolution(R3d)`

The 3D-tolerance → parametric-tolerance conversion of `01-foundation/03`. Type-specific and
essential for correct tolerance handling.

## The implementations

| Class | Adapts |
|---|---|
| `GeomAdaptor_Curve` | `Geom_Curve` (+ optional sub-range). Caches the B-spline span for fast repeated evaluation. |
| `GeomAdaptor_Surface` | `Geom_Surface` (+ optional UV box). |
| `GeomAdaptor_SurfaceOfRevolution`, `GeomAdaptor_SurfaceOfLinearExtrusion` | Swept surfaces built from an *adaptor* basis curve rather than a `Geom_Curve` — so you can revolve an edge without materialising a `Geom_Curve`. |
| `GeomAdaptor_TransformedCurve` / `_TransformedSurface` | Applies a `gp_Trsf` on the fly. Avoids copying poles just to place geometry. |
| `Geom2dAdaptor_Curve` | `Geom2d_Curve`. |
| `Adaptor3d_CurveOnSurface` | **A pcurve + a surface, presented as a 3D curve.** `C(t) = S(Cuv(t))`. This is how an edge-of-a-face becomes evaluable in 3D. Its `Intervals` correctly merge the pcurve's and the surface's discontinuities (with help from `Adaptor3d_InterFunc`, which locates where the pcurve crosses the surface's own knot lines). |
| `Adaptor3d_IsoCurve` | A U- or V-isoparametric curve of a surface, as a curve. |
| `Adaptor2d_Line2d` | A straight line in parameter space — used by `Adaptor3d_TopolTool` to trim/probe a surface. |
| `Adaptor2d_OffsetCurve` | Algorithmic 2D offset. |
| `BRepAdaptor_Curve` | **An `TopoDS_Edge`.** Uses the 3D curve if present, else falls back to a pcurve + surface. Applies the edge's location. |
| `BRepAdaptor_Curve2d` | An edge **on a given face**, as a 2D curve. |
| `BRepAdaptor_Surface` | A `TopoDS_Face`: its surface, restricted to the face's UV bounds, with the location applied. |
| `BRepAdaptor_CompCurve` | **A whole `TopoDS_Wire` as one 3D curve**, with a global parametrisation across edges. Only C0 in general — the header warns about it. Used by sweeping (`BRepOffsetAPI_MakePipeShell`) to treat a spine wire as a single curve. |

Note the ownership rule: **adaptors do not own their geometry** and are usually stack objects.
`Handle(Adaptor3d_Curve)` exists (they derive from `Standard_Transient` since 7.6) for cases
where an algorithm must keep one, notably `Trim()`, which returns a new handle-managed adaptor.

## `Adaptor3d_TopolTool` — the classification companion

An intersection or extremum routine on a *surface* needs to know whether a computed `(u,v)`
is actually inside the face, and it needs a set of starting points on the boundary. That is
what `Adaptor3d_TopolTool` supplies:

- `Initialize(surface)`, `Init()`/`More()`/`Value()`/`Next()` over **boundary arcs**
  (as `Adaptor2d_Curve2d`),
- `Classify(gp_Pnt2d, tol)` → `TopAbs_State`,
- `SamplePnts` / `NbSamplesU` / `NbSamplesV` / `UParameters` / `VParameters` — the sampling
  grid used to seed marching,
- `IsThePointOn`, `Edge`, `Vertex` navigation.

The *default* implementation just uses the surface's `Umin/Umax/Vmin/Vmax` rectangle.
**`BRepTopAdaptor_TopolTool` overrides it with the real face boundary** (delegating
classification to `BRepTopAdaptor_FClass2d`, which builds a `CSLib_Class2d` polygon per wire).

That substitution is the whole trick by which the *same* intersection engine works both on
raw unbounded surfaces (`GeomInt`, `GeomAPI_IntSS`) and on trimmed faces (`IntTools`, BOP).
When you read `IntPatch_Intersection::Perform(S1, D1, S2, D2, ...)`, `D1`/`D2` are
`Handle(Adaptor3d_TopolTool)` — the domains.

## Practical consequences

- To call any OCCT geometric algorithm on your own geometry, implement `Adaptor3d_Curve`
  or `Adaptor3d_Surface`. That is the extension point. `HelixGeom_HelixCurve` is a compact
  worked example.
- `Adaptor3d_HSurfaceTool` / `Adaptor3d_HVertex` are the *static-function* wrappers used by
  the `.gxx` generic templates — when a template needs `TheSurfaceTool::Value(S, u, v)`,
  this is what gets substituted.
- Constructing a `BRepAdaptor_Surface` per point in a loop is a real cost (it copies bounds,
  computes the type, may build caches). Hoist it.
