# `BRep` — Binding Geometry to Topology

`src/ModelingData/TKBRep/BRep/`

`TopoDS` gives you a combinatorial tree with no geometry. `BRep` subclasses the three leaf
`TShape`s and attaches geometry — **and, crucially, attaches it as a *list of alternative
representations*, not a single one.** Understanding that list is understanding OCCT.

## `BRep_TVertex`

```
gp_Pnt                                        myPnt
double                                        myTolerance
NCollection_List<Handle(BRep_PointRepresentation)>  myPoints
```

The 3D point is a *nominal* location; the tolerance is the radius of the sphere in which the
"real" vertex lies. `myPoints` records, for each curve/surface the vertex sits on, **the
parameter at which it sits**:

| Representation | Stores |
|---|---|
| `BRep_PointOnCurve` | parameter on a `Geom_Curve` |
| `BRep_PointOnCurveOnSurface` | parameter on a `Geom2d_Curve` + its `Geom_Surface` |
| `BRep_PointOnSurface` | `(u,v)` on a `Geom_Surface` |

Why store parameters instead of recomputing: projecting a point back onto a curve is an
iterative solve with a tolerance, and doing it repeatedly gives slightly different answers.
Storing it makes the association exact and stable. `BRep_Tool::Parameter(V, E)` reads it.

## `BRep_TEdge`

```
double                                          myTolerance
int                                             myFlags       // SameParameter, SameRange, Degenerated
NCollection_List<Handle(BRep_CurveRepresentation)>  myCurves
```

**The representation list is the heart of the data model.** An edge may simultaneously carry:

| Class | Represents |
|---|---|
| `BRep_Curve3D` | A `Geom_Curve` in 3D + a `TopLoc_Location`. There is usually one; there may be **none** (an edge with only pcurves — legal, e.g. on a plane after some operations). |
| `BRep_CurveOnSurface` | A `Geom2d_Curve` **pcurve** + the `Geom_Surface` it lives on + location. One per adjacent face's surface. |
| `BRep_CurveOnClosedSurface` | **Two** pcurves on the *same* surface — this is a **seam edge** on a closed (periodic) surface. E.g. the seam of a cylinder has a pcurve at `u=0` and another at `u=2π`. Also stores the continuity between the two sides. |
| `BRep_CurveOn2Surfaces` | No curve at all — just a continuity declaration (`GeomAbs_Shape`) between two surfaces. Used to record that two faces meet smoothly. |
| `BRep_Polygon3D` | A `Poly_Polygon3D` discretisation. |
| `BRep_PolygonOnSurface` / `BRep_PolygonOnClosedSurface` | 2D polyline(s) in the surface's parameter space. |
| `BRep_PolygonOnTriangulation` / `BRep_PolygonOnClosedTriangulation` | `Poly_PolygonOnTriangulation` — node indices into a face's triangulation. **This is the watertight-mesh mechanism.** |

`BRep_GCurve` is the base for the geometric ones and holds the **parameter range**
(`First`, `Last`) — so the range belongs to the *representation*, not to the edge, which is
why `SameRange` is a flag that can be false.

### The three flags

- **`SameParameter`** — for every `t`, `C3d(t)` and `S(Cuv(t))` agree within the edge's
  tolerance, *for all representations*. Almost every algorithm assumes it. Restored by
  `BRepLib::SameParameter` (which fixes it by raising tolerance or reapproximating pcurves).
- **`SameRange`** — all representations share `[first, last]`. `BRepLib::SameRange` fixes it
  by reparametrising pcurves.
- **`Degenerated`** — the 3D curve collapses to a point (cone apex, sphere pole), but the
  pcurve is a genuine non-degenerate curve in UV. **A degenerated edge has no 3D curve** and
  `BRep_Tool::Curve` returns null. Code that doesn't check this crashes on spheres.

### Why a list and not a single curve

Because a face's boundary must be described *in the face's own parameter space* to be usable
(classification, meshing, trimming are all 2D problems), while the edge shared between two
faces must also have one common 3D identity. Storing both, plus the `SameParameter`
guarantee tying them together, is OCCT's answer. The cost is that the representations can
drift out of agreement — which is what the whole `ShapeFix` stack exists to repair.

## `BRep_TFace`

```
NCollection_List<Handle(Poly_Triangulation)> myTriangulations
Handle(Poly_Triangulation)                   myActiveTriangulation
Handle(Geom_Surface)                         mySurface
TopLoc_Location                              myLocation
double                                       myTolerance
bool                                         myNaturalRestriction
```

- One surface, one location. Simple, compared to edges.
- **`myNaturalRestriction`** — true when the face is bounded exactly by the surface's own
  parametric bounds, so the wires are redundant. Meshing and classification can skip the
  2D boundary work entirely. Set for e.g. a full sphere or a full torus.
- **Multiple triangulations** with one "active" — recent capability, tagged by
  `Poly_MeshPurpose` (presentation vs calculation). `BRep_Tool::Triangulation(F, loc, purpose)`.
- Note the surface is stored **without** the location applied. Every consumer must apply it.

## `BRep_Tool` — the read API

Static accessors; the front door for all of the above.

```cpp
const Handle(Geom_Surface)& S = BRep_Tool::Surface(F, L);   // no copy, YOU apply L
Handle(Geom_Surface)        S = BRep_Tool::Surface(F);      // copies + applies L
const Handle(Geom_Curve)&   C = BRep_Tool::Curve(E, L, f, l);
Handle(Geom2d_Curve)       PC = BRep_Tool::CurveOnSurface(E, F, f, l);
gp_Pnt                      P = BRep_Tool::Pnt(V);
double                    tol = BRep_Tool::Tolerance(E);
bool                       dg = BRep_Tool::Degenerated(E);
bool                       sp = BRep_Tool::SameParameter(E);
```

Key members: `Surface`, `Triangulation`, `Triangulations`, `Curve`, `CurveOnSurface`,
`CurveOnPlane`, `Polygon3D`, `PolygonOnSurface`, `PolygonOnTriangulation`, `Pnt`, `Parameter`,
`Parameters`, `Range`, `Tolerance`, `MaxTolerance`, `IsClosed`, `Degenerated`,
`SameParameter`, `SameRange`, `HasContinuity`/`Continuity`.

Two traps worth repeating:

1. `BRep_Tool::Surface(F)` (one arg) **returns a transformed copy**. Calling it in a loop over
   a million points is a pathological but common performance bug. Use the two-arg form, or an
   adaptor.
2. `BRep_Tool::CurveOnSurface(E, F, ...)` searches the representation list for a pcurve on
   `F`'s surface **and** `F`'s location. If the face was moved after the pcurve was built,
   the lookup fails and returns null.

## `BRep_Builder` — the write API

Extends `TopoDS_Builder`. Everything that mutates the representation lists:

`MakeVertex(V, P, tol)`, `UpdateVertex(V, P, tol)`, `UpdateVertex(V, par, E, tol)`,
`UpdateVertex(V, u, v, F, tol)`, `MakeEdge(E)`, `UpdateEdge(E, C3d, tol)`,
`UpdateEdge(E, pcurve, F, tol)`, `UpdateEdge(E, pc1, pc2, F, tol)` (seam),
`UpdateEdge(E, poly)`, `Range(E, f, l)`, `SameParameter(E, b)`, `SameRange(E, b)`,
`Degenerated(E, b)`, `Continuity(E, F1, F2, C)`, `MakeFace(F, S, tol)`,
`UpdateFace(F, tol)`, `UpdateFace(F, triangulation)`, `NaturalRestriction(F, b)`,
`Transfert(Efrom, Eto)` (copy representations across).

Note `UpdateXxx` methods generally take the **max** of the current and given tolerance —
tolerances only grow. `BRep_Builder` never shrinks one; that's `ShapeFix_ShapeTolerance`'s
job (and it does so unsafely by design).

## Reading the `.brep` format as a spec

`dox/specification/brep_format.md` documents the ASCII serialisation, and because it is a
1:1 dump of the structures above, it is the most concise complete statement of the data model
that exists. `BRepTools::Write`/`Read` and `BinTools` (binary equivalent) implement it via
`TopTools_ShapeSet` / `BRepTools_ShapeSet`.
