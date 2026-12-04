---
author: Nimish Bhatt
source: Piab online configurator, Technical data tab (screenshots shared 2026-12-03)
status: stable
tags:
  - suction-cup
  - piab
  - eoat
  - vacuum
  - CG000126
title: Piab BGI bellows suction cups — technical data (63 / 80, B1 / B3)
---
# Piab BGI bellows suction cups — technical data

Source: Piab configurator, Technical data tab, metric (screenshots, 2026-12-03). Used on [[projects/CG000126/pouch-grippers]].

| Configuration key | Cup | Building height [mm] | Max vertical movement (stroke) [mm] | Compressed height = H − stroke [mm] | Internal volume [cm³] | Weight [g] | Vert 40 kPa [N] | Vert 60 kPa [N] | Horiz 40 kPa [N] | Horiz 60 kPa [N] |
|---|---|---|---|---|---|---|---|---|---|---|
| G.BGI63-2S50.B1.S1.G38M.00 | 63 B1 | 44.3 | 7.8 | 36.5 | 29.0 | 45.6 | 39.9 | 58.2 | 20.0 | 29.1 |
| G.BGI63-2S50.B3.S1.G38M.00 | 63 B3 | 68.0 | 25.0 | 43.0 | 53.9 | 51.7 | 39.9 | 58.2 | 20.0 | 29.1 |
| G.BGI80S50.B1.S1.G38M.00 | 80 B1 | 55.2 | 10.0 | 45.2 | 67.2 | 87.2 | 66.2 | 96.6 | 33.1 | 48.3 |
| G.BGI80S50.B3.S1.G38M.00 | 80 B3 | 86.4 | 34.1 | 52.3 | 135.5 | 104.6 | 66.2 | 96.6 | 33.1 | 48.3 |

Key: lip (BGI63-2S50 / BGI80S50) . bellows (B1 short / B3 long) . support S1 . fitting G38M (G3/8 male).

## Checks / notes
- Forces are Piab-stated (already derated vs theoretical area x vacuum). 60/40 kPa ratio ~1.46; 80/63 force ratio 1.66 ~ area ratio 1.61 — consistent.
- Horizontal ~ 0.5 x vertical (friction-limited, dry surface).
- B3 vs B1: same force, 2.5-3.4x stroke, +24-31 mm height, ~2x internal volume (slower evacuation / blow-off).
- Lip moves by the stroke toward the cup support when compressed; CAD models show the free state. Pouch gripper models get a compressed-lip marker driven by a Stroke parameter (2026-12-03).
- Gripper usage (CG000126): PG-1L2L = 2 x 80 B1; PG-3L4L = 63 B3 + 80 B1 (x2).

## Gripper usage and compressed-lip markers (2026-12-03)
- PG-1L2L v13: 2 x 80 B1, tilt 8 deg. Markers: Lip compressed 80 B1 A/B.
- PG-3L4L v7 (3L2_4L): 63 B3 + 2 x 80 B1, tilt 13 deg. Markers: Lip compressed 63 B3, 80 B1 mid/rear.
- PG-5L6L v13: 1 x 80 B3 (thin end) + 4 x 63 B1, tilt 12 deg. Markers: Lip compressed 80 B3, 63 B1 front/rear +-Y.
- Marker = 0.5 mm disc (LipMarkT), lip OD, bottom face at compressed rim plane = free rim + Stroke along cup axis; own component, BOM type reference. Rim points are fixed numbers measured from the lip models, so re-place markers if tilt or cup position changes. Params: Stroke80B1 10, Stroke80B3 34.1, Stroke63B1 7.8, Stroke63B3 25, LipTilt.
- In mixed rows the cups do not share a stroke: on a flat face the shorter-stroke cups bottom out first (e.g. 5L6L: 63 B1 at 7.8 mm vs 80 B3 34.1 mm).
