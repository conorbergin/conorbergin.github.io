# The Medial Axis — `Bisector`, `MAT`, `MAT2d`, `BRepMAT2d`

`src/ModelingAlgorithms/TKTopAlgo/{Bisector,MAT,MAT2d,BRepMAT2d}/`

A self-contained subsystem, easy to overlook, and the reason 2D offsetting in OCCT is far more
reliable than 3D offsetting.

## What the medial axis is

The **medial axis** of a region is the set of points having **more than one** closest point on
the boundary — equivalently, the locus of centres of maximal inscribed circles. The
**medial axis transform (MAT)** is that set together with the radius function.

It is the skeleton of the shape, and it answers exactly the question offsetting needs:

> Offsetting the boundary inward by `d` is well-defined until `d` reaches the local inscribed
> radius. At that point the offset **collapses**, and the medial axis tells you precisely
> where and when.

## `Bisector` — the geometric primitives

The medial axis is built from **bisectors**: the locus of points equidistant from two boundary
elements.

| Class | Case |
|---|---|
| `Bisector_BisecAna` | **Analytic** bisector of two elementary curves — closed form. |
| `Bisector_BisecPC` | Point / curve. |
| `Bisector_BisecCC` | Curve / curve, computed numerically. |
| `Bisector_Curve` | Common base (a `Geom2d_Curve` subclass, so bisectors are ordinary curves). |
| `Bisector_Inter`, `Bisector_PointOnBis`, `Bisector_PolyBis` | Intersections of bisectors, and their polygonal approximations. |
| `Bisector_FunctionH`, `Bisector_FunctionInter` | The `math_Function` forms for the numeric cases. |

The analytic cases are worth knowing, because they are the classic conic-section
characterisations:

| Elements | Bisector |
|---|---|
| two lines | a line (the angle bisector) |
| line and point | a **parabola** (point = focus, line = directrix) |
| two points | a line (the perpendicular bisector) |
| two circles | a **hyperbola** or **ellipse** branch, depending on containment |
| circle and line | a parabola |
| circle and point | an ellipse or hyperbola |

`Bisector_BisecAna` enumerates these. So for a region bounded by lines and arcs — which is
most 2D CAD profiles — **the medial axis is exactly a set of conic segments**, computable in
closed form with no approximation.

That is a strong result and it is what makes the 2D case tractable.

## `MAT` — the abstract skeleton graph

The wavefront/propagation formulation: offset the boundary inward and record where the fronts
collide.

| Class | Role |
|---|---|
| `MAT_Mat` | The driver. |
| `MAT_Graph` | The resulting skeleton as a graph. |
| `MAT_Node` | A branch point of the skeleton (where three or more fronts meet). |
| `MAT_Arc` | A skeleton edge between two nodes. |
| `MAT_Bisector` | A bisector participating in the construction. |
| `MAT_BasicElt` | One boundary element (a line, an arc, a point). |
| `MAT_Zone` | The region of influence of one basic element — the set of points whose nearest boundary element is that one. |
| `MAT_Edge`, `MAT_ListOfBisector`, `MAT_TListNodeOf*` | Bookkeeping. |
| `MAT_Side` | Which side of the boundary (`MAT_Left` / `MAT_Right`) is being skeletonised. |

`MAT_Zone` is the Voronoi cell of a boundary element; the medial axis is the union of the cell
boundaries. Stating it that way makes the connection explicit: **the medial axis is the
Voronoi diagram of the boundary elements**, restricted to the interior.

## `MAT2d` and `BRepMAT2d`

- `MAT2d_Mat2d`, `MAT2d_Tool2d`, `MAT2d_Circuit` (the boundary as an ordered circuit),
  `MAT2d_Connexion`, `MAT2d_BiInt`, `MAT2d_MapBiscuitOfBisector` — the concrete 2D
  instantiation.
- `BRepMAT2d_BisectingLocus` — build the medial axis of a **planar face's wires**.
  `Compute(explorer, lineIndex, side, joinType, isOpenResult)`.
- `BRepMAT2d_Explorer` — feed `TopoDS` wires in as the boundary, and explore the result.

```cpp
BRepMAT2d_Explorer anExp(aPlanarFace);
BRepMAT2d_BisectingLocus aLocus;
aLocus.Compute(anExp, 1, MAT_Left, GeomAbs_Arc, false);
// then walk aLocus.Graph()
```

## Where it is actually used

**2D offsetting** — `BRepFill_OffsetWire`, i.e. `BRepOffsetAPI_MakeOffset` on a planar face.
The algorithm:

1. build the medial axis of the region,
2. for a requested offset `d`, the offset boundary is the set of points at distance `d` from
   the boundary along the medial-axis structure,
3. **trim where the medial-axis radius drops below `d`** — those parts of the offset would
   self-intersect and are removed.

Because the trimming locations are computed rather than discovered, the 2D offset does not
need the "generate loops then remove them" approach that the 3D offset does. It also handles
the topology change (a thin region disappearing entirely) correctly rather than by failing.

**2D fillets** — `ChFi2d` uses the same bisector machinery: the centre of a fillet arc tangent
to two curves lies on their bisector.

**`BRepFill_Evolved`** — sweeping a profile along a planar spine while offsetting;
`BRepOffsetAPI_MakeEvolved`. Uses the medial axis to handle spine concavities.

## What it is not used for

**The 3D offset does not use a medial surface.** `BRepOffset_MakeOffset` intersects offset
faces and then removes invalid loops after the fact (`BRepOffset_MakeLoops`). Computing a 3D
medial surface is substantially harder — the bisector of two general surfaces is not analytic,
and the skeleton's combinatorial structure is far richer — and OCCT does not attempt it.

This asymmetry is the single clearest explanation of why `BRepOffsetAPI_MakeOffset` (2D) is
dependable and `BRepOffsetAPI_MakeThickSolid` (3D) is not.

## Related but separate

Do not confuse this with:

- `BRepOffsetAPI_MiddlePath` — reverse-engineers the *spine* of a pipe-like solid. A
  different problem, solved differently.
- `Gcc`/`GccAna` bisectors (`11-hlr-misc/02`) — the same conic-bisector mathematics, used for
  constraint solving rather than skeletonisation. `GccAna_Circ2dBisec`,
  `GccAna_CircLin2dBisec`, `GccAna_CircPnt2dBisec`, `GccAna_Lin2dBisec`,
  `GccAna_LinPnt2dBisec`, `GccAna_Pnt2dBisec` cover the same six cases as `Bisector_BisecAna`.
  That the two exist separately is historical duplication.
