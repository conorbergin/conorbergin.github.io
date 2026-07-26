# Classification and Validity — `BRepClass`, `BRepClass3d`, `BRepCheck`, `BRepTopAdaptor`

Two closely related questions the kernel must answer constantly: **"where is this point
relative to this shape?"** and **"is this shape legal?"**

---

## 2D classification — `BRepClass`, `BRepTopAdaptor`, `TopClass`

### The problem

Given a `(u,v)` point and a face, is it inside the face's boundary, outside, or on it?
This is asked *millions* of times per boolean, so its cost dominates.

### The layers

- **`CSLib_Class2d`** (`TKMath`) — the primitive. Point-in-polygon with tolerance, by ray
  crossing. Operates on a *polygon*, not on curves.
- **`TopClass`** (`TKGeomAlgo`) — the generic (`.gxx`) classifier framework:
  `TopClass_FaceClassifier`, `TopClass_FClassifier`, `TopClass_SolidClassifier`. Implements
  the "shoot a ray, count and order the crossings, use the transitions to decide the state"
  logic independent of geometry types.
- **`BRepClass_FaceClassifier`** / `BRepClass_FacePassiveClassifier` /
  `BRepClass_FExplorer` / `BRepClass_Edge` / `BRepClass_Intersector` — the instantiation for
  real B-Rep faces, using exact pcurve intersections.
- **`BRepTopAdaptor_FClass2d`** — **the one that is actually used.** It discretises each wire
  of the face into a `CSLib_Class2d` polygon **once**, caches it, and then answers each query
  by polygon containment. That is the O(1)-per-query path.
  It also caches the face's UV bounds and handles periodic surfaces (a point at `u` and at
  `u + 2π` must classify identically).
- **`BRepTopAdaptor_TopolTool`** — the `Adaptor3d_TopolTool` subclass that plugs the real face
  boundary into the intersection engine (see `02-modeling-data/04-adaptors.md`). It owns an
  `FClass2d` and delegates `Classify()` to it.
- `BRepTopAdaptor_HVertex`, `BRepTopAdaptor_Tool` — supporting.

The discretisation is the accuracy limit: a wire sampled too coarsely misclassifies points
in narrow features. `BRepTopAdaptor_FClass2d`'s constructor tolerance controls it.

---

## 3D classification — `BRepClass3d`

**"Is this point inside this solid?"** — answered by **ray casting**.

```cpp
BRepClass3d_SolidClassifier aCls(aSolid);
aCls.Perform(aPnt, aTol);
TopAbs_State aState = aCls.State();     // IN / OUT / ON / UNKNOWN
```

How it works:

1. `BRepClass3d_SolidExplorer` picks a ray from the point. **Choosing the ray is the hard
   part**: it must not pass through an edge, a vertex, or tangentially along a face, because
   then the crossing count is ambiguous. The explorer tries a sequence of directions and
   retries on a degenerate hit.
2. `BRepClass3d_Intersector3d` intersects the ray with each candidate face
   (`IntCurvesFace_Intersector`), pruned by `BRepClass3d_BndBoxTree` (a `BVH`/UB-tree over
   face boxes).
3. `BRepClass3d_SClassifier` counts crossings, **using the face orientation to determine
   whether each crossing is an entry or an exit**, and takes the state at the point.
4. `BRepClass3d_SolidPassiveClassifier` is the accumulator variant used inside the generic
   `TopClass` machinery.

Special cases handled: the point coincident with a vertex or on an edge → `ON`;
infinite solids; solids with internal voids (a shell inside a shell reverses the sense).

`aCls.PerformInfinitePoint(tol)` classifies "a point at infinity", which is the standard way
to determine whether a shell's orientation makes it a solid or an infinite complement —
`BRepLib::OrientClosedSolid` and `BOPAlgo_BuilderSolid` use it.

**Cache it.** Constructing a `SolidClassifier` builds the face tree. `IntTools_Context`
exists partly to keep one per solid.

---

## Validity — `BRepCheck`

```cpp
BRepCheck_Analyzer anAna(aShape, /*GeomControls*/ true);
if (!anAna.IsValid()) { /* walk the result tree */ }
```

`BRepCheck_Analyzer` recursively applies a per-type checker and stores a `BRepCheck_Result`
per sub-shape, holding a list of `BRepCheck_Status` values. The statuses *are* the definition
of "valid shape" in OCCT, so they are worth reading as a spec:

| Checker | Representative statuses |
|---|---|
| `BRepCheck_Vertex` | `InvalidPointOnCurve`, `InvalidPointOnCurveOnSurface`, `InvalidPointOnSurface` — the stored parameter does not reproduce the vertex point within tolerance. |
| `BRepCheck_Edge` | `InvalidCurveOnSurface`, `InvalidCurveOnClosedSurface`, `InvalidSameRangeFlag`, `InvalidSameParameterFlag`, `InvalidDegeneratedFlag`, `NoCurveOnSurface`, `Multiple3DCurve`, `Invalid3DCurve`. |
| `BRepCheck_Wire` | `SelfIntersectingWire`, `NoCurveOnSurface`, `NotClosed`, `NotConnected`, `RedundantEdge`, `InvalidImbricationOfWires`, `EmptyWire`. |
| `BRepCheck_Face` | `UnorientableShape`, `NotClosed`, `IntersectingWires`, `InvalidImbricationOfWires`, `EmptyWire`, `RedundantWire`. |
| `BRepCheck_Shell` | `NotConnected`, `RedundantFace`, `UnorientableShape`, `NotClosed`. |
| `BRepCheck_Solid` | `InvalidImbricationOfShells`, `EnclosedRegion`, `NotClosed`. |

The two most informative:

- **`InvalidSameParameterFlag`** — the flag says `SameParameter` but the measured deviation
  exceeds the tolerance. Fix with `BRepLib::SameParameter`.
- **`InvalidImbricationOfWires` / `OfShells`** — the nesting (which wire is a hole in which,
  which shell is a void of which) is inconsistent. Usually means orientations are wrong.

`GeomControls` toggles the expensive geometric checks (self-intersection, curve-on-surface
deviation) as opposed to the cheap combinatorial ones. Turning it off makes the analyzer
fast but nearly useless.

### `BRepCheck` vs `BRepAlgoAPI_Check` vs `BOPAlgo_ArgumentAnalyzer`

| Tool | Checks |
|---|---|
| `BRepCheck_Analyzer` | Structural + geometric validity of one shape, per the statuses above. |
| `BOPAlgo_ArgumentAnalyzer` | Cheap screening specifically for *boolean suitability*: bad types, small edges, non-closed solids, curve-on-surface problems. |
| `BOPAlgo_CheckerSI` | **Self-intersection** — runs the boolean intersection phase of a shape against itself. Expensive and thorough. |
| `BRepAlgoAPI_Check` | The API front end combining the last two. |

`BRepCheck_Analyzer::IsValid()` passing does **not** mean a boolean will succeed —
self-intersection is not among its checks unless `GeomControls` catches it wire-locally.
Run `BRepAlgoAPI_Check` before a boolean on untrusted input.
