---
author: Nimish Bhatt
cluster: cg000126
description: "IRB 390-15 vertical reach check for 1–6 L pouches: hanging (sag) lengths, belt/box-rim clearance, +40 mm robot raise on spacers, drop heights into the receiving box, ABB mounting checks."
sources:
  - resource: ../../external-sources/abb-irb390-irc5-3hac066568-001-revJ/05_maintenance_motion_and_cycle_times.md
  - resource: ../../external-sources/abb-irb390-irc5-3hac066568-001-revJ/03_installation_and_calibration.md
  - resource: ../../external-sources/abb-irb390-irc5-3hac066568-001-revJ/01_structure_and_technical_data.md
status: draft
tags:
  - project
  - cg000126
  - irb-390
  - reach
  - pouch
  - sag
  - drop-height
  - mounting
title: CG000126 robot vertical reach — pouch sag, belt clearance, robot raise, drop heights
type: project-note
updated: 2026-12-16
---
# CG000126 robot vertical reach (16 Dec 2026)

Part of [CG000126 brief](./brief.md). Robot data: [ABB IRB 390 FlexPacker](../../components/abb-irb-390-flexpacker.md). Grippers: [pouch grippers](./pouch-grippers.md). Rules: [Reach analysis playbook](../../playbooks/reach-analysis.md) (R2).

**Problem (machine, belt at 1707–1710):** lifted 5L/6L pouches rub the belt, 3.2L/4L barely clear, 1L/2L clear. The receiving box rim is at belt height and the box bottom cannot move, so lowering the belt does not solve it.

**Proposal (AI, not yet decided):** raise the robot **+40 mm** on spacers (base 3150 → 3190). Gives about 35 mm under 6L over belt and box rim; 1L drop into the box about 66 mm.

## Fixed geometry (floor-referenced, mm)

| Item | Value | Source |
|---|---|---|
| Robot base Z = 0 | 3150 (frame top 3130 + 20 plate) | CAD 1A_000426_00 (floor at CAD Z 351.3) |
| Belt top | 1707 in Reach_Analysis.dxf; 1710 stated | DXF / brief (to settle) |
| Receiving box | bottom 1331, rim at belt height (box depth 376 in DXF) | Reach_Analysis.dxf |
| Box position | fully inside r ≤ 475 from robot axis | Rocky |
| Belt side guides | none | Rocky |
| Gripper height (flange to lip closest to flange) | 1L/2L 190, 3.2L/4L 170, 5L/6L 170 | [brief](./brief.md) |

## IRB 390-15 working range (flange / TCP)

From fig_22 of the [product spec](../../external-sources/abb-irb390-irc5-3hac066568-001-revJ/05_maintenance_motion_and_cycle_times.md): below Z = 0, c = 1063 (top), b = 1274 (bottom of full Ø1300), a = 1463 (absolute bottom, only within d = 475 radius), e = 650. Between r = 475 and 650 the lower boundary is a cone (straight-line interpolation used).

**r** = horizontal distance from the robot axis (centre of base) to the flange centre.

| Level | Z | Floor, base 3150 | Floor, base 3190 |
|---|---|---|---|
| Top of range | −1063 | 2087 | 2127 |
| Bottom, full Ø1300 (r 650) | −1274 | 1876 | 1916 |
| Bottom, r ≤ 475 | −1463 | 1687 | 1727 |

The CAD working-range body (Ø1300) has its top at 2087 — matches.

## Pouch lying vs hanging (from Rocky's photos, 16 Dec 2026, ±10 mm)

Photos: 2L, 2LS1, 2LS2, 3L, 3LS, 4L, 4LS, 6L, 6LS (an earlier upload had wrong names — do not reuse those readings). 4LS and 6LS were measured flange to pouch bottom directly; the rest via gripper height. Lying heights in the DXF: 1L 65, 2L 85, 3L 130, 4L 135, 5L 140, 6L 150.

| SKU | Lying height | Hanging, lip → lowest point | Flange → lowest point | Clearance at belt 1707, base 3150 |
|---|---|---|---|---|
| 1L | 65 | ~140 (estimate, no photo) | ~330 | ~50 ✓ |
| 2L | ~97 (photo) / 85 (DXF) | ~150–160 | ~340–350 | ~35 ✓ |
| 3.2L | ~127 / 130 | ~150–160 | ~320–330 | ~55 ✓ |
| 4L | ~130 / 135 | ~195 | ~365–370 (direct) | ~15 (barely) |
| 5L | 140 | ~210 (estimate) | ~380 | ~0 (rubs) |
| 6L | ~110–120 / 150 | ~205–215 | ~375–385 (direct) | −5 (rubs) |

The hanging lengths reproduce what is seen on the machine. Design value for 6L: 385.

## Key finding: drop/lift measured to a lying pouch is wrong

Reach_Analysis.dxf (6 panels, base 3150) measures the drop as lowest lip − (box bottom + lying height), and the lift as top lip − lying pouch top. That gives drops of 101/81/36/51/46/36 (1L–6L) and lifts of 125/105/60/75/70/60. A lifted pouch hangs **much longer than it lies** (1L: 65 lying vs ~140 hanging), so the real drop is lowest lip − hanging length − box bottom, and the lift clearance is top lip − hanging length − belt. The DXF 3L panel also uses the 190 gripper offset (1253); per the gripper list 3.2L uses 170 (1233) — to check.

## Robot raise needed

Flange top needed = belt/rim 1710 + 30 clearance + 385 (6L) = 2125 → raise **38 mm, use 40** (at 375 hanging, 30 would do). Pick stays inside the full Ø1300 zone: flange at pick ≈ 1955–2000 vs 1916 limit.

| SKU | Real drop now (base 3150) | Real drop at +40 | Belt/rim clearance at +40 |
|---|---|---|---|
| 1L | ~26 | **~66** (worst) | ~90 |
| 2L | ~11 | ~51 | ~75 |
| 3.2L | ~31 | ~71 | ~95 |
| 4L | 0, sets down | ~31 | ~55 |
| 5L | 0, sets down | ~16 | ~40 |
| 6L | 0, sets down | ~11 | **~35** |

Drops assume release at the lowest flange for r ≤ 475 (box fully inside 475) — Rocky: go as low as possible before release. Every mm of raise adds 1 mm to every drop.

Rejected: lowering the belt to ~1670 (would clear the belt but not the box rim, which stays at belt height).

## Mounting the +40 mm (ABB §1.3.3, §1.1.3)

From the [installation section](../../external-sources/abb-irb390-irc5-3hac066568-001-revJ/03_installation_and_calibration.md) and [technical data](../../external-sources/abb-irb390-irc5-3hac066568-001-revJ/01_structure_and_technical_data.md): ABB allows shims and sets no mounting height, so spacers are acceptable if the stack meets the base requirements.

- Three support points flat within **0.3 mm**; spacers ground to equal thickness (±0.05), checked after fitting.
- M16 stainless, min **A4-80**, **250 Nm**; ABB distance washer 3HAC070543-001 and sealing ring 3HAC074660-001 stay at the robot face. ABB's 24 mm minimum thread engagement applies to the robot's tapped holes (CAD: Ø14 × 51 deep on Ø740 PCD, Ø30 × 5 counterbore).
- Rocky uses external bolts with nuts on the frame side: A4-80 nuts (ISO 4032 or heavier), bolts +40 mm longer, 2–3 threads protruding, hardened washer under the nut, anti-seize (stainless galling), locking or retorque after run-in.
- Prefer **one 40 mm machined block per point** over two stacked 20 mm plates (fewer joint faces, less preload settling and flatness stack-up).
- Frame lowest natural frequency ≥ **35 Hz**: solid blocks under the pads, no bridging plate. Foundation loads (E-stop): Fxy ±4.0 kN, Mxy 4.3 kNm, Fz 1.4 ± 1.9 kN; friction from 3 × 250 Nm bolts ≈ 35 kN (AI estimate, μ 0.15).
- Controller: move base frame, PickMaster / work objects and SafeMove / world zones up 40 mm. Check top clearance (covers, handle, cable exit) and cable bend radius; seal spacer faces if washed down.

## Open items

- Hole check in 1A_000426_00 (started 16 Dec, interrupted): frame plate holes are Ø17.5 (M16 clearance) at R410 and R450 from the robot axis, two per plate; robot holes are at R370 (Ø740 PCD) — the patterns do not line up in the model. Confirm the mounting interface.
- 1L and 5L hanging lengths: take flange-to-bottom photos (estimates above).
- Belt height 1707 vs 1710: settle the number.
- DXF 3L panel gripper offset (1253 vs 1233).
- Gripper fit inside the box at the lowest drop (lips ~150–175 below the rim): check ejectors and tubing against the box walls once the box is in CAD.
