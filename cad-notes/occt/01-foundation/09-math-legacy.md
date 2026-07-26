# `math` — the Classic Numerics Package

`src/FoundationClasses/TKMath/math/`

~125 files. This is the 1990s numerics layer, largely transliterated from *Numerical Recipes*
(there is literally a `math_Recipes.hxx`) and from Fortran. **It is not legacy in the sense of
being unused** — the great majority of OCCT's geometric algorithms still call it. The newer
`Math*` packages (next note) are its intended successor but adoption is partial.

## The function abstraction

Everything is driven through abstract function classes you derive from. This is the single
most important thing to recognise, because *every* OCCT algorithm that solves anything defines
a subclass of one of these:

| Base class | Signature | You override |
|---|---|---|
| `math_Function` | `f: ℝ → ℝ` | `Value(X, F)` |
| `math_FunctionWithDerivative` | | `+ Derivative(X, D)`, `Values(X, F, D)` |
| `math_MultipleVarFunction` | `f: ℝᴹ → ℝ` | `NbVariables()`, `Value(X, F)` |
| `math_MultipleVarFunctionWithGradient` | | `+ Gradient(X, G)`, `Values(X, F, G)` |
| `math_MultipleVarFunctionWithHessian` | | `+ Values(X, F, G, H)` |
| `math_FunctionSet` | `F: ℝᴹ → ℝᴺ` | `NbVariables()`, `NbEquations()`, `Value(X, F)` |
| `math_FunctionSetWithDerivatives` | | `+ Derivatives(X, D)` (the Jacobian), `Values(X, F, D)` |

**When you want to understand what an OCCT geometric algorithm actually solves, find its
`math_FunctionSetWithDerivatives` subclass and read `Value`/`Derivatives`.** That is the
equation system, stated plainly. Examples worth reading:

- `BlendFunc_ConstRad` — the blending (fillet) surface equations.
- `IntImp_Int2S` / `IntPatch_TheFunction` — surface–surface intersection point equations.
- `Extrema_FuncExtSS`, `Extrema_FuncPSNorm` — extremum conditions.
- `ProjLib_PrjFunc` — projection onto a surface.
- `IntCurveSurface_TheCSFunctionOfHInter` — curve–surface intersection.

## Vectors and matrices

`math_Vector`, `math_Matrix`, `math_IntegerVector` — 1-based, arbitrary lower/upper bounds
fixed at construction, `math_DoubleTab` backing store with a small stack buffer before it
heap-allocates. Value semantics with deep copy. Operators `+ - * /`, `Multiplied`,
`Transposed`, `Inverted`, `Determinant`, `Norm`.

Their fixed-at-construction dimension and 1-based indexing are why the newer `MathSys`
package advertises "no `math_Vector`/`math_Matrix` in the iteration loop" as a feature — the
allocations dominate for 2×2 problems.

## Linear algebra

| Class | Method |
|---|---|
| `math_Gauss` | LU (Crout) with partial pivoting; `Solve`, `Invert`, `Determinant`. |
| `math_Crout` | LDLᵀ for symmetric matrices. |
| `math_Householder` | QR least squares, `n ≥ m`. |
| `math_SVD` | Singular value decomposition; solves any `n`/`m`, handles rank deficiency. |
| `math_Jacobi` | Eigen-decomposition of real symmetric matrices. |
| `math_EigenValuesSearcher` | Symmetric *tridiagonal* eigenproblem via QR with implicit shifts. |
| `math_GaussLeastSquare` | Normal-equations least squares via LU. |

## Root finding

| Class | Method |
|---|---|
| `math_BracketedRoot` | Brent. Derivative-free, bracketed. |
| `math_BissecNewton` | Newton with bisection safeguard. **The workhorse** for 1D geometric root-finding. |
| `math_NewtonFunctionRoot` | Plain Newton, 1D. |
| `math_FunctionRoot` | Root near an initial guess, via minimisation of `f²`. |
| `math_FunctionRoots` | **All** roots in a range, by sampling + local refinement. Needs the derivative. |
| `math_FunctionAllRoots` | Roots *and* intervals where `f ≡ 0`. The "null interval" case matters for tangential geometric contact. |
| `math_FunctionSample`, `math_FunctionSetRoot` | Sampling strategy; N-equations M-unknowns root by damped Newton/least-squares. |
| `math_NewtonFunctionSetRoot` | Newton for `N = M`. |
| `math_DirectPolynomialRoots` | Closed-form real roots for degree ≤ 4. |
| `math_TrigonometricFunctionRoots` | Solves `a·cos²x + 2b·cos x·sin x + c·cos x + d·sin x + e = 0`. **This is the equation that falls out of intersecting analytic quadrics**, so it appears all over `IntAna`. |

`math_FunctionSetRoot` deserves special mention: it is the general damped-Newton solver used
by essentially every geometric intersection/extremum in OCCT, with per-variable tolerances
(`math_Vector Tolerance`) and bounds. Its convergence behaviour *is* OCCT's convergence
behaviour.

## Minimisation

`math_BrentMinimum`, `math_BracketMinimum` (1D); `math_Powell` (no gradient), `math_FRPR`
(conjugate gradient), `math_BFGS` (quasi-Newton), `math_NewtonMinimum` (Hessian);
`math_PSO` + `math_PSOParticlesPool` (particle swarm), `math_GlobOptMin`
(Evtushenko's non-uniform-mesh global optimisation — used by `Extrema_GGenExtCC` for global
curve–curve distance, and by `BRepFill_AdvancedEvolved`); `math_Uzawa` (constrained least
squares).

## Integration

`math_GaussSingleIntegration`, `math_GaussMultipleIntegration`, `math_GaussSetIntegration`,
`math_KronrodSingleIntegration`, `math_ComputeGaussPointsAndWeights`,
`math_ComputeKronrodPointsAndWeights`. Used by `GProp` (mass properties) and `GCPnts`
(arc length).

## Misc

`math_BullardGenerator` — fast RNG (used by `NCollection_UBTreeFiller`, PSO, and the
randomised starting points in global optimisation). `math_Status`, `math_NotSquare`,
`math_SingularMatrix` — status/exception types.
