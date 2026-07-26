# `TopLoc` — Locations, and Why Assemblies Are Cheap

`src/FoundationClasses/TKMath/TopLoc/`

Small package, disproportionately important. It is the mechanism by which OCCT shares
geometry across an assembly without copying it.

## The problem

A bolt used 500 times in an assembly should be one set of faces, surfaces and triangulations,
referenced 500 times with 500 different placements. But a `TopoDS_Shape` must be able to
answer "where am I in world space?" without walking back up a tree it does not have parent
pointers for.

## The design

Every `TopoDS_Shape` handle is a **triple**: `(TShape*, TopLoc_Location, TopAbs_Orientation)`.
The `TShape` (the actual data) is shared; the location and orientation are per-reference.

```
TopoDS_Shape  ──►  TShape (heavy, shared)
      │
      ├── TopLoc_Location  (placement of this reference)
      └── TopAbs_Orientation (FORWARD / REVERSED / INTERNAL / EXTERNAL)
```

When you traverse into a sub-shape, the child's stored location is **composed** with the
parent's:

```cpp
// conceptually, inside TopoDS_Iterator
childShape.Location(parentLocation * storedChildLocation);
```

So a location is always relative to the immediate parent, and the absolute placement is
accumulated during traversal. This is what makes `TopExp_Explorer` cheap.

## The classes

### `TopLoc_Datum3D`

A `Standard_Transient` wrapper around a single `gp_Trsf`. Being handle-managed means
**identity comparison is pointer comparison** — two references to the same datum are
recognised as the same placement in O(1), which matters enormously when composing.

### `TopLoc_ItemLocation`

One term: `(Handle(TopLoc_Datum3D) datum, int power)`. The power is an integer exponent —
`D^3` means "apply D three times". This lets a linear pattern (`n` copies of a part each
offset by the same `D`) be stored as `n` distinct locations that all reference *one* datum
with different powers.

### `TopLoc_Location`

A **LISP-style immutable singly-linked list** of `TopLoc_ItemLocation`
(`TopLoc_SListOfItemLocation`), representing a product:

```
Location = D1^p1 · D2^p2 · … · Dn^pn
```

Properties that follow from the representation:

- **Immutable + shared tail** → composing `parent * child` allocates only the new head cells,
  and identical location chains are structurally shared. This is the whole trick.
- `Transformation()` collapses the list to a single `gp_Trsf`, **cached**. Most code calls
  this; the list form exists so composition and comparison stay cheap.
- `IsEqual`/`operator==` compares the *chain*, not the resulting matrix. Two chains that
  multiply out to the same matrix are not `IsEqual`. `IsDifferent` likewise.
  This bites: shapes that are geometrically coincident may have unequal locations.
- `Identity()`, `IsIdentity()` — the empty list. Checked first everywhere.
- `Inverted()`, `Multiplied()`, `Powered(n)`, `Divided()`.
- `HashCode` is over the chain.

### Consequences for the rest of the kernel

- `BRep_Tool::Surface(face)` returns the surface **without** the location applied, plus the
  location separately; `BRep_Tool::Surface(face, loc)`. Forgetting to apply `loc` is the
  single most common OCCT beginner bug. The one-argument overload that *does* apply it
  returns a **copy** of the surface — cheap-looking, expensive in a loop.
- `TopoDS_Shape::Move()`, `Located()`, `Moved()` change only the location — O(1) and no
  geometry is touched. This is why `BRepBuilderAPI_Transform` with a rigid `gp_Trsf` is
  essentially free, whereas `BRepBuilderAPI_GTransform` (affine, can't be a location) must
  rebuild every surface.
- Triangulations are stored in the `TShape` and therefore are also in local coordinates.
  Anything consuming `Poly_Triangulation` must apply the location itself.
- **`TopLoc_Location` cannot hold a `gp_GTrsf`.** Non-uniform scaling is not expressible as
  a location, by design.

## In `BRepGraph`

The new graph store keeps the same idea but stores the location on the *reference entry*
(`ChildRef::LocalLocation`, `OccurrenceRef::LocalLocation`) rather than on the shape handle,
and composes along an explicit `BRepGraph_UsagePath` during traversal. Same semantics,
explicit rather than implicit. See `02-modeling-data/brepgraph-*.md`.
