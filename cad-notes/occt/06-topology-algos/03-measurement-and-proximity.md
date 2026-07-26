# Measurement and Proximity — `BRepGProp`, `BRepExtrema`, `BRepBndLib`, `BRepApprox`, `MAT`

The remaining `TKTopAlgo` packages.

---

## `BRepGProp` — mass properties of shapes

Lifts `GProp` (`03-geometry-base/04`) to topology.

```cpp
GProp_GProps aProps;
BRepGProp::LinearProperties (aShape, aProps);   // length, centroid of edges
BRepGProp::SurfaceProperties(aShape, aProps);   // area, centroid, inertia of faces
BRepGProp::VolumeProperties (aShape, aProps);   // volume, centroid, inertia of solids
double aVol  = aProps.Mass();
gp_Pnt aCoG  = aProps.CentreOfMass();
```

### How volume is actually computed

Not by integrating over the interior — by the **divergence theorem**, over the *faces*:

```
V = ∭ dV = ∯ (P · n̂) dS / 3
```

So each face contributes a surface integral, evaluated by Gauss quadrature over its UV
domain, with the face's wires bounding the inner integral. That is exactly what the class
structure encodes:

| Class | Role |
|---|---|
| `BRepGProp_Face` | Adapts a `TopoDS_Face` for integration: `Normal(u,v)`, `Bounds`, `Load`, and the `SIntOrder`/`VIntOrder`/`SUIntSubs`/`SVIntSubs` methods that report **how many Gauss points and subdivisions are needed** for this surface type and degree. |
| `BRepGProp_Domain` | Iterates the face's boundary edges (forward and reversed) — supplies the limits of the inner integral. |
| `BRepGProp_UFunction` | The integrand of the **inner** integral (along `u` for fixed `v`). |
| `BRepGProp_TFunction` | The integrand of the **outer** integral — its value is the result of the inner one. |
| `BRepGProp_Gauss` | The quadrature driver, with both **adaptive** and non-adaptive 2D Gauss integration. |
| `BRepGProp_Cinert`, `Sinert`, `Vinert` | Curve / surface / volume inertia accumulators. |
| `BRepGProp_VinertGK` | Volume by **Gauss–Kronrod** quadrature — adaptive with error estimation, for surfaces where fixed-order Gauss is inaccurate. |
| `BRepGProp_MeshProps`, `BRepGProp_MeshCinert` | Properties from the **triangulation** instead of the exact surface. Much faster, approximate, and the right choice when a mesh already exists. |
| `BRepGProp_EdgeTool` | `BRepAdaptor_Curve` adapter for the `GProp` generics. |

The `Eps` argument on `VolumeProperties(shape, props, eps)` requests a *relative* accuracy and
switches on the adaptive path. Without it you get fixed-order quadrature, which for a
high-degree B-spline face can be meaningfully wrong.

**Sign convention:** the volume is signed by face orientation. A solid whose faces point
inward yields a negative volume — which is precisely how `BRepLib::OrientClosedSolid` detects
and fixes inversion.

---

## `BRepExtrema` — distances, proximity, overlap

### Exact minimum distance

```cpp
BRepExtrema_DistShapeShape aDist(aShape1, aShape2);
if (aDist.IsDone()) {
  double  d  = aDist.Value();
  int     n  = aDist.NbSolution();
  gp_Pnt  p1 = aDist.PointOnShape1(1);
  BRepExtrema_SupportType t = aDist.SupportTypeShape1(1); // IsVertex/IsOnEdge/IsInFace
}
```

Works by exploding both shapes into vertices/edges/faces, pruning pairs by bounding box
(`BRepExtrema_BndBoxTree`-style), then calling the appropriate `Extrema` for each surviving
pair: `BRepExtrema_ExtPC`, `ExtCC`, `ExtPF`, `ExtCF`, `ExtFF` (thin wrappers over
`Extrema_ExtPC`, `ExtCC`, `ExtPS`, `ExtCS`, `ExtSS`). `BRepExtrema_DistanceSS` orchestrates
one pair; `BRepExtrema_SolutionElem` holds a solution.

Cost is the product of sub-shape counts before pruning, so it is slow on large shapes.

### Mesh-based proximity (the `BVH` path)

A separate, much faster family working on **triangulations**:

| Class | Purpose |
|---|---|
| `BRepExtrema_TriangleSet` | A face's triangles as a `BVH_PrimitiveSet`. |
| `BRepExtrema_OverlapTool` | Detect overlapping of two BVH primitive sets. |
| `BRepExtrema_ShapeProximity` | Two modes: (1) find all mesh element pairs closer than a tolerance; (2) compute the **proximity value** — the maximum over one shape of the minimum distance to the other, i.e. a one-sided Hausdorff distance. |
| `BRepExtrema_ProximityDistTool`, `BRepExtrema_ProximityValueTool` | The two computations. `ProximityValueTool` also contains a `NCollection_CellFilter` inspector for coincidence-point search. |
| `BRepExtrema_SelfIntersection` | **Self-intersection detection via tessellation** — overlap of a shape's triangle set with itself, with adjacency filtering (`BRepExtrema_ElementFilter`) so that triangles sharing an edge are not reported. Fast approximate alternative to `BOPAlgo_CheckerSI`. |
| `BRepExtrema_Poly` | Distance between triangulations. |

The trade-off is explicit: exact and slow (`DistShapeShape`) versus tessellation-accurate and
fast (`ShapeProximity`). For collision detection and clearance checking the mesh path is
usually the right one.

---

## `BRepBndLib` — bounding boxes of shapes

```cpp
Bnd_Box aBox;  BRepBndLib::Add(aShape, aBox, /*useTriangulation*/ true);
BRepBndLib::AddOptimal(aShape, aBox, useTriangulation, useShapeTolerance);
Bnd_OBB anObb;  BRepBndLib::AddOBB(aShape, anObb, isTriangulationUsed, isOptimal, isShapeToleranceUsed);
BRepBndLib::AddClose(aShape, aBox);   // no tolerance added
```

- `Add` — fast: uses the triangulation if present, otherwise the poles/analytic bounds of each
  face's surface. **Loose** for B-splines (pole hull) and it adds the shape tolerance.
- `AddOptimal` — tighter, by evaluating rather than using the pole hull. Slower.
- `AddClose` — deliberately excludes the tolerance. Use when you want the geometric extent.
- `AddOBB` — oriented box; see `01-foundation/11`.

Box tightness is not cosmetic: the boolean broad phase (`BOPDS_Iterator`) is driven by these
boxes, and `BRepAlgoAPI::SetUseOBB(true)` exists because AABBs of rotated features generate
huge numbers of false candidate pairs.

---

## `BRepApprox` — approximation over topology

`BRepApprox_Approx`, `BRepApprox_ApproxLine`, `BRepApprox_SurfaceTool`,
`BRepApprox_TheComputeLineOfApprox` … — the `ApproxInt`/`AppDef` machinery instantiated for
`BRepAdaptor` types. Used by the boolean section code to approximate intersection lines
between *faces* (as opposed to surfaces). Little to read here that isn't in
`04-intersection/04`.

---

## `MAT`, `MAT2d`, `BRepMAT2d`, `Bisector` — the medial axis

A self-contained subsystem computing the **medial axis transform** (skeleton) of a 2D region.

- **`Bisector`** — the geometric primitives: `Bisector_BisecAna` (bisector of two analytic
  curves, in closed form), `Bisector_BisecPC` (point/curve), `Bisector_BisecCC`
  (curve/curve, computed), `Bisector_Curve`, `Bisector_Inter`, `Bisector_PolyBis`.
  The bisector of two curves is the locus of points equidistant from both — for two lines a
  line, for a line and a point a parabola, for two circles a conic. `Bisector_BisecAna`
  enumerates these cases.
- **`MAT`** — the abstract medial-axis graph: `MAT_Graph`, `MAT_Bisector`, `MAT_Arc`,
  `MAT_Node`, `MAT_Zone`, `MAT_BasicElt`. Built by a wavefront/propagation algorithm
  (`MAT_Mat`): offset the boundary inward and record where the fronts meet.
- **`MAT2d`** — the 2D instantiation: `MAT2d_Mat2d`, `MAT2d_Circuit` (the boundary as an
  ordered circuit), `MAT2d_Tool2d`, `MAT2d_MapBiscuitOfBisector`.
- **`BRepMAT2d`** — `BRepMAT2d_BisectingLocus` and `BRepMAT2d_Explorer`: build the medial axis
  of a planar face's wires and explore it.

**What it is for in OCCT:** primarily **2D offsetting** (`BRepOffsetAPI_MakeOffset` on planar
wires) and 2D fillets (`ChFi2d`). Offsetting a polygon inward degenerates when the offset
distance exceeds the local inscribed-circle radius, and the medial axis tells you exactly
where and when that happens. It is *not* used by the 3D offset code.
