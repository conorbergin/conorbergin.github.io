# Meshing — `IMeshData`, `IMeshTools`, `BRepMesh`, `BRepMeshData`

`src/ModelingAlgorithms/TKMesh/`. Also `dox/user_guides/mesh/`.

Tessellation of a B-Rep into `Poly_Triangulation`s. The 7.4-era rewrite left this as one of
the better-structured parts of OCCT: it is **interface-driven and pluggable**, unusually for
this codebase.

## The layering

```
IMeshData     — interfaces for the DISCRETE MODEL (what is being meshed)
IMeshTools    — interfaces for the ALGORITHMS   (who does the meshing)
BRepMeshData  — concrete discrete model over TopoDS
BRepMesh      — concrete algorithms
```

Anything in `IMesh*` is an interface you may implement; anything in `BRepMesh*` is the
default implementation.

## The discrete model — `IMeshData`

A parallel, mesh-oriented view of the shape, built once and then processed:

| Interface | Represents |
|---|---|
| `IMeshData_Model` | The whole shape. |
| `IMeshData_Face` | A face: one or several wires, **first wire is always the outer one** (unlike `TopoDS`, where outer-ness is computed). |
| `IMeshData_Wire` | An **ordered** set of edges. |
| `IMeshData_Edge` | An edge, its discretisation, and its pcurves. |
| `IMeshData_Curve` | The discretised 3D curve — points + parameters, **indexed from zero**. |
| `IMeshData_PCurve` | The discretised pcurve on one associated face. |
| `IMeshData_ParametersList` | List of parameters on a curve. |
| `IMeshData_TessellatedShape` | Shape + its deflection. |
| `IMeshData_StatusOwner` | Status bits (`IMeshData_Status`: `Reused`, `Outdated`, `SelfIntersectingWire`, `Failure`, `ReMesh`, `UnorientedWire`, `TooFewPoints`, `Fitted`, `OpenWire`). |

`BRepMeshData_*` (`Model`, `Face`, `Wire`, `Edge`, `Curve`, `PCurve`) are the concrete
implementations, allocator-aware.

**Why a separate model:** the mesher needs an *editable, ordered, indexed* structure with
per-edge discretisations shared between adjacent faces. `TopoDS` gives none of that cheaply.
Building the discrete model once and then working in it is the same move `BOPDS` makes for
booleans.

## The pipeline — `IMeshTools_MeshBuilder`

```
1. ModelBuilder      BRepMesh_ModelBuilder        build the discrete model from the shape
                     IMeshTools_ShapeExplorer     (find faces and free edges)
2. EdgeDiscret       BRepMesh_EdgeDiscret         tessellate every EDGE, once
3. ModelHealer       BRepMesh_ModelHealer         check/repair wire consistency
4. PreProcess        BRepMesh_ModelPreProcessor   
5. FaceDiscret       BRepMesh_FaceDiscret         triangulate each FACE (parallelisable)
6. PostProcess       BRepMesh_ModelPostProcessor  store polygons-on-triangulation on edges
```

Each step is an `IMeshTools_ModelAlgo`; `IMeshTools_Context` (default:
`BRepMesh_Context`) holds the model and the tool instances, and is the plug-in point for
replacing any stage.

### Step 2 is the important one

**Edges are discretised first, and exactly once**, by `BRepMesh_EdgeDiscret` using
`BRepMesh_CurveTessellator` (which wraps `GCPnts_TangentialDeflection` — see
`03-geometry-base/04`). The resulting points are then *shared* by every adjacent face's
triangulation.

That is the entire mechanism by which OCCT produces **watertight** meshes: two faces meeting
at an edge use the identical boundary points, so no crack can open. The final
`Poly_PolygonOnTriangulation` stored on the edge (step 6) records those points as **indices**
into each face's triangulation, preserving the guarantee.

`BRepMesh_EdgeTessellationExtractor` reuses an existing polygon if the edge is already
tessellated finely enough — which is what makes `BRepMesh_IncrementalMesh` incremental.

### Step 3, the healer

`BRepMesh_ModelHealer` checks wire consistency in the *discrete* model: are the discretised
wires closed, correctly oriented, non-self-intersecting in UV? `BRepMesh_FaceChecker`
explodes wires into segment sets and tests for self-intersection.

This is separate from `ShapeFix` because the question is about the *discretisation*, not the
exact geometry: a wire can be geometrically fine and still self-intersect once discretised at
the requested deflection.

## Face triangulation — the algorithm hierarchy

`IMeshTools_MeshAlgoFactory` produces a mesher **per face, chosen by surface type**.
`BRepMesh_MeshAlgoFactory` is the default; `BRepMesh_DelabellaMeshAlgoFactory` selects the
Delabella-based implementations.

The algorithm is assembled from layers (each class in the chain adds one behaviour):

```
BRepMesh_BaseMeshAlgo                  common setup
 └ BRepMesh_ConstrainedBaseMeshAlgo    boundary constraints
    └ BRepMesh_DelaunayBaseMeshAlgo    Delaunay core
       └ BRepMesh_DelaunayNodeInsertionMeshAlgo      add interior nodes
          └ BRepMesh_DelaunayDeflectionControlMeshAlgo   refine until deflection met
 └ BRepMesh_CustomBaseMeshAlgo / BRepMesh_CustomDelaunayBaseMeshAlgo
 └ BRepMesh_DelabellaBaseMeshAlgo      alternative Delaunay implementation
 └ BRepMesh_SweepLineMeshAlgo (where present)
```

### Range splitters — the surface-type specialisation

Where do the **interior** nodes go? A `BRepMesh_DefaultRangeSplitter` computes the face's UV
range and produces a grid, but a uniform UV grid is wrong for most surfaces: on a cone, equal
UV steps give wildly unequal 3D spacing.

So there is one per surface type:

`BRepMesh_CylinderRangeSplitter`, `BRepMesh_ConeRangeSplitter`,
`BRepMesh_SphereRangeSplitter`, `BRepMesh_TorusRangeSplitter`,
`BRepMesh_ExtrusionRangeSplitter`, `BRepMesh_NURBSRangeSplitter`,
`BRepMesh_BoundaryParamsRangeSplitter`.

The NURBS one places nodes at knot lines and refines by curvature. This is where mesh quality
on free-form surfaces is decided.

## The Delaunay core

`BRepMesh_Delaun` — "compute the Delaunay triangulation with the algorithm of **Watson**".
Watson's algorithm is incremental insertion: to add a point, find all triangles whose
circumcircle contains it, delete them (forming a star-shaped cavity), and retriangulate the
cavity to the new point.

Supporting structures, all deliberately lightweight:

| Class | Note |
|---|---|
| `BRepMesh_Vertex`, `BRepMesh_Edge`, `BRepMesh_Triangle` | Mesh primitives — indices, not geometry. |
| **`BRepMesh_Circle`** | "Describes a 2D circle with a size of only 3 doubles instead of `gp` which needs 7." The circumcircle is stored per triangle, and there are a lot of triangles. |
| **`BRepMesh_CircleTool` + `BRepMesh_CircleInspector`** | **Find all circumcircles containing a given point** — the inner loop of Watson's algorithm. Implemented as a `NCollection_CellFilter` spatial hash over circle centres. This is the data structure that makes the mesher O(n log n) rather than O(n²). |
| `BRepMesh_DataStructureOfDelaun` | The mesh: nodes, links, elements, with link→element adjacency. |
| `BRepMesh_MeshTool` | Manipulation API over it. |
| `BRepMesh_Classifier` | Point classification against the discrete face boundary (which triangles are inside the wires) — built on `CSLib_Class2d`/`BRepMesh_Classifier`. |
| `BRepMesh_GeomTool` | Geometric helpers: normals, intersections of 2D segments, node positions. |
| `BRepMesh_SelectorOfDataStructureOfDelaun`, `BRepMesh_PairOfIndex`, `BRepMesh_VertexTool`, `BRepMesh_VertexInspector` | Selection and coincidence-merging support (again `CellFilter`-based). |

The **constrained** part matters: the triangulation must respect the face's boundary edges as
constraints (a constrained Delaunay triangulation), so boundary links may not be flipped even
when the Delaunay criterion says they should.

## Parameters — `IMeshTools_Parameters`

```cpp
double Angle;                    // angular deflection, boundary edges
double Deflection;               // linear deflection, boundary edges
double AngleInterior;            // angular deflection, face interior
double DeflectionInterior;       // linear deflection, face interior
double MinSize;                  // floor on triangle edge length (default 0.1 * Deflection)
bool   InParallel;               // multi-threaded
bool   Relative;                 // deflection relative to each edge's size
bool   InternalVerticesMode;
bool   ControlSurfaceDeflection; // check deviation in the face INTERIOR, not just at edges
bool   EnableControlSurfaceDeflectionAllSurfaces;
bool   AdjustMinSize;
bool   ForceFaceDeflection;      // use shape tolerances for face deflection
bool   AllowQualityDecrease;     // may the new mesh be worse than the existing one?
bool   CleanModel;
Handle(BRepMesh_DiscretAlgoFactory) Algo;   // pluggable 2D Delaunay implementation
```

The two that matter most:

- **`Deflection` vs `Angle`.** Linear deflection caps the sagitta between the chord and the
  true surface; angular deflection caps the turn between adjacent facet normals. You need
  both: linear alone under-samples large gentle curves; angular alone under-samples small
  sharp ones. Same reasoning as `GCPnts_TangentialDeflection`.
- **`MinSize`.** The floor that prevents infinite refinement on distorted or degenerate
  geometry. `RelMinSize() = 0.1`, i.e. the default is `0.1 * Deflection`. Without it, a
  near-singular surface region refines until memory runs out.

`Relative` mode scales the deflection by each edge's length — appropriate when a model spans
several orders of magnitude in feature size.

## Entry points and plugging in

```cpp
BRepMesh_IncrementalMesh aMesher(aShape, theLinDefl, /*Relative*/ false,
                                 theAngDefl, /*InParallel*/ true);
// or with the full parameter struct:
IMeshTools_Parameters aParams; ... ; BRepMesh_IncrementalMesh aMesher(aShape, aParams);
```

`BRepMesh_IncrementalMesh` reuses existing triangulations that already meet the requested
deflection (checked by `BRepMesh_Deflection`) and re-meshes only what it must.

`BRepMesh_DiscretRoot` / `BRepMesh_DiscretFactory` / `BRepMesh_DiscretAlgoFactory` /
`BRepMesh_IncrementalMeshFactory` are the **plugin registry**: a meshing implementation
registers under a name (the built-in one is `"FastDiscret"`), and
`BRepMesh_DiscretFactory::Get()` retrieves it. This is how a commercial mesher can be
substituted for the whole visualization pipeline.

`XBRepMesh` (`TKXMesh`) is a thin extension package over the same machinery.

## `Poly_MergeNodesTool` and consumption

The output is per-face `Poly_Triangulation`s in **local** coordinates (the face's
`TopLoc_Location` must be applied). To produce a single presentation mesh,
`Poly_MergeNodesTool` (see `01-foundation/12`) merges coincident nodes while **splitting**
them across sharp edges so faceting is preserved where it should be.
