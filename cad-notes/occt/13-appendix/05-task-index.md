# Task Index — "I want to do X"

The API to reach for, and the note that explains it.

## Constructing geometry

| Task | API |
|---|---|
| Make a point/line/circle as a value type | `gp_Pnt`, `gp_Lin`, `gp_Circ`; `gce_Make*` for constrained construction |
| Make a `Geom` curve/surface | `GC_Make*`, `GCE2d_Make*` (checked, no exceptions) |
| B-spline through points, **exactly** | `GeomAPI_Interpolate` |
| B-spline **near** points | `GeomAPI_PointsToBSpline` |
| Surface through a grid of points | `GeomAPI_PointsToBSplineSurface` |
| Convert a conic to NURBS exactly | `Convert_*ToBSplineCurve` / `GeomConvert::CurveToBSplineCurve` |
| Simplify / reduce a NURBS | `GeomConvert_ApproxCurve`, `ShapeCustom_BSplineRestriction` |
| Recognise that a NURBS *is* a cylinder | `ShapeAnalysis_CanonicalRecognition`, `ShapeCustom_Surface` |
| Helix | `HelixGeom_BuilderHelix` / `HelixBRep_BuilderHelix` |

## Constructing shapes

| Task | API |
|---|---|
| Box, cylinder, cone, sphere, torus, wedge | `BRepPrimAPI_Make*` |
| Half-space (infinite solid) | `BRepPrimAPI_MakeHalfSpace` |
| Extrude / revolve | `BRepPrimAPI_MakePrism` / `MakeRevol` |
| Sweep along a path | `BRepOffsetAPI_MakePipe` (simple), `MakePipeShell` (full control) |
| Loft through sections | `BRepOffsetAPI_ThruSections` |
| Fill an N-sided hole tangentially | `BRepOffsetAPI_MakeFilling` |
| Ruled surface between wires | `BRepFill_Generator` |
| Assemble edges/wires/faces/solids by hand | `BRepBuilderAPI_Make*` + `BRep_Builder` |
| Shape from a mesh, face per facet | `BRepBuilderAPI_MakeShapeOnMesh` |

## Modifying shapes

| Task | API |
|---|---|
| Boolean fuse/cut/common | `BRepAlgoAPI_Fuse` / `Cut` / `Common` |
| Section curves | `BRepAlgoAPI_Section` |
| Split shapes by other shapes, keep all pieces | `BRepAlgoAPI_Splitter` |
| Arbitrary set-theoretic combination | `BOPAlgo_CellsBuilder` |
| Build all solids enclosed by a set of faces | `BOPAlgo_MakerVolume` |
| Remove a feature (hole, boss, fillet) | `BRepAlgoAPI_Defeaturing` |
| Fillet / chamfer edges | `BRepFilletAPI_MakeFillet` / `MakeChamfer` |
| Fillet vertices of a planar face | `BRepFilletAPI_MakeFillet2d` |
| Offset a shape | `BRepOffsetAPI_MakeOffsetShape` (`PerformByJoin` or `PerformBySimple`) |
| Hollow out a solid | `BRepOffsetAPI_MakeThickSolid` |
| Offset wires in a planar face | `BRepOffsetAPI_MakeOffset` |
| Add draft angle | `BRepOffsetAPI_DraftAngle` |
| Extrude/pocket with from/until faces | `BRepFeat_MakePrism`, `MakeDPrism`, `MakeRevol` |
| Imprint a wire onto a face | `BRepFeat_SplitShape` / `LocOpe_SplitShape` + `LocOpe_WiresOnShape` |
| Glue two shapes with known correspondence | `BRepFeat_Gluer` |
| Rigid transform | `BRepBuilderAPI_Transform` (O(1) — only changes locations) |
| Affine transform | `BRepBuilderAPI_GTransform` (rebuilds geometry) |
| Convert all geometry to NURBS | `BRepBuilderAPI_NurbsConvert` |
| Replace geometry, keep topology | subclass `BRepTools_Modification` + `BRepTools_Modifier` |
| Replace sub-shapes, rebuild parents | `BRepTools_ReShape` |

## Querying

| Task | API |
|---|---|
| Bounding box | `BRepBndLib::Add` / `AddOptimal` / `AddOBB` |
| Volume / area / centroid / inertia | `BRepGProp::VolumeProperties` / `SurfaceProperties` / `LinearProperties` |
| Minimum distance between shapes | `BRepExtrema_DistShapeShape` |
| Fast mesh-based proximity / clearance | `BRepExtrema_ShapeProximity` |
| Self-intersection, mesh-based | `BRepExtrema_SelfIntersection` |
| Self-intersection, exact | `BOPAlgo_CheckerSI` / `BRepAlgoAPI_Check` |
| Is a point inside a solid? | `BRepClass3d_SolidClassifier` |
| Is a `(u,v)` inside a face? | `BRepTopAdaptor_FClass2d` |
| Ray ∩ shape | `IntCurvesFace_ShapeIntersector` |
| Project a point onto a curve/surface | `GeomAPI_ProjectPointOnCurve` / `OnSurf` |
| Robust point inversion on a surface | `ShapeAnalysis_Surface::ValueOfUV` |
| Intersect two surfaces | `GeomAPI_IntSS` |
| Intersect two faces with tolerances | `IntTools_FaceFace` |
| Intersect two 2D curves | `Geom2dAPI_InterCurveCurve` |
| Curvature, normal at a point | `BRepLProp_SLProps` / `CLProps` |
| Points at equal arc length along a curve | `GCPnts_UniformAbscissa` |
| Points respecting deflection | `GCPnts_TangentialDeflection` |
| Which faces share this edge? | `TopExp::MapShapesAndAncestors` |
| Free boundaries of a shell | `ShapeAnalysis_FreeBounds` |
| Shape statistics | `ShapeAnalysis_ShapeContents` |
| Tolerance min/max/average, and which sub-shapes exceed a value | `ShapeAnalysis_ShapeTolerance` |

## Repairing

| Task | API |
|---|---|
| General repair | `ShapeFix_Shape` — **always set `SetMaxTolerance`** |
| Join disconnected faces | `BRepBuilderAPI_Sewing` |
| Restore `SameParameter` | `BRepLib::SameParameter` |
| Build missing 3D curves / pcurves | `BRepLib::BuildCurves3d` / `BuildCurve2d` |
| Recompute tolerances bottom-up | `BRepLib::UpdateTolerances` |
| Record edge continuity (needed by fillets) | `BRepLib::EncodeRegularity` |
| Merge fragmented coplanar faces | `ShapeUpgrade_UnifySameDomain` |
| Remove useless vertices between collinear edges | `BRepLib_FuseEdges` |
| Split faces so none spans > 90° (for STEP export) | `ShapeUpgrade_ShapeDivideAngle` |
| Split at C0/C1 breaks | `ShapeUpgrade_ShapeDivideContinuity` |
| Remove tiny faces/solids | `ShapeFix_FixSmallFace` / `FixSmallSolid` |
| Orient a closed solid outward | `BRepLib::OrientClosedSolid` |
| Validity check | `BRepCheck_Analyzer` (with `GeomControls`) |
| Configurable healing pipeline | `ShapeProcessAPI_ApplySequence` + a resource file |

## Meshing and output

| Task | API |
|---|---|
| Triangulate a shape | `BRepMesh_IncrementalMesh` |
| Read a face's triangulation | `BRep_Tool::Triangulation(F, loc)` — **apply `loc`** |
| Read an edge's discretisation | `BRep_Tool::PolygonOnTriangulation(E, T, loc)` |
| Merge per-face meshes into one | `Poly_MergeNodesTool` |
| Drop meshes before saving | `BRepTools::Clean` |
| Save/load a shape | `BRepTools::Write`/`Read` (ASCII), `BinTools::Write`/`Read` (binary) |
| Hidden-line drawing | `HLRBRep_PolyAlgo` (fast) or `HLRBRep_Algo` (exact) + `HLRBRep_HLRToShape` |
| Reflect / highlight lines | `HLRAppli_ReflectLines` |

## Tracking changes

| Task | API |
|---|---|
| What did this operation do to my face? | `algo.Modified(S)`, `algo.Generated(S)`, `algo.IsDeleted(S)` |
| Compose histories across a pipeline | `BRepTools_History::Merge` |
| Skip history for speed | `SetToFillHistory(false)` |

## Debugging

| Task | How |
|---|---|
| Look at an intermediate shape | `BRepTools::Write(shape, "x.brep")`, then `restore x.brep x` in Draw |
| Dump structured state | `DumpJson(std::cout)` on most classes |
| Why did my boolean fail? | `HasErrors()` + `DumpErrors()`; then `bopcurves` in Draw on the failing face pair |
| Is my input the problem? | `BRepAlgoAPI_Check`, `ShapeAnalysis_ShapeTolerance`, `ShapeAnalysis_CheckSmallFace` |
| What tolerance does this edge really need? | `BRepLib_ValidateEdge` / `GeomLib_CheckCurveOnSurface` |
