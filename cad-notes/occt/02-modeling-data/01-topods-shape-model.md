# `TopoDS` / `TopAbs` — The Topological Model

`src/ModelingData/TKBRep/TopoDS/`, `src/ModelingData/TKG3d/TopAbs/`

**This is the most important note in the set.** Everything in the algorithm layers is an
operation on this structure.

## The shape triple

```cpp
class TopoDS_Shape
{
  occ::handle<TopoDS_TShape> myTShape;      // the data — SHARED
  TopLoc_Location            myLocation;    // placement of THIS reference
  TopAbs_Orientation         myOrient;      // orientation of THIS reference
};
```

Three facts follow, and they explain most of OCCT's behaviour:

1. **A `TopoDS_Shape` is a handle-like value, not the shape.** Copying is cheap. Two shapes
   are "the same shape" (`IsSame`) if their `TShape` pointer *and* location match, ignoring
   orientation. They are `IsEqual`/`==` if orientation matches too. `IsPartner` compares only
   the `TShape`. **This distinction is everywhere** — `TopTools_MapOfShape` uses `IsEqual`,
   `TopTools_IndexedMapOfShape` uses `IsSame` semantics via a hasher; picking the wrong one
   is a classic bug.
2. **The same underlying geometry can appear many times** with different locations and
   orientations. That is instancing, and it is free.
3. **Orientation is per-reference, not per-object.** The *same* edge appears FORWARD in one
   face and REVERSED in the adjacent one. This is how OCCT encodes adjacency consistency.

## `TopoDS_TShape` — the actual node

```cpp
class TopoDS_TShape : public Standard_Transient
{
  TopoDS_ListOfShape myShapes;   // children, each with its own location+orientation
  int                myFlags;    // Free, Modified, Checked, Orientable, Closed, Infinite, Convex, Locked
};
```

Children only. **No parent pointers** — that is what makes sharing possible and what forces
every "who uses this edge?" query to go through a precomputed map
(`TopExp::MapShapesAndAncestors`). This limitation is one of the explicit motivations for the
new `BRepGraph` (see `08-brepgraph-*.md`), which stores incoming relations explicitly.

Concrete `TShape`s (in `TopoDS`, geometry-free): `TopoDS_TVertex`, `TEdge`, `TWire`, `TFace`,
`TShell`, `TSolid`, `TCompSolid`, `TCompound`. The geometry-bearing subclasses
`BRep_TVertex/TEdge/TFace` live in the `BRep` package — see the next note.

## `TopAbs_ShapeEnum` — the type ladder

```
COMPOUND   any collection of any shapes (incl. other compounds)
COMPSOLID  solids connected by faces
SOLID      a region of 3-space bounded by shells
SHELL      faces connected by edges
FACE       a bounded part of a surface
WIRE       edges connected by vertices
EDGE       a bounded part of a curve
VERTEX     a point
SHAPE      (abstract, "any")
```

The rules that are actually enforced:

- The containment order above must hold, **except** that a `COMPOUND` may contain anything.
- A `SOLID` contains `SHELL`s: exactly one outer, plus one per internal void.
- A `FACE` contains `WIRE`s: one outer, the rest holes. **OCCT does not store which is which**
  — outer-ness is computed (`BRepTools::OuterWire`, `ShapeAnalysis::OuterWire`) from area sign
  in UV space. Beware: for a periodic surface this is genuinely ambiguous.
- A `WIRE` is an ordered list of `EDGE`s; ordering is *by construction*, and
  `BRepTools_WireExplorer` (not `TopExp_Explorer`) is what walks a wire in connection order.

`TopoDS::Vertex(shape)`, `TopoDS::Edge(shape)` etc. are **checked downcasts** that throw
`Standard_TypeMismatch`. You will write them constantly, because `TopExp_Explorer` yields
`TopoDS_Shape`.

## `TopAbs_Orientation` — the four values

| Value | Meaning |
|---|---|
| `FORWARD` | Same sense as the underlying geometry. |
| `REVERSED` | Opposite sense. |
| `INTERNAL` | The sub-shape lies **inside** the parent's domain, on both sides. E.g. an edge embedded in a face's interior, or a vertex inside a face. |
| `EXTERNAL` | The sub-shape lies **outside** the parent's domain — a construction/reference element. |

`FORWARD`/`REVERSED` form a group under `TopAbs::Compose` (composition when descending) and
`TopAbs::Reverse`, `TopAbs::Complement`. The algebra is XOR: descending into a REVERSED face
flips every child's orientation.

**Semantics, concretely:**

- **Face orientation** decides which side of the surface is "material". A FORWARD face's
  outward normal is the surface normal `Su × Sv`; a REVERSED face's is its negative. This —
  not any stored flag — is how a solid knows its inside.
- **Edge orientation inside a wire** gives the traversal direction of the boundary. Walking a
  face's outer wire with orientations applied traverses the boundary counter-clockwise in UV.
- **Vertex orientation inside an edge**: FORWARD = start, REVERSED = end.
- **A manifold edge appears exactly twice** among a shell's faces, once FORWARD once REVERSED
  (after composing with the face orientations). An edge appearing once is a **free boundary**;
  more than twice is **non-manifold**. This single check is the core of
  `BRepCheck_Shell`, `ShapeAnalysis_Shell::CheckOrientedShells` and sewing.

`TopAbs_State` (`IN`, `OUT`, `ON`, `UNKNOWN`) is the other enum here — the result of every
classification query.

## Building shapes: `TopoDS_Builder` / `BRep_Builder`

The only sanctioned way to assemble topology:

```cpp
BRep_Builder aB;
TopoDS_Compound aC;  aB.MakeCompound(aC);
aB.Add(aC, aSolid);          // Add(parent, child) — checks type compatibility
aB.Remove(aC, aSolid);
```

`TopoDS_Builder` handles the pure topology (`MakeWire`, `MakeShell`, `MakeSolid`,
`MakeCompound`, `MakeCompSolid`, `Add`, `Remove`); `BRep_Builder` extends it with all the
geometry-attaching methods (`MakeFace(F, surface, tol)`, `UpdateEdge`, `UpdateVertex`,
`Range`, `Degenerated`, `SameParameter`, …). Adding an incompatible child throws
`TopoDS_UnCompatibleShapes`.

`TopoDS_FrozenShape` / `TopoDS_LockedShape` are thrown when you modify a `TShape` that is
already referenced elsewhere — the flag `Free` guards it.

## Iteration

| Tool | Behaviour |
|---|---|
| `TopoDS_Iterator` | **One level down**, in stored order, composing location and orientation. The primitive. |
| `TopExp_Explorer` | Recursive descent to a target type, with optional "avoid" type. **Yields the same sub-shape multiple times if it is shared.** |
| `TopExp::MapShapes` | Build a `TopTools_IndexedMapOfShape` — unique shapes with stable 1..N indices. |
| `TopExp::MapShapesAndAncestors` | The inverse relation: for each sub-shape of type A, the list of ancestors of type B. **This is how you answer "which faces share this edge?"** |
| `TopExp::MapShapesAndUniqueAncestors` | Same, deduplicated. |
| `BRepTools_WireExplorer` | Walks a wire **in connection order**, returning edges and the shared vertex. Use this, not `TopExp_Explorer`, whenever order matters. |
| `TopExp::FirstVertex/LastVertex(edge, CumOri)` | Endpoint vertices, optionally with the edge's own orientation composed in. |

The duplicate-yield behaviour of `TopExp_Explorer` catches everyone: exploring a solid for
`EDGE` visits each edge twice (once per adjacent face). Wrap in a map if you want unique.

## `TopTools`

Instantiated collections over shapes plus the hashers that give the `IsSame`/`IsEqual`
semantics: `TopTools_MapOfShape`, `IndexedMapOfShape`, `DataMapOfShapeShape`,
`IndexedDataMapOfShapeListOfShape`, `ListOfShape`, `Array1OfShape`,
`OrientedShapeMapHasher`/`ShapeMapHasher`, `LocationSet`, `ShapeSet`
(the serialisation helper behind `.brep`).

Pay attention to `TopTools_OrientedShapeMapHasher` vs `TopTools_ShapeMapHasher`: the first
distinguishes FORWARD from REVERSED, the second does not. Choosing wrong silently merges or
splits your sets.
