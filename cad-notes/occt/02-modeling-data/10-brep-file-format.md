# The `.brep` Format as a Data-Model Specification

`dox/specification/brep_format.md` — the full BNF. `BRepTools::Write`/`Read` (ASCII),
`BinTools::Write`/`Read` (binary).

The format is a **1:1 dump of the in-memory structures**, so reading its grammar is the most
concise complete statement of OCCT's data model that exists. Below is what it tells you.

## Top-level structure

```
DBRep_DrawableShape
Locations  <n>          ... the location table
Curve2ds   <n>          ... the 2D curve table
Curves     <n>          ... the 3D curve table
Polygon3D  <n>
PolygonOnTriangulations <n>
Surfaces   <n>
Triangulations <n>
TShapes    <n>          ... the topology, referencing the tables above by index
```

**Everything is table-indexed.** Geometry is written once and referenced by number; that
is the file-level manifestation of the sharing that `Handle` provides in memory. A cylinder
used by 20 faces appears once.

## Locations

A location is written as a **product of datum indices with integer powers**, exactly matching
`TopLoc_Location`'s LISP-list representation (`01-foundation/06`):

```
1                        <- a datum: a 3x4 matrix
2  <datum> <power> ...   <- a product of previously-defined locations
```

The composite form is why an array of 500 identical bolts costs one matrix plus 500 tiny
product records.

## Geometry records

Numbered by type, and the numbering *is* the class hierarchy:

**3D curves:** 1 line, 2 circle, 3 ellipse, 4 parabola, 5 hyperbola, 6 Bezier,
7 B-spline, 8 trimmed, 9 offset.

**Surfaces:** 1 plane, 2 cylinder, 3 cone, 4 sphere, 5 torus, 6 Bezier, 7 B-spline,
8 rectangular trimmed, 9 offset, 10 linear extrusion, 11 revolution.

B-spline records store **degree, rational flag, periodic flag, pole count, knot count**, then
the poles (with weights if rational), then the **distinct knots with multiplicities** — OCCT's
compressed convention (`12-theory/01`), not the flat sequence.

## The `TShapes` section — read this part

Written **bottom-up**: every shape appears after all its children, so a reader can resolve
references by back-index without a second pass.

```
Ve <vertex data>
Ed <edge data>
Wi
Fa <face data>
Sh / So / CS / Co
   ...then the child list, each as: <index> <orientation> <location>
```

### Vertex data

```
<tolerance>
<3D representations>          ... one per curve/surface the vertex sits on
```

Representations are numbered: 1 = parameter on a 3D curve, 2 = parameter on a 2D curve on a
surface, 3 = `(u,v)` on a surface. Matching `BRep_PointOnCurve` /
`BRep_PointOnCurveOnSurface` / `BRep_PointOnSurface` exactly.

### Edge data — the heart of it

```
<tolerance> <same parameter flag> <same range flag> <degenerated flag>
<representations, terminated by "0">
```

The representation codes, verbatim from the spec:

| Code | Content | In-memory class |
|---|---|---|
| **1** | 3D curve number, location, parameter range | `BRep_Curve3D` |
| **2** | 2D curve number, **surface number**, location, range [, UV points] | `BRep_CurveOnSurface` |
| **3** | **two** 2D curve numbers, continuity order, surface, location, range, UV points | `BRep_CurveOnClosedSurface` — **the seam** |
| **4** | continuity order + **two** (surface, location) pairs | `BRep_CurveOn2Surfaces` — a continuity declaration with no curve |
| **5** | 3D polygon number, location | `BRep_Polygon3D` |
| **6** | polygon-on-triangulation number, triangulation number, location | `BRep_PolygonOnTriangulation` |
| **7** | **two** polygon-on-triangulation numbers + triangulation + location | closed-surface variant |

So the file makes the many-representations-per-edge design impossible to miss: an edge is a
*list* of ways of describing the same curve, each pinned to a specific surface and location.

The spec even states the tolerance semantics formally — the edge tolerance `t` bounds the
Hausdorff-style deviation of every representation `C ∈ R` from the edge `E`:

```
max over C in R,  max over P in E,  min over Q in C  |Q − P|  ≤  t
```

which is precisely the "pipe of radius `t`" of `12-theory/02`.

### Face data

```
<natural restriction flag> <tolerance> <surface number> <location number>
["2" <triangulation number>]
```

One surface, one location, plus the `NaturalRestriction` flag. Compare `BRep_TFace`
(`02-modeling-data/02`) — identical.

## What the format teaches

1. **Geometry and topology are cleanly separated and independently shared.** The tables at the
   top, the tree at the bottom, integer references between.
2. **The edge is the complex entity.** Vertices and faces have one or two fields; edges have a
   typed, variable-length representation list. That asymmetry *is* the B-Rep design.
3. **Flags are stored, not derived.** `SameParameter`, `SameRange` and `Degenerated` are bits
   in the file, which is why they can be *wrong* — the file may assert `SameParameter` for
   geometry that does not satisfy it. (`BRepGraph` deliberately makes them derived instead;
   see `02-modeling-data/08`.)
4. **Orientation and location live on the reference**, not on the shape: every child entry in
   a parent's list carries its own orientation and location index.
5. **Triangulations are part of the model**, not a cache — they are written to the file and
   referenced by faces and by edge polygons.

## Practical notes

- `BRepTools::Clean(shape)` before writing, unless you want the triangulations. They dominate
  file size.
- The ASCII format is version-tagged; triangulation storage (single vs double precision,
  multiple triangulations per face) changed it. `BinTools_FormatVersion`.
- `BinTools_ShapeReader` reads the binary form **lazily** using relative file positions
  without grouping objects by type — useful for very large models.
- The format has no compression and no schema evolution beyond the version number. It is a
  debugging and interchange-within-OCCT format, not an archival one.
- Being able to read a `.brep` by eye is a genuinely useful debugging skill: dumping a shape
  and looking at one edge's representation list answers most "why did this fail?" questions
  faster than a debugger.
