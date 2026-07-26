# cad-notes

In-depth notes on CAD kernels and related technology — architecture and computational geometry,
read from source.

The aim is to make a large kernel understandable without reading all of it: what the layers
are, what each one is responsible for, which data-structure decisions are load-bearing, what
the underlying mathematics is, and where the design is weak.

## Contents

| Directory | Subject |
|---|---|
| [`occt/`](occt/) | **Open CASCADE Technology** — the geometry kernel (`FoundationClasses`, `ModelingData`, `ModelingAlgorithms`), read from `master` @ `37dd5686` (8.0.1.dev, July 2026). ~80 notes. |

Start at [`occt/README.md`](occt/README.md).

## Scope

Covered: geometry representation, topology, intersection, booleans, approximation, offsets,
blending, healing, meshing, and the numerical methods underneath.

Not covered: visualization, application frameworks, data-exchange format parsing, GUI
integration, and code that has been superseded — except where superseded code is still
load-bearing, in which case it is documented as such and the dependency is named.
