# `PLib`, `BSplCLib`, `BSplSLib`, `Convert` — the Spline Core

`src/FoundationClasses/TKMath/{PLib,BSplCLib,BSplSLib,Convert}/`

This is the numerical heart of OCCT's free-form geometry. `Geom_BSplineCurve` and
`Geom_BSplineSurface` are thin data holders; **all the actual mathematics is here**, as static
functions on flat arrays.

## The layering trick

The design that makes this tractable:

```
BSplSLib   (surfaces)   ──uses──►  BSplCLib   (curves)   ──uses──►  PLib   (polynomials)
```

and, orthogonally, **rationality is handled by dimension lifting**:

> A rational 3D curve with weights `w` is processed as a **non-rational 4D curve** with poles
> `(w·x, w·y, w·z, w)`, then divided through at the end.

So `BSplCLib`'s core is a set of "multi-dimensional" routines that operate on
`double*` + `Dimension`, and the 2D/3D/rational entry points are wrappers that
(a) pack poles into a working array, (b) call the multi-dim routine, (c) unpack.
`BSplSLib` does the same one level up, treating a surface row/column as a curve.

Once you know this, the enormous overload sets in `BSplCLib.hxx` collapse into about ten
actual algorithms.

## `PLib` — polynomial layer

Basis operations on polynomial (Taylor / Bernstein) coefficient arrays:

- `EvalPolynomial`, `NoDerivativeEvalPolynomial`, `EvalPoly2Var` — Horner evaluation.
- `EvalLagrange`, `EvalCubicHermite`, `HermiteCoefficients` — interpolation bases.
- `Bin(n,k)` — binomial coefficients (cached table).
- `CoefficientsPoles` / `PolesCoefficients` — **Bernstein ↔ power basis** conversion, i.e.
  Bezier poles ↔ polynomial coefficients. This is how OCCT crosses between "control points"
  and "coefficients" views.
- `Trimming`, `UTrimming`, `VTrimming`, `RationalDerivative`, `SetPoles`/`GetPoles`.
- `JacobiParameters`, `NivConstr`, `EvalLength` — support for the Jacobi-polynomial-based
  approximation used by `AppDef`/`AdvApp2Var`.
- `NoWeights()` returns `nullptr` — the sentinel meaning "non-rational". You will see
  `PLib::NoWeights()` and `BSplCLib::NoWeights()` passed constantly.

## `BSplCLib` — B-spline curve library

### Knot representation — read this carefully

OCCT stores knots in **compressed form**: an array of *distinct* knot values plus an array of
*multiplicities*. Most B-spline literature (and most other kernels/formats, including STEP and
IGES) uses the **flat knot sequence** with repeats.

```
Knots  = [0, 1, 2, 3]      Mults = [4, 1, 1, 4]      Degree = 3
KnotSequence (flat) = [0,0,0,0, 1, 2, 3,3,3,3]
```

Conversion: `KnotSequence()`, `KnotSequenceLength()`, `Knots()`, `KnotsLength()`.
Getting this wrong is the classic source of off-by-one bugs when importing/exporting.

Pole count rule: `NbPoles(Degree, Periodic, Mults)`. For non-periodic,
`nbPoles = sum(mults) - degree - 1`.

Helpers: `FirstUKnotIndex`/`LastUKnotIndex` (which knot indices bound the *curve*, as opposed
to the knot array), `FlatIndex`, `MaxKnotMult`/`MinKnotMult`, `KnotForm`
(`BSplCLib_Uniform`/`NonUniform`/`QuasiUniform`/`PiecewiseBezier`), `MultForm`,
`KnotAnalysis` → `GeomAbs_BSplKnotDistribution`. The knot-form classification exists so
evaluation can take a fast path (uniform knots ⇒ span index by division rather than search).

### Span location

`Hunt()` — bisection search in a monotone array. `LocateParameter()` — the same, plus
periodic normalisation and the "which span does this parameter belong to" convention at
boundaries. Every evaluation starts here, and in profiling this is often the hot spot; it's
why `GeomGridEval` exists (amortise span location over a whole grid).

### Evaluation and the de Boor family

- **`Eval(U, Degree, Knots, Dimension, Poles)`** — the basic de Boor evaluation.
- **`BoorScheme`** — full de Boor triangle, producing all intermediate levels. Needed for
  splitting, not just evaluation.
- **`AntiBoorScheme`** — the *inverse*: given the triangle, recover the poles. This is how
  **knot removal** is decided: run the anti-Boor scheme and see whether the result is
  consistent within tolerance.
- **`Bohm`** — Böhm's algorithm: computes the derivatives of all orders at a parameter by
  converting the local span to Taylor form. Faster than repeated de Boor for `DN`.
- `BuildKnots`, `BuildEval`, `BuildBoor`, `BoorIndex`, `PoleIndex`, `GetPole` — the
  "gather the local `degree+1` poles and knots into a scratch array" plumbing. `LocalD0..D3`,
  `LocalDN`, `LocalMatrix` operate on a single span without touching the full arrays.
- `D0/D1/D2/D3/DN` — the public entry points, in 2D/3D × rational/non-rational.
- `CacheD0..D3`, `BuildCache`, `PolesCoefficients` — a **span cache**: converts the current
  span to power-basis coefficients so repeated evaluation inside one span is pure Horner.
  `Geom_BSplineCurve` historically kept such a cache; the modern equivalent is `GeomGridEval`.

### Structural editing (all pure array manipulation)

| Function | Notes |
|---|---|
| `InsertKnot`, `InsertKnots`, `PrepareInsertKnots` | Boehm knot insertion. `Prepare*` sizes the output arrays first — the two-phase "ask how big, then do it" pattern is everywhere in OCCT. |
| `RemoveKnot` | Returns `false` if removal would exceed the given tolerance. Built on `AntiBoorScheme`. |
| `IncreaseDegree`, `IncreaseDegreeCountKnots` | Degree elevation. |
| `RaiseMultiplicity` | |
| `Trimming`, `PrepareTrimming` | Extract a sub-curve exactly (insert knots to full multiplicity at the bounds, then slice). |
| `Unperiodize`, `PrepareUnperiodize` | Convert periodic → clamped. **Many algorithms silently require non-periodic input**; this is how they get it. |
| `Reverse`, `Reparametrize` | |
| `Resolution` | The parametric-tolerance-for-a-3D-tolerance estimate, from the pole polygon (`max |ΔP| · degree / Δknot`). Feeds `Precision::Parametric`. |
| `Interpolate`, `BuildSchoenbergPoints`, `EvalBsplineMatrix`, `FactorBandedMatrix` | Global interpolation: build the banded collocation matrix, LU-factor it in band form. Used by `GeomAPI_Interpolate`. |
| `MovePoint`, `MovePointAndTangent` | Local shape editing — solve for pole displacement that moves a point on the curve to a target. |
| `Solves`, `TangExtendToConstraint` | Extension with continuity constraints. |

### `BSplCLib_EvaluatorFunction`

An abstract "evaluate this thing at U" callback, so that the cache-building and
approximation machinery can be driven by something that isn't literally a B-spline
(e.g. an offset curve, a law function).

## `BSplSLib` — B-spline surface library

Same API shape in two directions: `Poles` is an `NCollection_Array2<gp_Pnt>` with **rows = U,
columns = V**. Separate `UDegree/VDegree`, `UKnots/UMults`, `VKnots/VMults`,
`URational/VRational`, `UPeriodic/VPeriodic`.

Everything is implemented by applying `BSplCLib` along one direction with the other direction's
poles carried as extra dimensions — e.g. evaluating a surface = evaluate `nbVPoles` curves in U
(cheaply, as a `3*nbV`-dimensional curve), then one curve in V.

Notable additions beyond the curve case:

- `Iso` — extract an isoparametric curve as a real B-spline curve.
- `BuildCache`/`CacheD0..D2` — 2D span cache.
- `ComputeNormal` — surface normal including the **degenerate case**, where `Su × Sv = 0`
  (poles of a sphere, apex of a cone). Delegates the hard part to `CSLib`.
- `Interpolate` — tensor-product interpolation (interpolate in U, then in V).
- `PolesCoefficients` — Bezier patch ↔ polynomial coefficients.
- `MovePoint`, `Resolution`, `Unperiodize`, `Trimming`, `IncreaseDegree`, `InsertKnots`,
  `RemoveKnot` — direction-parameterised versions of the curve ones.

## `Convert` — exact conic → NURBS

Analytic conics and elementary surfaces are **exactly** representable as rational B-splines.
`Convert` does that, and the class headers state each parametrisation explicitly.

- Curves: `Convert_CircleToBSplineCurve`, `EllipseToBSplineCurve`, `HyperbolaToBSplineCurve`,
  `ParabolaToBSplineCurve`, all deriving from `Convert_ConicToBSplineCurve`.
  `Convert_ParameterisationType` selects among the classic rational circle parametrisations
  (`Convert_TgtThetaOver2`, `..._3`, `..._4`, `Convert_QuasiAngular`, `Convert_RationalC1`,
  `Convert_Polynomial`), which trade off pole count against parameter-speed uniformity.
  This choice is visible downstream: a "circle" converted one way meshes differently from
  another.
- Surfaces: `Convert_CylinderToBSplineSurface`, `ConeToBSplineSurface`,
  `SphereToBSplineSurface`, `TorusToBSplineSurface`, via
  `Convert_ElementarySurfaceToBSplineSurface`. All require a **bounded** parameter range.
- `Convert_CompBezierCurvesToBSplineCurve` (+ 2D twin) — join a chain of Bezier segments into
  one B-spline, raising continuity where the joints allow. Heavily used by the intersection
  and approximation code, which produces piecewise-Bezier output.
- `Convert_CompPolynomialToPoles`, `Convert_GridPolynomialToPoles` — polynomial pieces → B-spline.

Note the direction: this package converts **analytic → NURBS**. The reverse ("is this NURBS
actually a cylinder?") is `GeomConvert`/`ShapeAnalysis`/`ShapeCustom` territory in
`TKGeomBase`/`TKShHealing`.

## References the headers cite

- W. Böhm, *A survey of curve and surface methods in CAGD*, CAGD 1 (1984)
- W. Böhm, *On de Boor-like algorithms and blossoming*, CAGD 5 (1988)
- R. N. Goldman, *Blossoming and knot insertion algorithms for B-spline curves*
- G. Farin, *Curves and Surfaces for CAGD: A Practical Guide*
- H. Giaume (Peugeot SA), *Modélisation des surfaces en CAO*
