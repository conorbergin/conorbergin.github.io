# Glossary

OCCT-specific vocabulary, and general B-Rep terms as OCCT uses them.

**Adaptor** — A non-owning, stack-allocatable uniform evaluation interface over geometry
(`Adaptor3d_Curve`, `Adaptor3d_Surface`). Every geometric algorithm is written against these,
not against `Geom`. Supplies `GetType()` for RTTI-free dispatch, `NbIntervals()` for
continuity splitting, and `Resolution()` for tolerance conversion. → `02-modeling-data/04`

**Apparent contour / outline / silhouette** — The curve on a smooth surface where the normal is
perpendicular to the view direction. Computed by `Contap`. → `11-hlr-misc/01`

**Blossom** — The unique symmetric multi-affine function `b(u₁,…,u_p)` with `b(t,…,t) = C(t)`.
B-spline poles are blossom values at knot tuples; knot insertion and degree elevation are
statements about it. → `12-theory/01`

**CoEdge** — In `BRepGraph`, a first-class node representing "the use of an edge on a
particular face", owning that face's pcurve. Classic `TopoDS` has no such object; the
equivalent information is buried in `BRep_TEdge`'s representation list. → `02-modeling-data/08`

**Common block** (`BOPDS_CommonBlock`) — A record that several pave blocks, and/or a face, are
geometrically coincident within tolerance. How booleans produce shared edges instead of
duplicates. → `05-boolean/02`

**Deflection** — The maximum distance between a chord/facet and the true curve/surface.
The linear tessellation criterion. Also called *sagitta*; the French *flèche* in `IntWalk`
parameter names. → `12-theory/10`

**Degenerated edge** — An edge whose 3D curve collapses to a point (cone apex, sphere pole)
but which has a genuine non-degenerate pcurve. `BRep_Tool::Degenerated`. **Has no 3D curve.**
→ `12-theory/07`

**Fuzzy value** — An extra tolerance added to every interference test during a boolean,
without modifying the shapes. `BOPAlgo_Options::SetFuzzyValue`. → `05-boolean/03`

**General Fuse (GFA)** — The one algorithm underlying every boolean: split every argument by
every other argument, producing all the pieces. Each boolean is then a *selection* of pieces.
`BOPAlgo_Builder`. → `05-boolean/01`

**Generated** (history) — Output shapes created *because of* an input shape but which are not
that shape (a fillet face from an edge). Contrast **Modified**. → `12-theory/11`

**Glue mode** — A boolean option declaring that coinciding sub-shapes are *exactly*
coincident, so their intersection can be skipped. Large speed-up; wrong results if the
declaration is false. → `05-boolean/01`

**Handle** — `opencascade::handle<T>` / `occ::handle<T>` / the `Handle(T)` macro. An intrusive
refcounted pointer with the counter in `Standard_Transient`. **No weak pointers.**
→ `01-foundation/01`

**Location** (`TopLoc_Location`) — A placement, stored as an immutable LISP-style list of
(datum, integer power) terms rather than a matrix, so composition and comparison are cheap and
structure is shared. → `01-foundation/06`

**MultiLine** — A set of curves (one 3D, several 2D) fitted **simultaneously with one shared
parametrisation**. What makes intersection edges come out `SameParameter`-clean.
`AppDef_MultiLine`. → `12-theory/05`

**Natural restriction** — A face bounded exactly by its surface's own parametric bounds, so
its wires are redundant. `BRep_TFace::myNaturalRestriction`. → `02-modeling-data/02`

**Pave / pave block** — A pave is `(vertex, parameter on an edge)`; a pave block is the piece
of edge between two adjacent paves. Booleans represent future edge splits numerically as pave
blocks and only materialise real edges at the end. → `05-boolean/02`

**PCurve** — A 2D curve in a surface's `(u,v)` domain, giving an edge's position on a
particular face. An edge has one per adjacent face (two for a seam). → `02-modeling-data/11`

**Rolling ball** — The model of a constant-radius fillet: the surface swept by a ball of
radius `r` in contact with both supports. → `12-theory/09`

**SameParameter** — The invariant `dist(C3d(t), S(Cuv(t))) ≤ tol(edge)` for all `t`, using the
**same** `t` on both. Nearly every algorithm assumes it. `BRepLib::SameParameter` restores it,
by reapproximating or by raising the tolerance. → `12-theory/02`

**SameRange** — All of an edge's representations agree on `[first, last]`.

**Seam edge** — On a periodic surface, the edge appearing twice in one wire with two pcurves
(at `u = 0` and `u = 2π`). `BRep_CurveOnClosedSurface`; `BRep_Tool::IsClosed(E, F)`.
→ `02-modeling-data/11`

**Shape triple** — `(TShape*, TopLoc_Location, TopAbs_Orientation)`. The `TShape` is shared;
location and orientation are per-reference. The basis of instancing. → `02-modeling-data/01`

**Shrunk range** — An edge's parameter range with the ends removed by enough to escape its
vertices' tolerance spheres. All boolean interference tests use it, to avoid reporting the
already-known endpoint contacts. `IntTools_ShrunkRange`. → `05-boolean/03`

**Spine** — The guide curve of a sweep or fillet. For a fillet, the locus of the rolling
ball's centre; represented by `ChFiDS_Spine` (the real edge chain, C0) plus `ChFiDS_ElSpine`
(a smooth C2 approximation used for marching). → `08-fillets-features/01`

**Stripe** (`ChFiDS_Stripe`) — One band of fillet surface generated along one spine.

**TShape** — `TopoDS_TShape`: the shared topological node holding children and flags, with no
location or orientation of its own and **no parent pointers**. `BRep_TVertex/TEdge/TFace` are
the geometry-bearing subclasses. → `02-modeling-data/01`

**Tolerance** — Per-entity, not global. Vertex = a sphere; edge = a pipe around its 3D curve;
face = a thickened surface. Grows upward: `tol(vertex) ≥ tol(edge) ≥ tol(face)`.
Only ever increases under operations, which is why models degrade. → `12-theory/02`

**Transition** — Whether an intersection enters or leaves, and whether contact is transversal
or tangential (`IntSurf_Transition`, `IntRes2d_Transition`). What booleans actually consume;
the intersection curve alone is not enough. → `04-intersection/01`

**Trihedron law** — The rule assigning an orientation frame to each point of a sweep's spine.
Frenet flips at inflections, so `GeomFill_CorrectedFrenet` (rotation-minimising) is the
default. → `07-construction/02`

**UID** (`BRepGraph_UID`) — `(Kind, Counter)` generation-aware persistent identity surviving
compaction and reordering. Contrast `NodeId`, the runtime address. → `02-modeling-data/08`

**Unify same domain** — Merge neighbouring faces/edges lying on coincident
surfaces/curves. `ShapeUpgrade_UnifySameDomain`. The standard cleanup after a boolean or an
import fragments a face. → `09-healing/04`

**Walking line** (`IntPatch_WLine`) — An intersection line represented as a marched sequence of
points, as opposed to a `GLine` (an exact conic) or an `ALine` (an analytic curve).
→ `04-intersection/01`

## French terms in the source

The codebase carries its Matra Datavision origins. Common ones:

| Term | Meaning |
|---|---|
| `flèche` / `fleche` | sagitta, deflection |
| `pas` | step |
| `maillage` | meshing |
| `affinage` | refinement |
| `PasTropGrand` | "step too big" |
| `PointConfondu` | "coincident point" |
| `ArretSurPoint` | "stop at point" |
| `cheminement` | path-following, marching |
| `loi` | law (as in evolution law) |
| `corde` | chord |
| `Deboucle` | "unloop" (`BRepOffset_Tool::Deboucle3D`) |
| `Bissec` / `bissectrice` | bisector |
