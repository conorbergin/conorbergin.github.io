# Toolkit Dependency Map

Extracted from each toolkit's `EXTERNLIB.cmake`. This is the authoritative layering — a
toolkit can only use what it links against, so this tells you exactly what "below" means.

## The graph (geometry-relevant toolkits only)

```
TKernel                                    (no OCCT deps)
   ▲
TKMath ──────────────────────────────────┐
   ▲                                     │
TKG2d ──► TKG3d ──► TKGeomBase           │
              ▲         ▲                │
              └────┬────┘                │
                   ▼                     │
                TKBRep ◄─────────────────┘
                   ▲
      ┌────────────┼────────────┐
      │            │            │
  TKGeomAlgo   TKTopAlgo    (TKGeomAlgo needs TKBRep)
      │            │
      └─────┬──────┘
            ▼
      TKShHealing
            ▼
          TKBO   ◄── needs TKPrim too
            ▼
      ┌─────┴─────┬──────────┬──────────┐
      ▼           ▼          ▼          ▼
   TKBool      TKFillet   TKFeat     TKMesh
      │           │
      └─────┬─────┘
            ▼
        TKOffset      (depends on almost everything)
```

## Exact dependency lists

| Toolkit | Depends on |
|---|---|
| `TKernel` | — (plus platform libs, TBB, MMGR) |
| `TKMath` | `TKernel` |
| `TKG2d` | `TKernel`, `TKMath` |
| `TKG3d` | `TKMath`, `TKernel`, **`TKG2d`** |
| `TKGeomBase` | `TKernel`, `TKMath`, `TKG2d`, `TKG3d` |
| `TKBRep` | `TKMath`, `TKernel`, `TKG2d`, `TKG3d`, `TKGeomBase` |
| `TKGeomAlgo` | `TKernel`, `TKMath`, `TKG3d`, `TKG2d`, `TKGeomBase`, **`TKBRep`** |
| `TKTopAlgo` | `TKMath`, `TKernel`, `TKG2d`, `TKG3d`, `TKGeomBase`, `TKBRep`, `TKGeomAlgo` |
| `TKPrim` | `TKBRep`, `TKernel`, `TKMath`, `TKG2d`, `TKGeomBase`, `TKG3d`, `TKTopAlgo` |
| `TKShHealing` | `TKBRep`, `TKernel`, `TKMath`, `TKG2d`, `TKTopAlgo`, `TKG3d`, `TKGeomBase`, `TKGeomAlgo` |
| `TKBO` | `TKBRep`, `TKTopAlgo`, `TKMath`, `TKernel`, `TKG2d`, `TKG3d`, `TKGeomAlgo`, `TKGeomBase`, `TKPrim`, **`TKShHealing`** |
| `TKBool` | + `TKBO` |
| `TKFillet` | `TKBRep`, `TKernel`, `TKMath`, `TKGeomBase`, `TKGeomAlgo`, `TKG2d`, `TKTopAlgo`, `TKG3d`, **`TKBool`**, `TKShHealing`, `TKBO` |
| `TKFeat` | + `TKBO`, `TKBool`, `TKShHealing`, `TKPrim` |
| `TKOffset` | **`TKFillet`**, `TKBRep`, `TKTopAlgo`, `TKMath`, `TKernel`, `TKGeomBase`, `TKG2d`, `TKG3d`, `TKGeomAlgo`, `TKShHealing`, `TKBO`, `TKPrim`, `TKBool` |
| `TKMesh` | `TKernel`, `TKMath`, `TKBRep`, `TKTopAlgo`, **`TKShHealing`**, `TKGeomBase`, `TKG3d`, `TKG2d` |
| `TKXMesh` | `TKBRep`, `TKMath`, `TKernel`, `TKG2d`, `TKG3d`, `TKMesh` |
| `TKHLR` | `TKBRep`, `TKernel`, `TKMath`, `TKGeomBase`, `TKG2d`, `TKG3d`, `TKGeomAlgo`, `TKTopAlgo` |
| `TKHelix` | same as `TKHLR` |
| `TKExpress` | `TKernel` only |

## What the surprises tell you

Several of these edges are informative:

- **`TKG3d` depends on `TKG2d`.** 3D geometry cannot exist without 2D, because `Geom_Surface`
  must be able to produce and consume pcurves. The 2D world is not an afterthought.
- **`TKGeomAlgo` depends on `TKBRep`.** "Geometric algorithms" are not purely geometric:
  `BRepApprox`, `BRepTopAdaptor`-style domain restriction, and the topology-aware paths of
  the intersection stack live there. So `TKBRep` (topology) sits *below* the algorithm
  layer, not beside it.
- **`TKBO` depends on `TKShHealing`.** The boolean engine repairs its own inputs and outputs.
  This is not an accident of layering — BOP calls `ShapeFix`-family utilities to correct
  tolerances and pcurves during the operation.
- **`TKBO` depends on `TKPrim`.** Booleans need to construct primitive geometry
  (e.g. for half-spaces and for the solid builder's test rays).
- **`TKFillet` depends on `TKBool`.** This is the legacy-engine dependency documented in
  `05-boolean/04`: `ChFi3d` uses `TopOpeBRepDS`/`TopOpeBRepBuild` (which live in `TKBool`) as
  its own data structure. It is the single edge that keeps ~110 kLOC of dead boolean code in
  the tree.
- **`TKOffset` depends on `TKFillet`.** Offsetting fills convex corners with cylindrical and
  spherical patches — the same rolling-ball geometry as filleting — so it reuses the blend
  machinery. `TKOffset` is the most-dependent toolkit in the geometry kernel and,
  correspondingly, the most failure-prone.
- **`TKMesh` depends on `TKShHealing`.** The mesher's model healer reuses healing utilities.
- **Nothing depends on `TKHLR`, `TKHelix`, `TKXMesh` or `TKExpress`.** They are leaves; you
  can ignore them without affecting your understanding of anything else.

## Implication for reading order

The dependency order is a valid reading order, and it is the one these notes follow:

```
TKernel → TKMath → TKG2d/TKG3d → TKGeomBase → TKBRep
        → TKGeomAlgo → TKTopAlgo → TKPrim → TKShHealing
        → TKBO → TKBool/TKFillet/TKFeat/TKMesh → TKOffset
```

If you are trying to understand one algorithm, the toolkits *below* it in this list are fair
game as prerequisites; the ones above it cannot possibly be involved.
