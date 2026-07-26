# `TKernel` Support Packages — Message, OSD, TCollection, Quantity, Units

Everything in `TKernel` that isn't `Standard`, `NCollection` or `Precision`. Skim-level; none
of it is geometrically interesting, but two of them (progress and messages) show up in every
algorithm signature.

## `Message` — diagnostics and progress

Two independent mechanisms sharing a package.

### Progress indication

The design problem: a deep call tree where no level knows how much work the levels below will
do. OCCT's answer is a **hierarchy of scopes each owning a share of its parent's range.**

```cpp
void Outer(const Message_ProgressRange& theRange)
{
  Message_ProgressScope aPS(theRange, "outer", 3);   // 3 steps
  StepA(aPS.Next());        // Next() yields a Message_ProgressRange = 1/3 of aPS
  if (!aPS.More()) return;  // user pressed cancel
  StepB(aPS.Next(2));       // 2/3
}
```

- `Message_ProgressIndicator` — abstract; the GUI/CLI implements `Show()` and `UserBreak()`.
  Global scale is always 0→1.
- `Message_ProgressScope` — a named sub-range with N steps. `Next()` returns a
  `Message_ProgressRange` for the child.
- `Message_ProgressRange` — an RAII token representing "this slice of progress". Advances its
  parent on destruction. Passing it by value is how it moves down the stack.
- `Message_LazyProgressScope` — throttled variant; avoids GUI updates in tight loops.
- `Message_ProgressSentry` — deprecated older spelling.

**Every long-running OCCT algorithm now takes a trailing
`const Message_ProgressRange& = Message_ProgressRange()` argument.** That's why so many
signatures have a mysterious defaulted last parameter.

Cancellation propagates by `aPS.More()` returning false — algorithms are expected to poll it.

### Messages and alerts

- `Message_Messenger` + `Message_Printer{OStream,SystemLog,ToReport}` — a `Gravity`-tagged
  (`Trace/Info/Warning/Alarm/Fail`) text sink. `Message::DefaultMessenger()` is the global.
- `Message_Msg` + `Message_MsgFile` — parameterised messages loaded from resource files, keyed
  by string. Used by the healing and data-exchange stacks for translatable diagnostics.
- `Message_Alert` / `Message_AlertExtended` / `Message_Report` — **structured** diagnostics.
  An alert is a typed object (not a string) that can carry attributes: a shape, a stream, timing
  and memory metrics (`Message_AttributeMeter`). `Message_Report` collects them by gravity and
  merges duplicates. This is the mechanism behind `BRepAlgoAPI_Algo::HasErrors()`/`DumpErrors()`
  and `BOPAlgo_Alert*`.
- `Message_Algorithm` — base class giving an algorithm an `ExecStatus` bitmask of
  `Message_Status` flags (`Done1..Done32`, `Warn1..`, `Fail1..`). The **shape healing stack is
  built on this** — `ShapeFix_*::Status(ShapeExtend_Status)` reads these bits.

## `OSD` — operating system dependencies

Portability layer: `OSD_File`, `OSD_Directory`, `OSD_Path`, `OSD_Process`, `OSD_Environment`,
`OSD_Thread`, `OSD_Timer`, `OSD_Chronometer`, `OSD_MemInfo`, `OSD_SharedLibrary`,
`OSD_PerfMeter`, `OSD_Parallel` (a `tbb`-or-`std::thread` abstraction over parallel `for`).

Two things you actually need:

- **`OSD::SetSignal()`** — installs the handlers that convert SIGSEGV/SIGFPE into
  `Standard_Failure`. Without it, `OCC_CATCH_SIGNALS` does nothing.
- **`OSD_Parallel::For(begin, end, functor, isNoParallel)`** — how OCCT parallelises.
  `BRepMesh`, BOP and `BRepGraph` population all go through it. Backed by TBB when built with
  it, otherwise a thread pool.

## `TCollection` / `TShort` — strings

`TCollection_AsciiString` (8-bit) and `TCollection_ExtendedString` (UTF-16). Refcounted-ish,
1-based indexing, `TCollection_HAsciiString` for the handle version. `TShort` holds the
short-real array typedefs.

Modern code prefers `NCollection_UtfString`/`std::string` at boundaries, but the whole
data-exchange and OCAF layer is `TCollection_`-based, so it isn't going anywhere.

## `Quantity` — physical quantities and colour

`Quantity_Color`, `Quantity_ColorRGBA`, `Quantity_NameOfColor` (visualization), plus
`Quantity_Date`, `Quantity_Period`. Mostly used above the kernel.

## `Units` / `UnitsAPI` / `UnitsMethods`

A units-of-measure conversion engine driven by resource files (`Units.dat`, `Lexi_Expr.dat`).
Used by STEP/IGES import to normalise incoming units. `UnitsMethods::GetCasCadeLengthUnit()`
is the global "what is 1.0 in this session" setting — worth knowing about, because it is
consulted by data exchange but *not* by the geometry kernel, which is unit-agnostic.

## `Storage` / `FSD` / `Plugin` / `Resource`

- `Resource_Manager` — the `.dat`/resource-file reader used by `Units`, `Message_MsgFile`,
  `ShapeProcess` and the data-exchange configuration. Alive and used.
- `Storage`, `FSD` — the legacy persistence framework (schema-driven object serialisation).
  Superseded by OCAF's binary/XML drivers. Ignore.
- `Plugin` — GUID-keyed dynamic loading, used by OCAF drivers.
