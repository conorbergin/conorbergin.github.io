# Consuming Triangulations

What the mesher produces, how it is stored, and the traps in reading it. Short, but every one
of these traps is one people hit.

## Where the mesh lives

Triangulations are stored **on the faces**, inside `BRep_TFace`:

```cpp
NCollection_List<Handle(Poly_Triangulation)> myTriangulations;
Handle(Poly_Triangulation)                   myActiveTriangulation;
```

A face may carry **several** triangulations, tagged by `Poly_MeshPurpose`
(`Calculation`, `Presentation`, `Active`, `AnyFallback`, …) — so a coarse display mesh and a
fine analysis mesh can coexist. `myActiveTriangulation` is the default.

```cpp
TopLoc_Location aLoc;
const Handle(Poly_Triangulation)& aTri = BRep_Tool::Triangulation(aFace, aLoc);
// or, choosing:
BRep_Tool::Triangulation(aFace, aLoc, Poly_MeshPurpose_Presentation);
const auto& aList = BRep_Tool::Triangulations(aFace, aLoc);
```

## Trap 1 — the location

**The nodes are in the face's local coordinate system.** The `TopLoc_Location` returned by
`BRep_Tool::Triangulation` must be applied:

```cpp
const gp_Trsf& aTrsf = aLoc.Transformation();
for (int i = 1; i <= aTri->NbNodes(); ++i) {
  gp_Pnt aP = aTri->Node(i);
  if (!aLoc.IsIdentity()) aP.Transform(aTrsf);
  ...
}
```

Skipping this works perfectly on a single part built at the origin and fails on every
assembly. It is the most common triangulation bug by a wide margin.

## Trap 2 — face orientation

`Poly_Triangle`'s node order gives a normal by the right-hand rule, **relative to the
surface**, not to the solid. If the face is `TopAbs_REVERSED`, the outward normal is the
negation:

```cpp
int n1, n2, n3;
aTri->Triangle(i).Get(n1, n2, n3);
if (aFace.Orientation() == TopAbs_REVERSED) std::swap(n2, n3);
```

Forgetting this gives a mesh that renders black in half its faces and that fails
inside/outside tests in any downstream consumer.

## Trap 3 — normals may be absent

`Poly_Triangulation::HasNormals()` / `HasUVNodes()`. Normals are optional and are only
computed if requested. `BRepLib_ToolTriangulatedShape::ComputeNormals(face, tri)` fills them
in from the surface (better than averaging facet normals, since the exact surface is
available).

`HasUVNodes()` gives you each node's `(u,v)` on the face's surface — needed for texturing, for
re-evaluating the exact surface at a mesh node, and for any hybrid exact/discrete algorithm.

## Trap 4 — edges are not implicit

An edge's discretisation is **not** derivable by walking triangle boundaries. It is stored
explicitly, as indices into the face's triangulation:

```cpp
Handle(Poly_PolygonOnTriangulation) aPoly =
    BRep_Tool::PolygonOnTriangulation(anEdge, aTri, aLoc);
for (int i = 1; i <= aPoly->NbNodes(); ++i) {
  int aNodeIdx = aPoly->Node(i);        // index into aTri
  gp_Pnt aP = aTri->Node(aNodeIdx);
}
```

**This index-based storage is the watertightness mechanism** (`12-theory/10`): the two faces
adjacent to an edge reference the same 3D positions because the mesher forced their boundary
nodes to coincide, and the polygon records which nodes those are. If you rebuild an edge's
polyline by sampling the curve instead, you break the guarantee.

Seam edges and edges on closed surfaces have **two** polygons — the same two-representations
pattern as pcurves (`02-modeling-data/11`).

## Producing a single merged mesh

Per-face triangulations have duplicated nodes along every shared edge. To get one mesh:

`Poly_MergeNodesTool` merges coincident nodes **while splitting them across sharp edges**, so
smooth regions get shared nodes (and hence smooth shading) and creases stay faceted. That
split behaviour is the whole point — a naive coordinate-based merge gives you a smooth-shaded
cube.

## Memory

`Poly_ArrayOfNodes` / `Poly_ArrayOfUVNodes` are `NCollection_AliasedArray`-backed and can
store **single or double precision**, chosen at construction. For visualisation meshes this
halves memory. `Poly_Triangulation` also stores the `Deflection()` it was built to and a
`Poly_TriangulationParameters` record of what was requested.

## Keeping meshes out of your files

`BRepTools::Clean(shape)` removes triangulations and polygons. Do this before writing a
`.brep` unless you deliberately want them — they dominate file size, and they are cheap to
regenerate.

`BRepTools::Triangulation(shape, defl)` asks whether an adequate mesh already exists;
`BRepMesh_IncrementalMesh` uses this to avoid re-meshing.

## Re-meshing and quality

`BRepMesh_IncrementalMesh` reuses existing triangulations that already meet the requested
deflection. `IMeshTools_Parameters::AllowQualityDecrease` controls whether a *coarser* request
is allowed to replace a finer existing mesh — off by default, which surprises people who
request a coarse mesh and get the fine one back.

## Going the other way: mesh → B-Rep

`BRepBuilderAPI_MakeShapeOnMesh` builds a shape with one face per facet, sharing edges by
construction but with **no** same-domain merging — so a triangulated plane becomes thousands
of triangular faces, not one. Follow with `ShapeUpgrade_UnifySameDomain` if you want them
merged. This is a reasonable route from STL to B-Rep for faceted parts, and a poor one for
anything organically shaped.
