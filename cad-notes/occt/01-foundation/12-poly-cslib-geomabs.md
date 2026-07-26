# `Poly`, `CSLib`, `GeomAbs`

Three small `TKMath` packages that are referenced constantly.

---

## `Poly` — discrete geometry containers

**Containers, not algorithms.** Mesh *generation* is `BRepMesh` (`TKMesh`); `Poly` just holds
the results and provides adjacency navigation. These types are what every downstream consumer
(visualization, STL export, `BRepExtrema` proximity, collision) actually reads.

| Class | Contents |
|---|---|
| `Poly_Triangulation` | Nodes (`gp_Pnt`), triangles (`Poly_Triangle` = 3 one-based node indices), optionally UV nodes (`gp_Pnt2d`, parametric coordinates on the face's surface) and per-node normals. Carries the `Deflection` it was built to. |
| `Poly_Triangle` | Three indices into the triangulation, ordered to give the outward normal by the right-hand rule. |
| `Poly_Polygon3D` | Polyline in 3D, optionally with the parameters on the curve it approximates. |
| `Poly_Polygon2D` | Polyline in 2D — a curve in a surface's parametric space. |
| `Poly_PolygonOnTriangulation` | **A polyline expressed as node indices into a `Poly_Triangulation`.** This is how an edge's discretisation is guaranteed to use *exactly* the same points as the adjacent faces' triangulations, which is what makes the mesh watertight. |
| `Poly_ArrayOfNodes`, `Poly_ArrayOfUVNodes` | `NCollection_AliasedArray`-backed arrays that can store single- or double-precision nodes, chosen at construction. Halves memory for visualization meshes. |
| `Poly_TriangulationParameters` | The deflection/angle/min-size the mesh was requested with. |
| `Poly_MeshPurpose` | Enum tagging *why* a triangulation exists (`Calculation`, `Presentation`, `active`, …). A face can now carry **several** triangulations — `BRep_Tool::Triangulations(face, loc)` returns a list — so a coarse presentation mesh and a fine analysis mesh can coexist. |

### Navigation and processing

- **`Poly_Connect`** — builds the adjacency data: for a node, the triangles touching it; for a
  triangle, its three neighbours. This is the half-edge-ish structure that everything
  traversing a mesh needs. Built lazily on construction from a `Poly_Triangulation`.
- **`Poly_CoherentTriangulation`** + `Poly_CoherentTriangle`, `Poly_CoherentNode`,
  `Poly_CoherentLink`, `Poly_CoherentTriPtr` — an *editable* mesh with explicit links,
  supporting refinement and removal. Heavier; used where the mesh must be modified rather
  than just read.
- **`Poly_MergeNodesTool`** — merges coincident nodes while **splitting nodes across sharp
  edges** (so that normals stay faceted where they should be). This is the tool that turns
  per-face triangulations into a single presentation mesh.
- **`Poly_MakeLoops`** (`Poly_MakeLoops2D`/`3D`) — given a set of links with orientation,
  extract closed loops. Used by section/contour extraction.

### The watertightness mechanism, stated plainly

An edge shared by faces F1 and F2 gets **one** `Poly_PolygonOnTriangulation` per face, but the
two must produce identical 3D points. OCCT achieves this by discretising the *edge* first
(`BRepMesh_EdgeDiscret`) and then forcing both faces' triangulations to include those exact
nodes on their boundary. If you ever see cracks in an OCCT tessellation, this invariant broke.

---

## `CSLib` — curve-and-surface local analysis

Small but load-bearing.

- **`CSLib::Normal(...)`** — compute the surface normal from derivatives, *including the
  degenerate case*. Overloads take `D1U, D1V` (ordinary), or higher derivatives plus
  tolerances for when `D1U × D1V ≈ 0`. Reports a `CSLib_NormalStatus`
  (`Defined`, `Singular`, `D1NIsNull`, `InfinityOfSolutions`, …) and a
  `CSLib_DerivativeStatus`.

  At a cone apex or sphere pole the normal has a *limit* that depends on the direction of
  approach; `CSLib` computes it by finding the root of a polynomial in the approach direction
  (`CSLib_NormalPolyDef` + `math_FunctionRoots`). Every algorithm that needs a normal near a
  singularity funnels through here.

- `CSLib::DNNUV`, `DNNormal` — derivatives of the normal field, needed for curvature and for
  offset surfaces.
- **`CSLib_Class2d`** — 2D point-in-polygon classification (`TopAbs_State`), with tolerance.
  This is the primitive underneath face classification: "is this (u,v) inside the wire?"
  Used by `BRepTopAdaptor_FClass2d` and hence by every boolean and every meshing pass.

---

## `GeomAbs` — the shared vocabulary enums

No classes, just enums, but they are the *lingua franca* of the adaptor layer.

| Enum | Values | Where used |
|---|---|---|
| `GeomAbs_CurveType` | `Line, Circle, Ellipse, Hyperbola, Parabola, BezierCurve, BSplineCurve, OffsetCurve, OtherCurve` | `Adaptor3d_Curve::GetType()`. **Fast type dispatch without RTTI.** |
| `GeomAbs_SurfaceType` | `Plane, Cylinder, Cone, Sphere, Torus, BezierSurface, BSplineSurface, SurfaceOfRevolution, SurfaceOfExtrusion, OffsetSurface, OtherSurface` | `Adaptor3d_Surface::GetType()` |
| `GeomAbs_Shape` | `C0, G1, C1, G2, C2, C3, CN` | Continuity, everywhere. Note **G** (geometric: tangent/curvature direction continuous) vs **C** (parametric: derivative continuous) — a curve can be G1 but not C1 if the speed jumps. |
| `GeomAbs_JoinType` | `Arc, Tangent, Intersection` | Offset corner filling (`BRepOffsetAPI_MakeOffset`, `BRepOffset`). |
| `GeomAbs_IsoType` | `IsoU, IsoV, NoneIso` | Iso-curve extraction, HLR. |
| `GeomAbs_BSplKnotDistribution` | `NonUniform, Uniform, QuasiUniform, PiecewiseBezier` | Fast-path selection in evaluation. |

The `GetType()`-returns-an-enum pattern is the reason adaptors exist: an intersection routine
can `switch` on `(type1, type2)` and dispatch to an exact analytic method for
`(Plane, Cylinder)` while falling back to marching for `(BSpline, BSpline)` — with no
`dynamic_cast` in the hot path. See `02-modeling-data/adaptors.md`.
