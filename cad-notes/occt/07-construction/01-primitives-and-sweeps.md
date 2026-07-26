# Primitives and Sweeps — `BRepPrim`, `BRepPrimAPI`, `Sweep`, `BRepSweep`

`src/ModelingAlgorithms/TKPrim/`

---

## `BRepPrim` / `BRepPrimAPI` — the primitives

`BRepPrimAPI_MakeBox`, `MakeCylinder`, `MakeCone`, `MakeSphere`, `MakeTorus`, `MakeWedge`,
`MakeRevolution`, `MakeHalfSpace`.

Nothing subtle, but two design points worth noting:

- **`BRepPrim_OneAxis`** (and `BRepPrimAPI_MakeOneAxis`) is the shared base for all
  rotational primitives. It builds the shape from a *meridian* rotated about an axis,
  handling: the degenerate edges at the poles, the seam edge where the rotation closes, and
  the partial-angle case (which produces two extra planar faces instead of a seam).
  `BRepPrim_Cone`, `_Cylinder`, `_Sphere`, `_Torus`, `_Revolution` are the subclasses;
  `BRepPrim_Builder`, `BRepPrim_FaceBuilder`, `BRepPrim_GWedge` support them.
  **The seam and pole handling here is a good, compact reference for how OCCT represents
  periodic and singular surfaces topologically.**
- **`BRepPrimAPI_MakeHalfSpace`** produces an *infinite* solid bounded by a face or shell,
  plus a point saying which side is material. Booleans handle it, so "cut everything above
  this plane" needs no artificial big box. Underused.

The primitives produce **analytic** surfaces (`Geom_CylindricalSurface`, etc.), which is why
booleans between primitives stay in the `IntAna` fast path.

---

## `Sweep` / `BRepSweep` — the generic sweep framework

The framework behind `MakePrism` and `MakeRevol`, and a genuinely elegant piece of design
worth understanding.

### The idea

A sweep is a **topological product**: sweeping a shape `G` (the *generating* shape) along a
line `D` (the *directing* shape) produces, for every pair `(g, d)` of sub-shapes, one
sub-shape of the result.

```
vertex × edge   →  edge
edge   × vertex →  edge
edge   × edge   →  face
face   × vertex →  face
face   × edge   →  solid
wire   × edge   →  shell
```

So sweeping a face along an edge gives a solid whose faces are (the face at the start),
(the face at the end), and (each boundary edge × the directing edge).

### The classes

| Class | Role |
|---|---|
| `Sweep_NumShape` | An **indexed abstract representation of the directing line** — how many vertices, is it closed, is it periodic. Deliberately not a `TopoDS_Shape`, so the framework can sweep along things that aren't shapes. |
| `Sweep_NumShapeIterator`, `Sweep_NumShapeTool` | Iteration/indexation over it. |
| `BRepSweep_Tool`, `BRepSweep_Iterator` | The same services for the generating `TopoDS_Shape`. |
| **`BRepSweep_NumLinearRegularSweep`** | **The core.** Implements the product above: for each `(g_index, d_index)` pair it decides the result type, builds it, and caches it in a 2D table. Handles orientation composition, degeneracy (a vertex swept along a degenerate direction), and closure. |
| `BRepSweep_Trsf` | Specialisation for sweeps that move the generating shape by a `gp_Trsf` at each directing position. |
| `BRepSweep_Translation`, `BRepSweep_Rotation` | The two concrete transformations. |
| `BRepSweep_Prism`, `BRepSweep_Revol` | The user-facing constructors. |
| `BRepSweep_Builder` | Binds it to `BRep_Builder`. |

`BRepPrimAPI_MakePrism(shape, vec)` and `MakeRevol(shape, axis, angle)` wrap these.

### Why it is worth reading

It cleanly separates *topological* construction (which sub-shape pairs produce what) from
*geometric* construction (what surface an edge×edge pair produces). The topology half is
type-driven and total — every case is enumerated — which is why prisms and revolutions are
among the most reliable operations in OCCT. Compare with `BRepFill`, where the geometry is
much harder and the topology correspondingly messier.

The limits are also structural: `BRepSweep` only handles sweeps expressible as "move the
profile by a one-parameter family of `gp_Trsf`". Anything else (varying profile, varying
orientation law, non-rigid motion) needs `BRepFill`.

---

## `BRepFill` — general sweeping

`src/ModelingAlgorithms/TKBool/BRepFill/` (~34 kLOC). The heavy machinery behind
`BRepOffsetAPI_MakePipe`, `MakePipeShell`, `ThruSections` and `MakeEvolved`.

### The two laws

A general sweep is described by two independent "laws":

- **`BRepFill_LocationLaw`** — *where and how oriented* the profile is at each spine
  parameter. Subclasses: `BRepFill_Edge3DLaw` (from a 3D wire), `BRepFill_EdgeOnSurfLaw`
  (spine on a surface — orientation follows the surface normal), `BRepFill_ACRLaw`
  (reduced curvilinear abscissa — constant-speed), `BRepFill_DraftLaw`.
- **`BRepFill_SectionLaw`** — *what shape* the profile is at each parameter. Subclasses:
  `BRepFill_ShapeLaw` (constant profile), `BRepFill_NSections` (interpolate between N given
  sections).

The pair `(location law, section law)` defines the surface `S(u,v)`, which is then
approximated by `Approx_SweepApproximation` (see `03-geometry-base/02`) —
fitting the surface **and its boundary pcurves together**.

### The trihedron problem

The hardest part of sweeping is deciding the profile's *orientation* along the spine. If you
use the Frenet frame, the profile spins wildly at inflection points (the normal flips) and is
undefined on straight segments (zero curvature). OCCT's options, exposed on
`BRepOffsetAPI_MakePipeShell::SetMode(...)`:

| Mode | Behaviour |
|---|---|
| `IsFrenet` | Frenet frame. Fails at inflections and straight sections. |
| `IsCorrectedFrenet` | **The default and the right choice.** Rotation-minimising frame — integrate the frame along the spine minimising twist. `GeomFill_CorrectedFrenet`. |
| `IsFixed` | Constant orientation. |
| Binormal-driven | A user-supplied fixed direction as the binormal (`SetMode(gp_Dir)`). |
| Guide curve | `SetMode(guideWire, ...)` — a second wire controls the orientation and optionally the scaling (`GeomFill_GuideTrihedronAC`, `GeomFill_GuideTrihedronPlan`). |
| Auxiliary spine | `SetMode(auxSpine, curvilinearEquivalence, keepContact)`. |

These frames are implemented in `GeomFill` (`GeomFill_TrihedronLaw` and subclasses) —
see `07-construction/02`.

### The other `BRepFill` pieces

| Class | Purpose |
|---|---|
| `BRepFill_Sweep` | The main driver: takes the two laws, builds the shell. |
| `BRepFill_PipeShell` | The full `MakePipeShell` implementation — multiple profiles, guide curves, transition modes at spine corners (`BRepFill_TransitionStyle`: `Modified`, `Right`, `Round`). |
| `BRepFill_Pipe` | The simple case: one profile, one spine. |
| `BRepFill_Generator` | Ruled surfaces between consecutive wires — the simplest loft. |
| `BRepFill_CompatibleWires` | **Important preprocessing for lofting.** Given a sequence of section wires, make them *compatible*: same number of edges, same orientation, correspondingly-placed origins. Without this, lofting produces twisted surfaces. Its heuristics for choosing the origin correspondence are the main determinant of loft quality. |
| `BRepFill_NSections` | Interpolate a section law through N wires. |
| `BRepFill_Evolved`, `BRepFill_AdvancedEvolved` | Sweep a profile along a planar spine, offsetting — the "evolved solid" (`MakeEvolved`). Uses the medial axis (`BRepMAT2d`) to handle spine concavities. |
| `BRepFill_Filling` | **N-sided patch filling**: build a face bounded by an arbitrary set of edges, with G0/G1/G2 constraints to the adjacent faces and optional interior point/curve constraints. Delegates to `GeomPlate`/`Plate` (variational surface). This is `BRepOffsetAPI_MakeFilling`. |
| `BRepFill_CurveConstraint` | A `GeomPlate` constraint expressed on a `BRepAdaptor_Surface`. |
| `BRepFill_Draft` | Draft surface along a wire. |
| `BRepFill_MultiLine`, `BRepFill_ApproxSeewing`, `BRepFill_ComputeCLine` | The 3D-curve-plus-two-pcurves fitting used when building the swept faces' boundaries. |
| `BRepFill_OffsetWire`, `BRepFill_OffsetAncestors` | 2D offsetting of wires in a planar face — the implementation behind `BRepOffsetAPI_MakeOffset`. Uses `Bisector`/`MAT2d`. |
| `BRepFill_TrimShellCorner`, `BRepFill_TrimEdgeTool`, `BRepFill_TrimSurfaceTool` | Corner treatment where consecutive swept faces meet. |

### `ThruSections` (lofting)

`BRepOffsetAPI_ThruSections(isSolid, ruled, precision)` — build a shell/solid through a
sequence of wires.

- **ruled** mode → `BRepFill_Generator`, straight ruled surfaces between consecutive sections.
- **smooth** mode → build a `Geom_BSplineSurface` interpolating the sections in `v`
  (each section is first made a compatible B-spline in `u`).
- Sections must be made compatible first (`BRepFill_CompatibleWires`).
- Degenerate first/last sections (a single vertex) are allowed — that is how a lofted point
  tip is made.

The classic failure is a twisted loft, and the cause is almost always origin correspondence in
`CompatibleWires`. `BRepOffsetAPI_ThruSections::CheckCompatibility(false)` disables the
automatic fix when you have already prepared the sections yourself.
