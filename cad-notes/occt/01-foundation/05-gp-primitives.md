# `gp` — Geometric Primitives

`src/FoundationClasses/TKMath/gp/`

The value-type layer. **No heap, no handles, no virtuals, no tolerance.** These are the
structs that everything else is written in terms of. ~40 classes, all trivially copyable.

## The three tiers

### 1. Raw algebra

| Class | Contents |
|---|---|
| `gp_XY`, `gp_XYZ` | Bare coordinate triples with full vector algebra (`Dot`, `Cross`, `CrossCross`, `DotCross`, `Normalize`, `Multiplied`, …). **No geometric meaning** — this is the tier where you do arithmetic. |
| `gp_Mat2d`, `gp_Mat` | 2×2 / 3×3 matrices. `Determinant`, `Invert`, `Transpose`, `Power`. |
| `gp_Quaternion` | Rotation as a quaternion. Converts to/from `gp_Mat`, axis-angle, and Euler sequences (`gp_EulerSequence` covers all 24 conventions + the intrinsic/extrinsic distinction). `gp_QuaternionSLerp`/`NLerp` for interpolation. |

### 2. Geometric points, vectors, directions

| Class | Meaning |
|---|---|
| `gp_Pnt`, `gp_Pnt2d` | A **point**. Transforms with translation. |
| `gp_Vec`, `gp_Vec2d` | A **free vector**. Transforms without translation. |
| `gp_Dir`, `gp_Dir2d` | A **unit** vector. Constructor normalises and throws `gp_VectorWithNullMagnitude` if the input is degenerate. Transforms without translation *and* without scale. |

The distinction is not decorative: `gp_Trsf::Transforms()` behaves differently for each, and
mixing them up produces silently wrong results under non-identity placements. `gp_Dir`
additionally guarantees magnitude 1, which lets downstream code skip normalisation in hot loops.

### 3. Placements ("axis placements")

This is the idea that makes the rest of `gp` compact: **a shape is defined by intrinsic
parameters plus a coordinate system.**

| Class | What it is |
|---|---|
| `gp_Ax1` | Point + direction. An **axis**. |
| `gp_Ax2` | Point + main direction (Z) + X direction; Y is derived. Always **right-handed**. |
| `gp_Ax3` | Like `gp_Ax2` but carries a **handedness flag** — can be left-handed ("indirect"). |
| `gp_Ax2d`, `gp_Ax22d` | 2D analogues. |

`gp_Ax2` vs `gp_Ax3` matters: surfaces use `gp_Ax3` so that a mirrored surface can keep the
same parametrisation formula with a flipped sense, rather than needing a different class.
`Direct()` tells you which.

### 4. Analytic shapes

Each is (intrinsic parameters) + (a placement):

- Curves: `gp_Lin`, `gp_Circ`, `gp_Elips`, `gp_Hypr`, `gp_Parab` and `*2d` twins.
- Surfaces: `gp_Pln`, `gp_Cylinder`, `gp_Cone`, `gp_Sphere`, `gp_Torus`.

They are **unbounded and unparametrised as far as the class is concerned**. Evaluation is a
free function elsewhere: `ElCLib`/`ElSLib` (next note). This separation is why `gp` has no
dependencies and compiles instantly.

Note `gp_Cone`'s half-angle **may be negative**, and `gp_Hypr` represents *one branch*.

## Transformations

```
gp_Trsf   ⊂ gp_GTrsf
gp_Trsf2d ⊂ gp_GTrsf2d
```

- **`gp_Trsf`** — rigid motion + uniform scale: translation, rotation, mirror (point/axis/plane),
  scale. Internally a 3×3 matrix + translation vector + a scale factor. It carries a
  `gp_TrsfForm` tag (`gp_Identity`, `gp_Translation`, `gp_Rotation`, `gp_PntMirror`,
  `gp_Ax1Mirror`, `gp_Ax2Mirror`, `gp_Scale`, `gp_CompoundTrsf`, `gp_Other`) so that
  composition and application can take fast paths and so callers can ask "is this a pure
  translation?".
- **`gp_GTrsf`** — general affine: arbitrary 3×3 + translation. Covers non-uniform scale and
  shear. **A `gp_GTrsf` cannot be stored in a `TopLoc_Location`**, which is why
  `BRepBuilderAPI_GTransform` must rebuild geometry while `BRepBuilderAPI_Transform` can
  usually just change locations.

The `Form()` tag is load-bearing for performance: `TopLoc_Location` composition, `Geom`
transformation and BRep traversal all check for `gp_Identity` first.

`gp_TrsfNLerp` interpolates transformations (decomposing into translation + quaternion + scale).

## `gp::` free functions

`gp.hxx` itself provides canonical constants: `gp::Origin()`, `gp::DX()/DY()/DZ()`,
`gp::XOY()/ZOX()/YOZ()`, `gp::Origin2d()`, `gp::DX2d()`, `gp::OX()` etc. Use these rather than
constructing them — they are `static const` singletons.

`gp::Resolution()` returns `RealSmall()` — the magnitude below which a vector is considered
null *by `gp` itself* (as opposed to `Precision::Confusion()`, which is the modelling-level
answer). `gp_Dir` and `IsParallel`/`IsNormal` use it.

## Reading tips

- Everything is `inline` in `.lxx` files. `gp_Pnt.hxx` + `gp_Pnt.lxx` is the whole story.
- `IsEqual(other, tol)` on points takes a **linear** tolerance; `IsParallel/IsNormal/IsOpposite`
  on directions take an **angular** one. Passing `Precision::Confusion()` to an angular check
  is a common bug (it's 10⁵× looser than `Precision::Angular()`).
- `gp_Pnt::Transform(trsf)` mutates in place; `Transformed(trsf)` returns a copy. This
  `Xxx`/`Xxxed` pair convention holds across the whole library (`Reverse`/`Reversed`,
  `Multiply`/`Multiplied`, `Normalize`/`Normalized`).
