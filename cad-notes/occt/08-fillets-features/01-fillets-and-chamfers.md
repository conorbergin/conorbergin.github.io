# Fillets and Chamfers — `Blend`, `BlendFunc`, `BRepBlend`, `ChFiDS`, `ChFi3d`, `ChFi2d`

`src/ModelingAlgorithms/TKFillet/` (~90 kLOC total)

The second-hardest thing a B-Rep kernel does. The architecture is a five-layer stack, and it
is easiest to understand from the mathematics upward.

---

## The mathematical model: a rolling ball

A constant-radius fillet between two surfaces is the surface swept by a **ball of radius `r`
rolling in contact with both**. The ball's centre traces a curve — the *spine* of the blend —
and at each centre position the fillet's cross-section is the arc of the ball between the two
contact points.

So the algorithm has three parts:

1. **Solve** for the contact configuration at one parameter: given a guide parameter, find
   `(u₁,v₁)` on surface 1 and `(u₂,v₂)` on surface 2 such that the ball touches both.
   That is **4 unknowns**, and the equations are:
   - the two contact points are at distance `2r`… no — more precisely, both contact points
     are at distance `r` from a common centre, the centre lies on both surfaces' normals at
     the contact points, and the whole configuration lies in the plane normal to the guide.
2. **March** along the guide, re-solving at each step. Same structure as intersection
   marching (`04-intersection/03`).
3. **Approximate** the resulting sequence of sections into a B-spline surface, together with
   its boundary pcurves on both supports.

---

## Layer 1: `Blend` — the abstract function interfaces

Pure abstract classes stating what must be solved. All are
`math_FunctionSetWithDerivatives` subclasses, so **reading `Value()` and `Derivatives()` of a
concrete subclass gives you the exact equations.**

| Class | Contact type |
|---|---|
| `Blend_Function` | **surface / surface** — the ordinary edge fillet |
| `Blend_CSFunction` | **curve / surface** |
| `Blend_SurfRstFunction` | **surface / pcurve-on-surface** — the fillet runs into an edge of one support |
| `Blend_RstRstFunction` | **pcurve / pcurve** — both ends constrained to edges |
| `Blend_FuncInv`, `Blend_SurfCurvFuncInv`, `Blend_CurvPointFuncInv`, `Blend_SurfPointFuncInv` | **"inverse" functions** — used when the blend hits a boundary and the algorithm must solve for *where along the boundary*, i.e. swap which variable is the parameter. |
| `Blend_AppFunction` | The interface the approximator consumes. |
| `Blend_Point` | One computed section: the parameters on both supports, the point, the tangents. |

The inverse-function family is the fillet analogue of `IntImp_ConstIsoparametric`: when
marching hits a domain boundary, you re-pose the problem with a different independent
variable so the solve stays well-conditioned.

## Layer 2: `BlendFunc` — the concrete equations

The actual fillet/chamfer types, each a `Blend*Function` subclass:

| Class | Blend type |
|---|---|
| `BlendFunc_ConstRad` (+ `ConstRadInv`, `CSConstRad`) | **Constant-radius fillet.** |
| `BlendFunc_EvolRad` (+ `EvolRadInv`, `CSCircular`) | **Variable (evolving) radius** — the radius is a `Law_Function` of the spine parameter. |
| `BlendFunc_Chamfer` (+ `ChamfInv`) | **Chamfer** with two distances. |
| `BlendFunc_ChAsym` (+ `ChAsymInv`) | Asymmetric chamfer (distance + angle). |
| `BlendFunc_ConstThroat` (+ `Inv`) | Chamfer specified by throat distance. |
| `BlendFunc_ConstThroatWithPenetration` (+ `Inv`) | Throat chamfer that cuts into the material. |
| `BlendFunc_Corde` | A "chord" constraint — the section is a circular arc of given chord. |
| `BlendFunc_Tensor` | Second-derivative bookkeeping for the approximation. |
| `BlendFunc_SectionShape` | Enum of section shapes (`Rational`, `QuasiAngular`, `Polynomial`, `Linear`). Constant-radius circular sections can be represented *exactly* as rational Bezier — see `01-foundation/07` on `Convert_ParameterisationType`. |

## Layer 3: `BRepBlend` — marching and approximating

| Class | Role |
|---|---|
| `BRepBlend_Walking` | **The marcher** for surface/surface contact. Same step-control-and-deflection structure as `IntWalk_PWalking`. |
| `BRepBlend_CSWalking` | Curve/surface variant. |
| `BRepBlend_Line` | The result: an ordered sequence of `Blend_Point` sections. |
| `BRepBlend_Extremity`, `BRepBlend_PointOnRst` | Where the blend line ends — on a surface boundary, at a vertex, or free. |
| `BRepBlend_AppSurface`, `BRepBlend_AppSurf` | **Approximate the sequence of sections into a B-spline surface** plus its two boundary pcurves — the `AppBlend`/`AppDef` MultiLine machinery again. |
| `BRepBlend_AppFunc`, `AppFuncRst`, `AppFuncRstRst`, `AppFuncRoot` | Adapters feeding the walker's output to the approximator, one per contact type. |
| `BRepBlend_SurfRstConstRad`, `RstRstConstRad`, `SurfRstEvolRad`, `RstRstEvolRad`, `SurfCurvConstRadInv`, `CurvPointRadInv`, … | The concrete instantiations for each (contact type × radius law) combination. This combinatorial explosion is most of the file count. |
| `BRepBlend_BlendTool`, `HCurveTool`, `HCurve2dTool` | Static tool wrappers for the generics. |

`AppBlend_Approx` (in `TKGeomAlgo`) is the shared approximation driver.

## Layer 4: `ChFiDS` — the fillet data structure

The bookkeeping that turns "a blend surface between two faces" into "a filleted solid".

| Class | Contents |
|---|---|
| **`ChFiDS_Spine`** | The **guideline**: the chain of edges of the solid being filleted, plus the tangency information. `ChFiDS_FilSpine` adds the radius law (constant or a `Law_Function`); `ChFiDS_ChamfSpine` adds chamfer distances. |
| `ChFiDS_ElSpine` | "Elementary spine" — a smooth C2 approximation of the spine used for marching and approximation, because the real edge chain is only C0. |
| **`ChFiDS_Stripe`** | One **band** of fillet: everything generated along one spine. |
| **`ChFiDS_SurfData`** | Per-stripe-segment: the blend surface, its pcurves on both support faces, the interference data. The central record. |
| `ChFiDS_FaceInterference` | How the blend surface meets one support face — the pcurve on the face and the parameter range. |
| `ChFiDS_CommonPoint` | A point shared between two adjacent fillets and an edge — i.e. a corner. |
| `ChFiDS_CircSection` | One circular cross-section. |
| `ChFiDS_Regul` | A curve plus its two supporting faces/surfaces — the regularity records used to re-encode continuity in the result. |
| `ChFiDS_Map`, `ChFiDS_StripeMap` | Indexed maps (shape→shapes, vertex→stripes). |

## Layer 5: `ChFi3d` — the builder

`ChFi3d_Builder` (split across `ChFi3d_Builder_0.cxx` … `_6.cxx`, `_C1.cxx`, `_C2.cxx`,
`_CnCrn.cxx`, `_SpKP.cxx`, ~39 kLOC), with `ChFi3d_FilBuilder` (fillets) and
`ChFi3d_ChBuilder` (chamfers) as concrete subclasses.

What it does:

1. **Propagate the spine.** Given a seed edge, follow tangent-continuous neighbours to form
   the full chain. This is why `BRepLib::EncodeRegularity` matters — the propagation reads
   the stored edge continuity.
2. **Compute each stripe** via `BRepBlend`.
3. **Handle the corners** — where several fillets meet at a vertex. This is the bulk of the
   code and the source of most failures. Cases include: two fillets meeting (`_C1`),
   three (`_C2`), a fillet running onto a face boundary, a fillet degenerating, and the
   general "corner" case (`_CnCrn`) which builds a patch — sometimes via `GeomPlate`.
4. **Rebuild the solid**: trim the support faces to the fillet's contact curves, insert the
   fillet faces, re-sew. **This is the step that uses `TopOpeBRepDS`/`TopOpeBRepBuild`** —
   the legacy boolean data structure — which is why that 110 kLOC cannot be deleted
   (see `05-boolean/04`).

`ChFiKPart` — "known parts": closed-form fillet surfaces for the easy configurations
(plane/plane → cylinder, plane/cylinder → cone or torus, cylinder/cylinder coaxial → torus).
`ChFiKPart_ComputeData` + its many `_Fil*`/`_Chamf*` helpers. Analogous to `IntAna` in the
intersection stack: exact where possible, marching otherwise.

`FilletSurf` — a *standalone* API that computes only the fillet surfaces along an edge chain,
**without** rebuilding the solid. `FilletSurf_Builder`, `FilletSurf_InternalBuilder`,
`FilletSurf_StatusType`, `FilletSurf_ErrorTypeStatus`. Useful when you want the geometry and
will do your own topology.

## The API

```cpp
BRepFilletAPI_MakeFillet aF(aShape, ChFi3d_Rational);
aF.Add(theRadius, anEdge);                       // constant radius
aF.Add(theR1, theR2, anEdge);                    // linear evolution along the edge
aF.Add(theLaw, anEdge);                          // arbitrary Law_Function
aF.Build();
if (!aF.IsDone()) { /* aF.NbFaultyEdges(), aF.NbFaultyVertices(), aF.StripeStatus(i) */ }
```

| Class | Purpose |
|---|---|
| `BRepFilletAPI_MakeFillet` | 3D fillets on edges of a shell/solid. `ChFi3d_FilletShape` = `ChFi3d_Rational` \| `ChFi3d_QuasiAngular` \| `ChFi3d_Polynomial` selects the section representation. |
| `BRepFilletAPI_MakeChamfer` | Chamfers: by two distances, by distance+angle, symmetric or not. |
| `BRepFilletAPI_MakeFillet2d` | Fillets/chamfers on the **vertices of a planar face** (over `ChFi2d_Builder`). |
| `BRepFilletAPI_LocalOperation` | Common base with the diagnostics: `NbContours`, `NbEdges`, `NbFaultyEdges`, `NbSurf`, `Reset`, `Simulate`. |

`Simulate(i)` computes the fillet sections **without** building the shape — a cheap way to
preview or to test feasibility.

## `ChFi2d` — 2D fillets

Entirely separate and much simpler. Two implementations, and the header says to choose
deliberately:

- **`ChFi2d_Builder`** — modifies a planar *face*, filleting at vertices between its edges.
- **`ChFi2d_FilletAPI`** / `ChFi2d_FilletAlgo` — creates a fillet *edge* (an arc tangent to
  two edges) without needing a face. `ChFi2d_AnaFilletAlgo` is the analytical version,
  exact for segments and circular arcs.
- `ChFi2d_ChamferAPI` — chamfer between two linear edges.

## Why fillets fail

In rough order of frequency:

1. **Radius too large** for the local geometry — the rolling ball does not fit, or the blend
   self-intersects.
2. **Corner cases** where three or more fillets meet with incompatible radii.
3. **Missing or wrong `EncodeRegularity`** — the spine does not propagate as expected.
4. **Poor support geometry** — a support face whose surface is a badly-parametrised B-spline
   makes the 4-unknown solve ill-conditioned.
5. **The fillet running off the end of a support face**, requiring the surf/rst or rst/rst
   contact modes and their inverse functions, which are the least-exercised paths.

`aF.StripeStatus(i)` returns a `ChFiDS_ErrorStatus` naming which of these occurred.
