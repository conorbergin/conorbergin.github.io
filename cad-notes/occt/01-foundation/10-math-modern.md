# `MathUtils` / `MathRoot` / `MathPoly` / `MathLin` / `MathOpt` / `MathSys` / `MathInteg`

`src/FoundationClasses/TKMath/Math*/`

The 2025–26 rewrite of the `math` package. **Header-only, template/functor-based, in
namespaces** (`MathRoot::`, `MathOpt::`, …) rather than virtual-inheritance classes. Each has
a `README.md`.

Status: these coexist with `math_*`. New code and rewritten hot paths use them; the bulk of
the modelling algorithms still call the old classes. Do not assume a `math_*` class is dead
because a `Math*` equivalent exists.

## Why the rewrite

Three concrete complaints about `math_*`:

1. **Virtual dispatch per function evaluation.** `math_FunctionSetRoot` calls
   `myF->Value(X, F)` through a vtable inside the innermost loop.
2. **Allocation per solve.** `math_Vector`/`math_Matrix` heap-allocate. For a 2×2 Newton
   solve — which is what surface–surface intersection and point-on-surface projection *are*,
   millions of times per model — the allocation dominates the arithmetic.
3. **No result type.** Old code signals via `IsDone()` + exceptions; new code returns a
   `Result` struct with a status enum.

The new packages take a functor by template parameter (inlinable), keep small problems in
`std::array`, and return value structs.

## `MathUtils` — the shared substrate

- `MathUtils_Types.hxx` — `Status` enums and result structs everything else returns.
- `MathUtils_Config.hxx` — solver configuration structs; shared Newton/line-search constants.
- `MathUtils_Core.hxx` — constants and small helpers.
- `MathUtils_Convergence.hxx` — the convergence predicates, centralised (absolute, relative,
  squared-norm variants). Previously every solver open-coded these.
- `MathUtils_Domain.hxx` — 1D/2D parameter-domain helpers: contains, clamp, normalise,
  equality. Directly relevant to periodic parameter handling.
- `MathUtils_Bracket.hxx` — root and minimum bracketing, including bounded variants.
- `MathUtils_Deriv.hxx` — finite-difference derivatives.
- `MathUtils_LineSearch.hxx` — Armijo/Wolfe backtracking.
- `MathUtils_Poly.hxx` — polynomial evaluation/manipulation.
- `MathUtils_Gauss.hxx`, `MathUtils_GaussKronrodWeights.hxx` — quadrature nodes/weights.
- `MathUtils_FunctorScalar.hxx`, `MathUtils_FunctorVector.hxx` — the functor concepts:
  what a type must provide (`Value`, `Derivative`, `Gradient`, `Jacobian`, …) to be used.
- `MathUtils_Random.hxx`.

## `MathRoot` — scalar roots

| Function | Requires | Convergence |
|---|---|---|
| `Newton`, `NewtonBounded` | value + derivative | quadratic |
| `Brent` | value | superlinear |
| `Bisection` | value | linear |
| `BisectionNewton` | value + derivative | quadratic, safeguarded |
| `Secant` | value | ~1.618 |
| `FindAllRoots`, `FindAllRootsWithDerivative` (`MathRoot_Multiple`) | | sampling + refinement |
| `FindAllRootsWithIntervals` (`MathRoot_All`) | | roots **and null intervals** |
| `MathRoot_Trig` | | the `a cos²x + 2b cos x sin x + c cos x + d sin x + e = 0` family |

The null-interval capability matters geometrically: tangential contact between two surfaces
produces a *continuum* of solutions, not isolated roots, and an algorithm that assumes
isolated roots will oscillate there.

## `MathPoly` — polynomial roots

`Quadratic` (and linear), `Cubic` (Cardano), `Quartic` (Ferrari) in closed form;
`Laguerre` + deflation for general degree, with `Quintic`/`Sextic`/`Octic` helpers.

Degree 4 closed form is not an optimisation detail — analytic quadric intersections
(`IntAna`) reduce to quartics, and having them exact rather than iterated is why
cylinder∩cylinder is robust in OCCT.

## `MathLin` — linear algebra

`MathLin_Gauss` (LU, solve, multi-RHS, determinant, invert), `MathLin_Crout` (LDLᵀ
symmetric), `MathLin_SVD` (+ `PseudoInverse`, `ConditionNumber`, `NumericalRank`),
`MathLin_Householder` (QR, least squares), `MathLin_Jacobi` (symmetric eigen,
`SpectralDecomposition`, `MatrixPower`, `MatrixSqrt`, `MatrixInvSqrt`),
`MathLin_LeastSquares`.

`ConditionNumber`/`NumericalRank` are new capability, not just repackaging — they let a
solver *detect* a degenerate configuration (tangency, coincidence) rather than diverge in it.

## `MathOpt` — optimisation

1D: `Brent`, `Golden`, `BrentWithBracket`.
Gradient-free N-D: `Powell`, `PSO`, `DifferentialEvolution`, `MultiStart`.
Gradient-based: `BFGS`, `L-BFGS`, `FRPR`, `Newton`.
Constrained: `Uzawa`.

## `MathSys` — nonlinear systems ← **the geometrically important one**

- `MathSys_Newton` — generic `F(X) = 0` by repeatedly solving `J·dX = -F`, any dimension,
  optional box bounds.
- `MathSys_Newton2D`, `_Newton3D`, `_Newton4D` — **specialised, allocation-free**:
  - no `math_Vector`/`math_Matrix` in the loop,
  - direct 2×2 / 3×3 solve,
  - **SVD fallback for ill-conditioned symmetric Jacobians**,
  - squared-norm convergence (no `sqrt`),
  - step limiting against wild oscillation,
  - gradient-descent fallback on a singular Jacobian,
  - Armijo backtracking line search.
  Entry points `MathSys::Solve2D()`, `MathSys::Solve2DSymmetric()`.
- `MathSys_LevenbergMarquardt` — damped least squares for overdetermined/ill-posed systems.

Why the dimensions 2/3/4 specifically:

| Problem | Unknowns |
|---|---|
| Point → surface projection | 2 (`u,v`) |
| Curve ∩ curve, curve → curve extremum | 2 |
| Curve ∩ surface | 3 (`t,u,v`) |
| **Surface ∩ surface marching step** | **4** (`u₁,v₁,u₂,v₂`) with one extra constraint |
| Surface ↔ surface extremum | 4 |

The "singular Jacobian ⇒ gradient descent, ill-conditioned ⇒ SVD" policy is precisely the
tangency-handling that the old `math_FunctionSetRoot` did badly.

## `MathInteg` — quadrature

- `MathInteg_Gauss` — fixed order, adaptive subdivision with error control, composite.
- `MathInteg_Kronrod` — Gauss–Kronrod with embedded error estimate; `KronrodAuto`,
  `KronrodSemiInfinite` `[a,∞)`, `KronrodInfinite`.
- `MathInteg_DoubleExp` — tanh-sinh / exp-sinh / sinh-sinh double-exponential, including
  variants for **known endpoint or interior singularities**.
- `MathInteg_Multiple` — N-dimensional Gauss.
- `MathInteg_Set` — vector-valued `ℝ → ℝᴺ`.

Endpoint-singularity handling matters for mass properties of surfaces with a singular
parametrisation (cone apex, sphere pole), where the classic `math_GaussSingleIntegration`
loses accuracy.

## Practical guidance

- Reading an algorithm: expect `math_*`. Reading a *recently touched* hot path: check for
  `MathSys::Solve2D`.
- Writing new code against OCCT internals: prefer `Math*`; the functor form is far less
  ceremony than deriving from `math_FunctionSetWithDerivatives`.
- The `GTests/` directory for `TKMath` contains side-by-side tests of old and new
  (`math_GlobOptMin_Test.cxx` next to `MathOpt_GlobOpt_Test.cxx`), which is the quickest way
  to see the API mapping.
