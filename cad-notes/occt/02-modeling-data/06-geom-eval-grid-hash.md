# `GeomEval`, `GeomGridEval`, `GeomHash` (and 2D twins)

`src/ModelingData/TKG3d/{GeomEval,GeomGridEval,GeomHash}/`,
`src/ModelingData/TKG2d/{Geom2dEval,Geom2dGridEval,Geom2dHash}/`

Three recently-added packages, orthogonal to each other, all carved out of `Geom`. None of
them existed in OCCT 7.x.

---

## `GeomEval` — exact analytic forms `Geom` has no class for

`Geom` has plane/cylinder/cone/sphere/torus and nothing else analytic. But STEP (and CAD in
general) names surfaces `Geom` cannot express exactly:

| `GeomEval` class | Surface |
|---|---|
| `GeomEval_EllipsoidSurface` | Ellipsoid (three distinct semi-axes) |
| `GeomEval_ParaboloidSurface` | Elliptic paraboloid |
| `GeomEval_HyperboloidSurface` | Hyperboloid |
| `GeomEval_HypParaboloidSurface` | Hyperbolic paraboloid (saddle) |
| `GeomEval_CircularHelicoidSurface` | Helicoid |
| `GeomEval_TBezierSurface`, `GeomEval_AHTBezierSurface` | Bezier variants with alternative parametrisations |
| `GeomEval_CircularHelixCurve` | Helix |
| `GeomEval_SineWaveCurve` | Sine wave |
| `GeomEval_TBezierCurve`, `GeomEval_AHTBezierCurve` | curve counterparts |

Previously these were approximated into B-splines on import, losing exactness and inflating
the model. Now they can be kept as exact evaluators.

### The descriptor mechanism

`GeomEval_RepCurveDesc` / `GeomEval_RepSurfaceDesc` are the glue:

```cpp
namespace GeomEval_RepCurveDesc {
  struct Map1d {                       // affine parameter map: uRep = Scale*u + Offset
    double Scale = 1.0, Offset = 0.0;
    bool IsIdentity() const;  bool IsValid() const;  double Map(double u) const;
  };
  struct Domain1d { double First, Last; bool Contains(double u) const; };
  class Base : public Standard_Transient { /* representation handle + Kind tag */ };
}
```

So a `Geom_*` object can hold a *representation descriptor*: "I am really an ellipsoid, with
this parameter remapping, over this domain". Evaluation dispatches through a `Kind` tag
(switch, not virtual+RTTI). `GeomEval_RepUtils.pxx` holds the shared implementation.

The affine `Map1d`/`Map2d` matters because the exact surface's natural parametrisation rarely
matches the one the file or the neighbouring geometry expects; the map absorbs that
difference without reparametrising the geometry.

---

## `GeomGridEval` — batched evaluation over parameter grids

```cpp
namespace GeomGridEval {
  using CurveD1 = Geom_Curve::ResD1;   using SurfD1 = Geom_Surface::ResD1;   // etc.

  template <typename Evaluator>
  NCollection_Array2<gp_Pnt> EvaluateGridHelper(
      const NCollection_Array1<double>& theUParams,
      const NCollection_Array1<double>& theVParams,
      Evaluator theEval);
}
```

Plus a specialised class per concrete geometry type: `GeomGridEval_Line`, `_Circle`,
`_Ellipse`, `_Hyperbola`, `_BezierCurve`, `_BSplineCurve`, `_OffsetCurve`, `_OtherCurve`,
`_Cylinder`, `_Cone`, `_BezierSurface`, `_BSplineSurface`, `_OffsetSurface`, `_OtherSurface`, …

**Why:** evaluating a B-spline surface at `n×m` grid points via `Geom_Surface::Value` costs
`n·m` virtual calls plus `n·m` binary searches for the knot span plus `n·m` basis-function
evaluations. If the parameters are sorted (they are — it is a grid), you can:

- locate spans incrementally instead of by bisection,
- hoist the basis functions in U out of the V loop,
- avoid the virtual call entirely by dispatching once on the concrete type.

The consumers are **meshing** (`BRepMesh` samples a face on a grid), tessellation, and
anything building an approximation from sampled data. This is a pure performance package —
it changes no semantics.

---

## `GeomHash` — tolerance-aware geometry hashing and equality

```cpp
struct GeomHash_CurveHasher {
  double CompTolerance;   // used by the equality predicate
  double HashTolerance;   // quantisation used to build the hash

  GeomHash_CurveHasher(double theCompTolerance = Precision::Angular(),
                       double theHashTolerance = Precision::Confusion());

  std::size_t operator()(const occ::handle<Geom_Curve>&) const noexcept;
  bool        operator()(const occ::handle<Geom_Curve>&,
                         const occ::handle<Geom_Curve>&) const noexcept;
};
```

`GeomHash_CurveHasher` / `SurfaceHasher` dispatch by RTTI to a per-type `.pxx` hasher:
`LineHasher`, `CircleHasher`, `EllipseHasher`, `PlaneHasher`, `CylindricalSurfaceHasher`,
`BSplineCurveHasher`, `OffsetSurfaceHasher`, `SurfaceOfRevolutionHasher`,
`RectangularTrimmedSurfaceHasher`, … plus `PointHasher`, `DirectionHasher`, `VectorHasher`,
`AxisPlacement`, and the discrete ones `Polygon2DHasher`, `Polygon3DHasher`,
`PolygonOnTriHasher`, `TriangulationHasher`.

**Purpose: geometry deduplication.** Its main consumer is `BRepGraph_Deduplicate` — after
importing an assembly, thousands of faces may carry structurally identical but separately
allocated surfaces, and collapsing them is a large memory win.

### The two-tolerance design, and why it is subtle

A hash function must be *consistent* with its equality predicate: `a == b ⇒ hash(a) == hash(b)`.
But tolerance-based equality is **not transitive** — `a ≈ b` and `b ≈ c` does not give `a ≈ c`.
So exact consistency is unachievable in general. The two-tolerance split is the pragmatic
compromise: quantise coarsely enough (`HashTolerance`) that near-equal objects usually land in
the same bucket, and compare with `CompTolerance` inside the bucket. Objects straddling a
quantisation boundary are missed — deduplication is therefore *best-effort*, never a
correctness guarantee. Do not build an algorithm that depends on it being complete.

Note the defaults: angular tolerance for comparison (directions dominate the identity of
analytic geometry) and confusion for hashing.
