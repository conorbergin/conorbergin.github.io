# `ShapeFix` — Repair

`src/ModelingAlgorithms/TKShHealing/ShapeFix/` (~32 kLOC)

The fixers mirror the shape hierarchy, and the top-level one drives all the others.
Each has `FixXxxMode` flags (`-1` = decide automatically, `0` = off, `1` = on).

```
ShapeFix_Shape
 ├ ShapeFix_Solid
 │   └ ShapeFix_Shell
 │       └ ShapeFix_Face
 │           └ ShapeFix_Wire
 │               └ ShapeFix_Edge
 └ ShapeFix_Wireframe        (for shapes without faces)
```

## `ShapeFix_Edge`

The leaf. Each method targets one invariant:

| Method | Fix |
|---|---|
| `FixRemovePCurve` | Delete a pcurve that does not match its surface. |
| `FixRemoveCurve3d` | Delete an invalid 3D curve. |
| `FixAddPCurve` | **Build the missing pcurve** by projecting the 3D curve onto the face (`ProjLib`). |
| `FixAddCurve3d` | **Build the missing 3D curve** from a pcurve + surface (`GeomLib::BuildCurve3d`). |
| `FixVertexTolerance` | Enlarge the vertex tolerance so it actually covers the curve ends. |
| `FixReversed2d` | The pcurve runs the wrong way relative to the 3D curve. |
| `FixSameParameter` | Restore the `SameParameter` invariant — either by reapproximating the pcurve (`Approx_SameParameter`) or by increasing the edge tolerance. |

## `ShapeFix_Wire`

The largest and most-used fixer. Methods pair with `ShapeAnalysis_Wire`'s checks:

| Method | Fix |
|---|---|
| `FixReorder` | Reorder and reorient edges into connection order (`ShapeAnalysis_WireOrder`). |
| `FixSmall` | Remove edges shorter than `precision`, merging their vertices. |
| `FixConnected` | Force consecutive edges to share a vertex, moving/merging vertices and enlarging tolerances. |
| `FixEdgeCurves` | Batch of per-edge fixes: pcurve/curve creation, `SameParameter`, degenerate detection, seam handling. |
| `FixDegenerated` | Insert or mark degenerate edges at surface singularities. |
| `FixSelfIntersection` | **The hard one.** Split or trim edges where the wire crosses itself in UV. Uses `ShapeFix_IntersectionTool` and `ShapeFix_SplitTool`. Increases tolerances or removes loops; may fail. |
| `FixLacking` | **Insert a new edge** to bridge a gap between two consecutive edges. In UV space this is usually a straight segment; it is how gaps at seams get closed. |
| `FixClosed` | Close the wire. |
| `FixGaps3d` / `FixGaps2d` | Close small gaps by extending/reapproximating the curves rather than by tolerance. |
| `FixNotchedEdges` | Remove degenerate "notch" configurations. |
| `FixTails` | Remove spurious tail edges. |

`ShapeFix_Wireframe` (`FixSmallEdges`, `FixWireGaps`) works on wireframe shapes with no faces.

## `ShapeFix_Face`

| Method | Fix |
|---|---|
| `FixOrientation` | **Decide which wire is outer** and orient all wires consistently (outer counter-clockwise, holes clockwise, in UV). Splits the face if it turns out to contain several disjoint outer wires. |
| `FixAddNaturalBound` | If the face has no outer wire but its surface is naturally bounded (a whole sphere, say), add the natural boundary. Required for classification to work. |
| `FixMissingSeam` | Add the seam edge on a periodic surface where it was omitted. Very common with IGES data. |
| `FixSmallAreaWire` | Remove wires enclosing negligible area. |
| `FixLoopWire` | Split a wire that forms several loops. |
| `FixIntersectingWires` | Two wires of the same face crossing each other. |
| `FixSplitFace` | Split into several faces when the wires demand it. |
| `FixPeriodicDegenerated` | Degenerate-edge handling on periodic surfaces. |
| `FixWiresTwoCoincEdges` | |

Plus `ShapeFix_ComposeShell` — turn a face on a **composite surface** (a grid of patches,
`ShapeExtend_CompositeSurface`) into a shell of ordinary faces, splitting the wires at the
patch boundaries. This is the main IGES-import repair.

## `ShapeFix_Shell` and `ShapeFix_Solid`

- `ShapeFix_Shell::FixFaceOrientation` — **orient all faces of a shell consistently**, so that
  every shared edge is traversed in opposite directions by its two faces. Splits the shell if
  no consistent orientation exists (a Möbius-like configuration or genuinely disjoint parts).
  This is the manifold-consistency repair.
- `ShapeFix_Solid` — build a solid from shells, decide which shell is the outer one and which
  are voids, and orient so the volume is positive
  (`BRepGProp` / `BRepClass3d_SolidClassifier::PerformInfinitePoint`).
  `CreateOpenSolidMode` controls whether an unclosed shell may still become a solid.

## `ShapeFix_Shape` — the driver

Recursively applies the above with mode flags for each. This is what most callers use:

```cpp
ShapeFix_Shape aSfs(aShape);
aSfs.SetPrecision(1.e-4);
aSfs.SetMaxTolerance(1.e-2);
aSfs.FixFaceTool()->FixWireTool()->FixSelfIntersectionMode() = 1;  // opt in explicitly
aSfs.Perform();
TopoDS_Shape aRes = aSfs.Shape();
```

Note the nested-tool access pattern (`FixSolidTool()`, `FixShellTool()`, `FixFaceTool()`,
`FixWireTool()`, `FixEdgeTool()`) — that is how you reach the individual mode flags.

## The specialised fixers

| Class | Purpose |
|---|---|
| `ShapeFix_FixSmallFace` | Remove spot- and strip-like faces (found by `ShapeAnalysis_CheckSmallFace`) by merging them into neighbours. |
| `ShapeFix_FixSmallSolid` | Remove or merge negligible solids. |
| `ShapeFix_EdgeConnect` | Rebuild edges to share new vertices — reconnection at scale. |
| `ShapeFix_FaceConnect` | Rebuild connectivity between faces of a shell. |
| `ShapeFix_FreeBounds` | Connect free boundaries within a tolerance (a lighter alternative to sewing). |
| `ShapeFix_SplitCommonVertex` | Two wires sharing a vertex is valid in BRep but not in STEP — split it before export. A pure interoperability fix. |
| `ShapeFix_ShapeTolerance` | **Set tolerances directly** (`SetTolerance`, `LimitTolerance`). Blunt and unsafe — it does not verify the geometry actually fits. Use as a last resort, and prefer `LimitTolerance` (clamp) over `SetTolerance` (force). |
| `ShapeFix_SplitTool`, `ShapeFix_IntersectionTool`, `ShapeFix_EdgeProjAux` | Internal helpers for edge splitting and self-intersection resolution. |
| `ShapeFix_Root` | The base: precision, min/max tolerance, context, message registrator. |

## Recommended order for imported data

1. `ShapeAnalysis_ShapeContents` + `ShapeAnalysis_ShapeTolerance` — **look before fixing.**
2. `ShapeFix_Shape` with a sensible `MaxTolerance`.
3. `BRepBuilderAPI_Sewing` if the faces are not connected.
4. `ShapeFix_Solid` if you need solids.
5. `BRepLib::SameParameter` and `BRepLib::EncodeRegularity`.
6. `ShapeUpgrade_UnifySameDomain` to merge the faces the import fragmented.
7. `BRepCheck_Analyzer` / `BRepAlgoAPI_Check` to verify.

Checking the DONE/FAIL statuses at step 2 is what distinguishes a healed model from one that
merely stopped complaining.
