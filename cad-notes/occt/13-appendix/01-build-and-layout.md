# Build System and Repository Layout

## Repository layout

```
adm/            build administration: cmake modules, scripts, templates, vcpkg manifests
data/           test data (shapes, STEP/IGES files)
dox/            Doxygen documentation sources — see below
resources/      runtime resource files (Units.dat, message files, shape-processing configs)
samples/        example applications
src/            THE SOURCE — src/<Module>/<Toolkit>/<Package>/
tests/          Draw Tcl test suite
CMakeLists.txt
```

## `src/` structure

```
src/MODULES.cmake                     the list of modules
src/<Module>/TOOLKITS.cmake           the toolkits in that module
src/<Module>/<Toolkit>/PACKAGES.cmake the packages in that toolkit
src/<Module>/<Toolkit>/EXTERNLIB.cmake the toolkit's link dependencies  <- read this first
src/<Module>/<Toolkit>/CMakeLists.txt
src/<Module>/<Toolkit>/<Package>/FILES.cmake   the authoritative file list
src/<Module>/<Toolkit>/GTests/                 unit tests for the toolkit
```

Two rules worth internalising:

- **`FILES.cmake` is authoritative.** A `.cxx` sitting in a package directory but absent from
  `FILES.cmake` is not compiled. Orphaned files do exist.
- **`EXTERNLIB.cmake` is the fastest way to learn the layering** — see
  `00-orientation/04-dependency-map.md`, which is entirely derived from these files.

Modules: `FoundationClasses`, `ModelingData`, `ModelingAlgorithms`, `Visualization`,
`ApplicationFramework`, `DataExchange`, `Draw`. Plus `Deprecated/NCollectionAliases`, which
contains only deprecated typedef headers.

## Building

Standard CMake. A minimal geometry-kernel-only build:

```bash
cmake -B build -S . \
  -DCMAKE_BUILD_TYPE=Release \
  -DBUILD_MODULE_Visualization=OFF \
  -DBUILD_MODULE_ApplicationFramework=OFF \
  -DBUILD_MODULE_DataExchange=OFF \
  -DBUILD_MODULE_Draw=OFF \
  -DBUILD_LIBRARY_TYPE=Shared
cmake --build build -j
```

Useful options (all `BUILD_*` / `USE_*` cache variables):

| Option | Effect |
|---|---|
| `BUILD_MODULE_<Name>` | Include/exclude a whole module. |
| `BUILD_LIBRARY_TYPE` | `Shared` or `Static`. |
| `BUILD_USE_PCH` | Precompiled headers (`TKMath_pch.hxx` etc.). Significant build-time saving. |
| `BUILD_OPT_PROFILE` | `Default` or `Production`. |
| `BUILD_GTEST` / `BUILD_USE_VCPKG` | Unit tests; vcpkg dependency provisioning. |
| `USE_TBB` | Intel TBB for `OSD_Parallel`. Meaningful speed-up for BOP and meshing. |
| `USE_FREETYPE`, `USE_FREEIMAGE`, `USE_VTK`, `USE_OPENGL`, … | Visualization dependencies — all off for a kernel-only build. |
| `USE_RAPIDJSON`, `USE_DRACO` | glTF import/export. |
| `INSTALL_DIR` | |

For reading the code rather than shipping it, the kernel-only build above compiles in a few
minutes and gives you a `compile_commands.json`
(`-DCMAKE_EXPORT_COMPILE_COMMANDS=ON`) for clangd, which makes navigating the 700-package tree
enormously easier.

## Documentation

```
dox/user_guides/          the prose guides — the good ones for the kernel are:
    modeling_data/          Geom, TopoDS, BRep
    modeling_algos/         the algorithm survey
    shape_healing/
    mesh/
    foundation_classes/
    boolean_operations/     (also under specification/)
    draw_test_harness/      the Draw command reference — very useful
dox/specification/
    brep_format.md          the .brep grammar = the data model spec
    boolean_operations/     detailed BOP description
    pbr_math.md             (visualization)
dox/dev_guides/ …          contribution, debugging, upgrade notes
dox/upgrade/               the porting guide between versions — read this for API changes
```

Build the docs with `adm/scripts/gendoc` (needs Doxygen), or just read the Markdown directly —
it is mostly readable as-is.

Note the newer, better-written per-package `README.md` convention: only ~10 exist
(`BRepGraph`, `BRepGraphInc`, the seven `Math*` packages, `TKHelix`), and they cover exactly
the recently rewritten code.

## Precompiled headers

`TKMath_pch.hxx`, `TKernel_pch.hxx`, `TKBRep_pch.hxx`, `TKBool_pch.hxx`, `TKMesh_pch.hxx`
exist where the toolkit is large enough to benefit. They are also a rough indicator of which
headers are used everywhere in that toolkit.

## Version

`Standard_Version.hxx` carries `OCC_VERSION_MAJOR/MINOR/MAINTENANCE` and
`OCC_VERSION_COMPLETE`. These notes were written against `8.0.1.dev` (commit `37dd5686`).

`dox/upgrade/` documents the breaking changes per release — the place to look when code
written against 7.x stops compiling.
