# Intersection Results — the Vocabulary

`IntSurf` (3D surface–surface), `IntRes2d` (2D curve–curve), `IntPatch_Line`/`Point`.

Read this before the algorithms. Most of the apparent complexity of the intersection stack is
in the *result* types, not in the numerics, because an intersection carries much more
information than "here is a curve".

---

## `IntSurf` — surface–surface result primitives

### `IntSurf_PntOn2S` — the fundamental record

```
gp_Pnt  P;              // the 3D point
double  u1, v1;         // its parameters on surface 1
double  u2, v2;         // its parameters on surface 2
```

**Every point of a surface–surface intersection is stored with all three
parametrisations simultaneously.** This is what makes it possible to fit the 3D curve and
both pcurves in one pass with a shared parametrisation (see
`04-approximation-of-results.md`) — and hence what makes the resulting edge satisfy
`SameParameter`.

### `IntSurf_LineOn2S`

An ordered sequence of `PntOn2S` — a marched polyline. `Add`, `Value(i)`, `NbPoints`,
`Reverse`, `Split`. This is the raw output of the walkers.

### `IntSurf_PathPoint`

A **starting point for marching**: a point with its parameters, a direction to march in,
a "passing" flag, a multiplicity (how many lines pass through it), and tangency info.
Produced by `IntStart`.

### `IntSurf_InteriorPoint`

A point *inside* both domains lying on the intersection — the seed for a **closed**
intersection loop, which by definition never touches a boundary and so cannot be found by
scanning boundaries.

### `IntSurf_Transition` — how the line meets a boundary

```cpp
IntSurf_Transition {
  bool              tangent;    // tangential contact?
  IntSurf_Situation situat;     // IntSurf_Inside | IntSurf_Outside | IntSurf_Unknown
  bool              oppos;      // opposite orientation?
  IntSurf_TransitionOn  ...     // IntSurf_In | IntSurf_Out | IntSurf_Touch | IntSurf_Undecided
};
```

**Transitions are what booleans actually consume.** The 3D curve of a face/face intersection
is not enough to decide which pieces of a face are kept — you need to know, at each
intersection, whether the boundary is entering or leaving the other solid, and whether the
contact is transversal or tangential. `IntSurf_Transition` on each end of each line is that
information.

### `IntSurf_Quadric`, `IntSurf_QuadricTool`

Wraps an analytic surface as an implicit function `f(x,y,z)` with gradient — the "implicit
side" input to the walkers. `IntSurf_Couple`, `IntSurf_PathPointTool`,
`IntSurf_InteriorPointTool` are the static tool classes for `.gxx` instantiation.

---

## `IntPatch` — the line and point types

### `IntPatch_Line` hierarchy

```
IntPatch_Line                       (abstract; carries ArcType, Tangency, TransitionOnS1/S2)
├── IntPatch_GLine      Geometric — the line IS a gp_Lin / gp_Circ / gp_Elips /
│                       gp_Parab / gp_Hypr.  EXACT.
├── IntPatch_ALine      Analytic — a parametrised curve (IntAna_Curve).
└── IntPatch_PointLine
    └── IntPatch_WLine  Walking — a set of points (IntSurf_LineOn2S) from marching.
```

The distinction is the whole reason OCCT's booleans on prismatic geometry stay clean: a
plane∩cylinder produces an `IntPatch_GLine` holding a real `gp_Elips`, which becomes a
`Geom_Ellipse` edge with no approximation error and no extra tolerance. Only when the
operands are genuinely free-form do you get a `WLine` and pay for approximation.

`IntPatch_ALineToWLine` converts analytic lines to walking lines when a uniform
representation is needed downstream.

### `IntPatch_Point`

An isolated intersection point (tangency point, apex contact) with:
- geometry (`Value()`, parameters on both surfaces, parameter along the line),
- **logical** information: is it a vertex of one of the restriction domains? on which arc?
  is it tangential? is it a point where several intersection lines meet (`SetMultiple`)?

### `IntPatch_LineConstructor`

Takes the raw lines from the engine and **splits them at the boundaries of the actual
restricted domains**, discarding the parts outside. This is where "intersect two infinite
surfaces" becomes "intersect two faces". It uses the `Adaptor3d_TopolTool` domains.

---

## `IntRes2d` — 2D curve–curve results

The 2D analogue, and simpler:

- `IntRes2d_IntersectionPoint` — point + parameter on each curve + a `IntRes2d_Transition`
  on each.
- `IntRes2d_IntersectionSegment` — the curves are **coincident over an interval**; the
  result is a segment, not a point. This case is not exotic — two collinear edges, or an
  edge and its own offset — and code that only handles points is wrong.
- `IntRes2d_Transition` — `IntRes2d_In`, `Out`, `Touch`, `Undecided`, plus a
  `IntRes2d_Position` (`Head`, `Middle`, `End`) saying *where on the curve* the intersection
  falls. `Head`/`End` mean it is at an extremity, which changes how a boolean treats it.
- `IntRes2d_Domain` — the parameter interval each curve is restricted to, with a tolerance
  at each extremity, and flags for infinite/closed.
- `IntRes2d_Intersection` — the base class of every 2D intersector, carrying the result
  arrays: `IsDone()`, `IsEmpty()`, `NbPoints()`, `Point(i)`, `NbSegments()`, `Segment(i)`.

---

## The pattern worth taking away

In all three vocabularies the result carries:

1. **Geometry** — where.
2. **All parametrisations simultaneously** — so downstream fitting is consistent.
3. **Transition/orientation** — which side, entering or leaving, transversal or tangential.
4. **Domain relationship** — interior, on a boundary arc, at a vertex.

Items 3 and 4 are what a boolean operation needs and what a naive "give me the intersection
curve" API cannot supply. If you are designing a kernel, this is the part that is easy to
under-specify and expensive to retrofit.
