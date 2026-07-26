# Draw, the Test Suite, and GTests

Three ways to run and observe OCCT code. All three are more useful for *understanding* the
kernel than they first appear.

## Draw — the Tcl harness

`DRAWEXE` is a Tcl interpreter with OCCT commands bolted on. It is the kernel's REPL, and the
fastest way to try something without writing C++.

```tcl
pload MODELING VISUALIZATION

box b 10 20 30
cylinder c 5
pcylinder pc 5 40
bcut result b pc              ;# boolean cut
checkshape result             ;# BRepCheck_Analyzer
whatis result
nbshapes result               ;# counts per type
incmesh result 0.1            ;# BRepMesh_IncrementalMesh
save result out.brep          ;# BRepTools::Write
```

Command families worth knowing:

| Prefix / command | What |
|---|---|
| `box`, `cylinder`, `sphere`, `torus`, `pcone`, `wedge`, `halfspace` | `BRepPrimAPI` |
| `bcut`, `bfuse`, `bcommon`, `bsection` | old boolean API |
| `bop`, `bopcut`, `bopfuse`, `bopcommon`, `bopcheck`, `bfuzzyvalue`, `bglue` | `BOPAlgo` — the modern engine, with the options exposed |
| `bopcurves` | **face/face intersection with diagnostics** — invaluable for debugging booleans |
| `blend`, `chamf`, `fillet`, `mkevol`, `updatevol` | `BRepFilletAPI` |
| `offsetshape`, `offsetcompshape`, `thickshell` | `BRepOffsetAPI` |
| `prism`, `revol`, `pipe`, `mksweep`/`addsweep`/`buildsweep`, `thrusections` | sweeps and lofts |
| `checkshape`, `checksection`, `checkdiff`, `tolerance`, `settolerance` | validity and tolerance inspection |
| `fixshape`, `fixsmall`, `unifysamedom`, `sameparameter`, `encoderegularity` | healing |
| `incmesh`, `tessellate`, `trinfo`, `mesh` | meshing |
| `intersect`, `2dintersect`, `extrema`, `proj`, `projponf` | geometric queries |
| `explode`, `nbshapes`, `whatis`, `dump`, `nexplode` | inspection |
| `hlr`, `hlrin3d`, `showhlr` | hidden line removal |
| `restore`, `save`, `binrestore`, `binsave` | `.brep` / binary I/O |
| `readstep`, `writestep`, `readiges`, `writeiges` | data exchange |

The full reference is `dox/user_guides/draw_test_harness/draw_test_harness.md`, and it is
long and good.

**Why it matters for reading the source:** every Draw command is a thin wrapper in
`src/Draw/TK*/` calling one API class. Finding the command that does what you want, then
reading its implementation, is often the shortest route to the right API call. Look in
`src/Draw/TKTopTest/BRepTest/`, `TKGeomTest/GeomliteTest/`, `TKBO/BOPTest/`.

## The Tcl test suite

`tests/` contains several thousand scripts organised by area:

```
tests/boolean/       tests/blend/      tests/chamfer/     tests/offset/
tests/heal/          tests/mesh/       tests/hlr/         tests/geometry/
tests/lowalgos/      tests/perf/       tests/bugs/        tests/de/  ...
```

Each grid directory has a `begin`/`end` pair and per-case scripts. `tests/bugs/` is organised
by the original bug tracker's module and issue number.

Two uses:

1. **As specification.** When a header's `//!` comment is ambiguous, the tests say what the
   algorithm is actually expected to do. `tests/lowalgos/` in particular exercises the
   intersection and extrema primitives directly.
2. **As a reproduction corpus.** `tests/bugs/modalg_*/` is a large collection of shapes that
   historically broke booleans — the best source of hard inputs if you are testing your own
   code.

Run with `testgrid` / `test <grid> <case>` inside `DRAWEXE`.

## GTests — the new unit tests

Every toolkit now has a `GTests/` directory, colocated with the source:

```
src/FoundationClasses/TKMath/GTests/     ~116 files, 45 kLOC
src/ModelingData/TKBRep/GTests/          ~60 files
src/ModelingData/TKG3d/GTests/           ~45 files
src/ModelingAlgorithms/TKBO/GTests/      ...
```

Enable with `-DBUILD_GTEST=ON`.

**These are the best executable documentation in the tree.** A file like
`BSplCLib_Test.cxx` or `math_GlobOptMin_Test.cxx` shows exact usage, expected values, and
edge cases, in ordinary C++ with no Tcl indirection. When migrating from `math_*` to the new
`Math*` packages, the side-by-side test files (`math_GlobOptMin_Test.cxx` next to
`MathOpt_GlobOpt_Test.cxx`) give you the API mapping directly.

If you are learning a package, read its GTests before its `.cxx` files.

## Debugging aids inside the library

| Facility | Use |
|---|---|
| `DumpJson(ostream, depth)` | Present on most major classes. Dumps geometry/topology state as JSON. Genuinely useful. |
| `BRepTools::Dump(shape, ostream)` | Human-readable shape dump. |
| `BRepTools::Write(shape, "file.brep")` | Save any intermediate shape and inspect it in Draw. **The single most effective debugging technique** — dump the inputs and outputs of the failing step and look at them. |
| `Message_Report` / `HasErrors()` / `DumpErrors()` | Structured diagnostics on BOP and API algorithms. |
| `Message_AttributeMeter` | Timing and memory per alert. |
| `OSD::SetSignal()` + `OCC_CATCH_SIGNALS` | Convert SIGSEGV/SIGFPE to `Standard_Failure`. Note this makes crashes *harder* to debug in a debugger; disable when you want the real stack. |
| `Draw` visualisation of intermediate shapes | `bopcurves`, `2dintersect`, `extrema` print the actual computed values. |
