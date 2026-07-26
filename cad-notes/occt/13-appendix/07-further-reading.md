# Further Reading

## Cited by the OCCT headers themselves

These appear in `//!` comments, mostly in `BSplCLib`, `BSplSLib`, `PLib`, `math` and
`GeomFill`:

- W. Böhm, *A survey of curve and surface methods in CAGD*, CAGD 1 (1984).
- W. Böhm, *On de Boor-like algorithms and blossoming*, CAGD 5 (1988).
- R. N. Goldman, *Blossoming and knot insertion algorithms for B-spline curves*.
- G. Farin, *Curves and Surfaces for Computer Aided Geometric Design: A Practical Guide*.
- H. Giaume (Peugeot SA), *Modélisation des surfaces en CAO*.
- Press et al., *Numerical Recipes* — the source of most of the `math` package
  (`math_Recipes.hxx` is explicit about it).
- Yu. Evtushenko, *Numerical methods for finding global extrema* — the algorithm in
  `math_GlobOptMin`.
- A. I. F. Vaz, L. N. Vicente, *A particle swarm pattern search method for bound constrained
  global optimization* — `math_PSO`.
- D. F. Watson, *Computing the n-dimensional Delaunay tessellation* — `BRepMesh_Delaun`.
- I. C. Bullard — the RNG in `math_BullardGenerator`.

## Standard references for the material in `12-theory/`

**NURBS and CAGD**
- Piegl & Tiller, *The NURBS Book* (2nd ed.). The reference for everything in
  `12-theory/01`: knot vectors, de Boor, insertion, removal, degree elevation, interpolation,
  approximation. If you read one book, this is it.
- Farin, *Curves and Surfaces for CAGD*. More geometric, less algorithmic.
- Hoschek & Lasser, *Fundamentals of Computer Aided Geometric Design*. Strong on
  approximation and on offsets/blends.

**Solid modelling and B-Rep**
- Mäntylä, *An Introduction to Solid Modeling*. The classic on Euler operators and the
  topological data structure. Useful precisely because OCCT does *not* use Euler operators —
  reading it shows what the alternative buys and costs.
- Hoffmann, *Geometric and Solid Modeling*. Good on classification, tolerance and robustness.
- Requicha & Voelcker's papers on CSG vs B-Rep, for the historical framing.

**Robustness and tolerance**
- Hoffmann, *Robustness in geometric computations* (JCISE 2001).
- Shewchuk, *Adaptive precision floating-point arithmetic and fast robust geometric
  predicates* — the exact-predicate approach OCCT does **not** take, and worth understanding
  as the contrast to the tolerance model.
- Segal & Séquin, *Consistent calculations for solids modeling* — early treatment of the
  tolerance-driven approach.

**Intersection**
- Patrikalakis & Maekawa, *Shape Interrogation for Computer Aided Design and Manufacturing*.
  The best single treatment of surface–surface intersection, marching, tangency and the
  starting-point problem — i.e. of everything in `12-theory/04`. Freely available online.
- Barnhill & Kersey, *A marching method for parametric surface/surface intersection*.
- Grandine & Klein, *A new approach to the surface intersection problem* — the
  topology-resolution-first alternative.

**Offsets and blends**
- Maekawa, *An overview of offset curves and surfaces*, CAD 31 (1999).
- Vida, Martin & Várady, *A survey of blending methods that use parametric surfaces*,
  CAD 26 (1994).

**Meshing**
- Shewchuk, *Delaunay refinement algorithms for triangular mesh generation*.
- George & Borouchaki, *Delaunay Triangulation and Meshing*.
- Cheng, Dey & Shewchuk, *Delaunay Mesh Generation*, for the surface-meshing theory
  (restricted Delaunay, the metric-tensor view that OCCT's range splitters approximate).

**Medial axis**
- Choi, Choi & Moon, *Mathematical theory of medial axis transform*, Pacific J. Math (1997) —
  relevant to `MAT`/`Bisector` and to why 2D offsetting is solvable and 3D is not.

## OCCT's own documentation

In the repository:

- `dox/user_guides/modeling_data/`, `modeling_algos/`, `shape_healing/`, `mesh/`,
  `foundation_classes/`, `boolean_operations/`.
- `dox/specification/brep_format.md` — the data model, formally.
- `dox/specification/boolean_operations/` — unusually thorough; the best official document in
  the tree.
- `dox/upgrade/` — breaking changes per release.
- The per-package `README.md`s (`BRepGraph`, `BRepGraphInc`, the seven `Math*` packages,
  `TKHelix`) — the newest and best-written docs.

Online: the OCCT documentation site, the developer portal's bug tracker (referenced by
`tests/bugs/` directory names), and the GitHub repository's issues and pull requests, which
are now the main development channel.

## Comparable systems worth looking at

For contrast rather than for use:

- **CGAL** — exact predicates, exact constructions, no tolerance model. Shows what "robust by
  construction" costs and what it cannot represent.
- **libigl / geogram** — mesh-first geometry processing; the opposite end from B-Rep.
- **Parasolid, ACIS** — commercial, closed, but their published papers and documentation
  describe different tolerance and naming designs.
- **FreeCAD** — the largest open OCCT application; its `Part`/`PartDesign` modules are a
  practical study in building persistent naming and a feature tree on top of OCCT.
- **OpenNURBS** — Rhino's geometry library. Similar NURBS core, much thinner topology layer;
  useful for seeing which parts of OCCT's complexity come from B-Rep rather than from NURBS.
