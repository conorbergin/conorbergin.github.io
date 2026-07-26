# Meshing — the Theory

Turning a B-Rep into triangles. The theory is Delaunay triangulation plus a sampling
criterion; the difficulty is doing it consistently across shared edges.

## What is being approximated

Two errors, and you need to bound both:

- **Chordal (linear) deviation** — the maximum distance between a facet and the true surface.
  Controls how "faceted" a large gentle curve looks.
- **Angular deviation** — the maximum turn between adjacent facet normals, or between
  successive tangents along a curve. Controls how faceted a small tight curve looks.

Bounding only the chordal error under-samples small sharp features (a tiny fillet meets a
0.1 mm deflection with three facets); bounding only the angular error under-samples large flat
regions. Both criteria appear in `IMeshTools_Parameters` (`Deflection`/`Angle`, separately for
boundary and interior) and in `GCPnts_TangentialDeflection` for curves.

A **minimum size** floor (`MinSize`, default `0.1 × Deflection`) is also required, or
refinement near a degeneracy does not terminate.

## Delaunay triangulation

Given points in the plane, the Delaunay triangulation is the one where **no point lies inside
the circumcircle of any triangle**. It maximises the minimum angle over all triangulations,
which is why it is the standard choice: it avoids slivers.

### Watson's incremental algorithm (what `BRepMesh_Delaun` implements)

To insert a point `P`:

1. Find all triangles whose circumcircle contains `P` — the "bad" triangles.
2. Delete them. The union of the deleted triangles is a star-shaped cavity.
3. Connect `P` to every boundary edge of the cavity.

Step 1 is the inner loop, and doing it by scanning all triangles is `O(n)` per insertion,
`O(n²)` overall. OCCT makes it near-`O(1)`: `BRepMesh_CircleTool` stores each triangle's
circumcircle in a **`NCollection_CellFilter` spatial hash keyed by circle centre**, so the
candidates are found by looking in the cells near `P`.

`BRepMesh_Circle` stores a circle in three doubles rather than `gp_Circ2d`'s seven — a
deliberate memory choice, since there is one per triangle.

### Constrained Delaunay

The face's boundary edges **must** appear in the triangulation. A constrained Delaunay
triangulation is Delaunay subject to those edges being present; boundary links may not be
flipped even when the empty-circumcircle criterion says they should.

This is why the class chain has `BRepMesh_ConstrainedBaseMeshAlgo` between the base and the
Delaunay layers.

## Meshing in parameter space, measuring in 3D

The triangulation is computed in the face's **`(u,v)` domain** — it is a 2D problem there,
which is the whole reason B-Rep faces are parametrised. But the *error criteria* are in **3D**.

The mismatch is the central difficulty: equal steps in `(u,v)` do not give equal steps in
space. On a cone, `Δu` at the apex covers almost no distance while the same `Δu` at the base
covers a lot.

OCCT's answer is the **range splitter** family — one per surface type
(`BRepMesh_CylinderRangeSplitter`, `ConeRangeSplitter`, `SphereRangeSplitter`,
`TorusRangeSplitter`, `ExtrusionRangeSplitter`, `NURBSRangeSplitter`) — each of which knows
how to distribute interior nodes in `(u,v)` so that the 3D spacing is roughly uniform. The
NURBS one places nodes at knot lines and refines by curvature.

A metric-tensor formulation (mesh in `(u,v)` under the first fundamental form as a Riemannian
metric) is the general solution used by some meshers; OCCT's per-type splitters are a more
ad hoc but cheaper approximation of the same idea.

## Watertightness — the important structural decision

Two adjacent faces must produce identical points along their shared edge, or the mesh cracks.
OCCT guarantees it by **ordering the pipeline**:

```
1. discretise every EDGE, once      (BRepMesh_EdgeDiscret + GCPnts_TangentialDeflection)
2. triangulate each FACE, forced to use those exact boundary points
3. store the edge's points as INDICES into each face's triangulation
                                     (Poly_PolygonOnTriangulation)
```

Step 3 is the part worth copying: the edge's discretisation is not stored as coordinates that
could drift, but as indices into the faces' node arrays. The shared points are the *same
storage*, so they cannot disagree.

This is why `Poly_PolygonOnTriangulation` exists as a distinct type from `Poly_Polygon3D`.

## The discrete model, and why it is separate

`IMeshData_Model` is a parallel, mesh-oriented view of the shape: ordered wires, outer wire
first, per-edge discretisations with their pcurves, editable, indexed from zero.

`TopoDS` provides none of that cheaply — wire order is implicit, outer-ness is computed, and
there is no place to hang a per-edge discretisation shared across faces. Building the discrete
model once and then processing it is the same move `BOPDS` makes for booleans, and for the
same reason.

It also allows a **healing pass on the discretisation itself** (`BRepMesh_ModelHealer`): a
wire can be geometrically valid and still self-intersect once discretised at the requested
deflection. That is a property of the mesh, not of the shape, and it must be checked and
fixed in the mesh domain.

## Failure modes

| Problem | Cause |
|---|---|
| Cracks between faces | The edge-first invariant broken — usually a face was re-meshed independently, or the edge's polygon-on-triangulation was lost. |
| Runaway refinement | No effective `MinSize`, near a singularity or a distorted parametrisation. |
| Slivers | Boundary constraints forcing thin triangles; short edges relative to `Deflection`. |
| Self-intersecting mesh | The discretised wire self-intersects (see `ModelHealer`), or the surface itself does. |
| Missing small features | Deflection larger than the feature. |
| Nodes exactly on a singularity | Range splitter should avoid it; a normal cannot be computed there. |

## What OCCT's mesher is and is not

It is a **visualisation and geometric-query** mesher: fast, robust, respects deflection, and
produces watertight surface triangulations. It is not an **analysis** mesher — it makes no
guarantees about element quality, aspect ratio or grading, and it produces surface triangles
only, never volume elements. For FEA you export the B-Rep and use a dedicated mesher.

The plugin registry (`BRepMesh_DiscretFactory`, `IMeshTools_MeshAlgoFactory`,
`BRepMesh_DiscretAlgoFactory`) exists precisely so a better mesher can be substituted; the
built-in one registers under the name `"FastDiscret"`, and `BRepMesh_DelabellaMeshAlgoFactory`
is an alternative Delaunay implementation already in the tree.
