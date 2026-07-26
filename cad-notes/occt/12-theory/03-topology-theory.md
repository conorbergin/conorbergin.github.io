# B-Rep Topology — the Theory

What the `TopoDS` structure encodes mathematically, and which invariants are enforced versus
merely assumed.

## What a B-Rep is

A **boundary representation** describes a solid by its boundary: a 2-manifold surface
embedded in ℝ³, decomposed into faces, edges and vertices, each carrying geometry. The
alternatives — CSG trees, voxels, implicit functions, meshes — each trade differently, but
B-Rep is what dominates mechanical CAD because it represents exactly the things
manufacturing cares about (faces you machine, edges you fillet) and supports exact analytic
geometry.

## The cell decomposition

The topology is a **CW-complex-like** structure:

| Cell | Dimension | Bounded by |
|---|---|---|
| Vertex | 0 | — |
| Edge | 1 | 2 vertices (or 1 if closed, 0 if a full circle) |
| Face | 2 | wires of edges |
| Solid | 3 | shells of faces |

with two *grouping* (non-cell) entities: **Wire** (a connected 1-cycle of edges bounding a
face) and **Shell** (a connected 2-complex of faces bounding a solid). Plus `Compound` and
`CompSolid` as containers.

The requirement that a face's boundary consist of closed wires, and a solid's of closed
shells, is what makes "inside" well-defined by the Jordan–Brouwer separation theorem.

## Orientation as an algebra

`TopAbs_Orientation` ∈ {`FORWARD`, `REVERSED`, `INTERNAL`, `EXTERNAL`}.

`FORWARD`/`REVERSED` form ℤ₂ under `TopAbs::Compose`. Descending the tree composes:

```
orientation_of_child_in_world = Compose(orientation_of_parent, stored_orientation_of_child)
```

which is XOR on the two-element set. This is exactly the "coefficient" of a cell in the
boundary operator of algebraic topology, restricted to ℤ₂ — OCCT's orientation flags are the
signs in the chain complex.

The semantics attached to them:

- **Face orientation** determines the material side. The outward normal of a `FORWARD` face is
  `Su × Sv`; of a `REVERSED` face, its negative. **There is no other record of which side is
  solid.**
- **Edge orientation within a wire** gives the traversal direction of the boundary. Composing
  with the face's orientation, the outer wire of a face is traversed counter-clockwise in UV
  (equivalently, material on the left).
- **Vertex orientation within an edge**: `FORWARD` = start, `REVERSED` = end.

`INTERNAL`/`EXTERNAL` step outside the manifold picture: an `INTERNAL` edge lies inside a
face's material on both sides (an imprinted line), an `EXTERNAL` one is a reference element.
Non-manifold and construction geometry live here.

## The two-sided-edge rule

For a **closed, oriented, manifold** shell:

> Every edge appears exactly twice among the shell's faces, once with each orientation
> (after composing with the faces' orientations).

Consequences, and they are the basis of several algorithms:

- An edge appearing **once** is a **free boundary** — the shell is open.
  (`ShapeAnalysis_FreeBounds` finds these; they are the "gaps" in an imported surface model.)
- An edge appearing **more than twice** is **non-manifold** — three or more faces meet there.
  OCCT permits this in the data structure; most algorithms do not handle it.
- An edge appearing twice with the **same** orientation means the shell is non-orientable or
  the orientations are simply wrong. `ShapeFix_Shell::FixFaceOrientation` repairs the latter
  and splits on the former.

`ShapeAnalysis_Shell::CheckOrientedShells` and `BRepCheck_Shell` implement exactly this count.

## Euler's formula and why OCCT doesn't use it

For a closed orientable surface of genus `g` with `V` vertices, `E` edges, `F` faces:

```
V − E + F = 2 − 2g
```

Extended for a solid with `S` shells, `L` loops (wires) and `H` through-holes:

```
V − E + F − (L − F) − 2(S − g) = 0        (the Euler–Poincaré formula)
```

Some kernels enforce this by construction, exposing only **Euler operators** (MEV, MEF, KEMR,
…) which provably preserve validity. OCCT does **not**: `BRep_Builder` lets you assemble
anything, and validity is checked after the fact by `BRepCheck`.

The trade-off is real. Euler operators guarantee combinatorial validity but make it awkward to
express operations that legitimately change topology in bulk (a boolean). Free-form
construction plus post-hoc checking makes booleans natural but means invalid shapes exist and
propagate. OCCT's whole `ShapeFix` package is the price of this choice.

## Instancing: the shape triple

```
TopoDS_Shape = (TShape*, TopLoc_Location, TopAbs_Orientation)
```

The `TShape` is shared; location and orientation are per-reference. So the topology is
formally a **DAG**, not a tree: one `TShape` may be reached by many paths.

Identity predicates, and they are not interchangeable:

| Predicate | Compares |
|---|---|
| `IsSame` | `TShape` + location (ignores orientation) |
| `IsEqual` / `==` | `TShape` + location + orientation |
| `IsPartner` | `TShape` only |

`TopTools_ShapeMapHasher` uses `IsSame` semantics; `TopTools_OrientedShapeMapHasher` uses
`IsEqual`. Choosing the wrong one silently merges or splits sets — a frequent bug.

**There are no parent pointers.** Upward queries require a precomputed map
(`TopExp::MapShapesAndAncestors`). This is a direct consequence of sharing: a `TShape` has
many parents and cannot name one. It is also one of the explicit motivations for `BRepGraph`
(`02-modeling-data/07`), which stores incoming relations explicitly.

## Manifold vs non-manifold

A **manifold** point has a neighbourhood homeomorphic to a disc (interior) or half-disc
(boundary). Violations OCCT can represent but mostly cannot process:

- an edge with three or more faces,
- two solids meeting at a single edge or vertex,
- a dangling face or edge inside a solid (representable as `INTERNAL`),
- a "bowtie" vertex where two cones meet at their apexes.

`BOPAlgo` handles some non-manifold results deliberately (a fuse of two solids touching at a
face produces a valid non-manifold compound), and `BRepBuilderAPI_Sewing::SetNonManifoldMode`
exists. But fillets, offsets and meshing assume manifold input.

## Wires: order and outer-ness

Two things `TopoDS` does *not* store and which must be computed:

1. **Edge order within a wire** is implicit in the child list order, and is only meaningful if
   the wire was built correctly. `BRepTools_WireExplorer` walks in connection order and will
   stop early on a disconnected wire; `TopExp_Explorer` will not notice.
2. **Which wire of a face is the outer one** is not recorded. `BRepTools::OuterWire` computes
   it from the **sign of the enclosed area in UV space**. On a periodic surface this is
   genuinely ambiguous (a wire that wraps the seam encloses "outside"), which is why
   `ShapeFix_Face::FixOrientation` and `FixAddNaturalBound` exist.

## Degenerate edges

At a parametric singularity (cone apex, sphere pole), the surface's `(u,v)` domain has a whole
edge that maps to a single 3D point. OCCT represents this as a **degenerated edge**:

- `BRep_Tool::Degenerated(E)` is true,
- it has **no 3D curve** (`BRep_Tool::Curve` returns null),
- it *does* have a genuine, non-degenerate pcurve — the `v = π/2` line in the sphere's UV box.

This keeps the face's wire closed in UV, which is what classification and meshing need, while
being honest that there is no 3D curve. Code that assumes every edge has a 3D curve crashes
on the first sphere it meets.

## Seam edges

On a periodic surface, the face's UV boundary includes the seam where the parametrisation
wraps. The seam is **one edge appearing twice in the same face's wire**, with two different
pcurves — one at `u = 0`, one at `u = 2π`. Stored as `BRep_CurveOnClosedSurface`.

`BRep_Tool::IsClosed(E, F)` detects it. Seam handling is a persistent source of bugs in every
kernel, because the edge violates the usual assumption that an edge has one pcurve per face.
