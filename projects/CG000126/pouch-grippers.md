---
author: Nimish Bhatt
status: draft
tags:
  - CG000126
  - gripper
  - EOAT
  - IRB390
title: CG000126 pouch grippers — design state, checks, drawings
updated: 2026-12-03
---
# CG000126 pouch grippers — design state (Dec 2026)

Part of [[projects/CG000126/brief]]. Robot ABB IRB 390-15/1300 (tool flange Ø100, 6 × M8 on PCD 80, max TCP accel 99 m/s²). Files in Claude storage `pouch_gripper` (G:). Models are SolidCraft `.sc`, saved as new versions only.

## Current models
| Gripper | Model | Cups | Tilt (locks) | Gripper mass |
|---|---|---|---|---|
| 1L/2L | gripper_1L_2L_v11 | 2 × Piab BGI80S50 B1 Ø80 | 8° (5.5/8/10.5) | 2.04 kg |
| 3.2L/4L | gripper_3L2_4L_v5 | 2 × Ø80 B1 + 1 × BGI63-2S50 B3 | 13° (10.5/13/15.5) | 2.59 kg |
| 5L/6L | gripper_5L_6L_v11 | 1 × BGI80S50 B3 + 4 × BGI63-2S50 B1 | 12° (9.5/12/14.5) | 3.35 kg |

Common build: Al adapter Ø100×14 (spigot Ø56 g6, dowel Ø8×16) → Gimatic QC90 (A: 3 × M6×16, B: 6 × M4×8 + washer) → sheet-metal inverted U (MS) → tilting cup plate (3 mm MS) on pivot + M4 lock screws in tapped plate holes. One Piab VGS4005 ejector per cup; blow-off via Festo QSL-G1/8-6 in a spare G1/8 vacuum port, Ø6 tube. Lip-to-lip gap 10 mm on all grippers.

## Design history highlights
- Engraving (laser marking) removed on all; fasteners added: M8 flange screws, M6/M4 changer screws, dowel, ejector screws (3L4L M4×20 through spacer on 80s, M4×10 on 63; 5L6L M4×10 direct to plate on 63s, M4×8+washer on 80).
- 5L6L v8: riser pass-through window 28 wide (cut in flat) for 80 ejector + silencer; Ø19 exhaust hole in bulkhead.
- 5L6L v9: alternate position B holes — 80 cup +14 mm, middle 63 pair +7 mm (lip gaps 16.3/17); middle-63 Ø11 plug holes removed (flush plugs recommended). Slots rejected by Rocky: two hole sets everywhere. Min web 2.5 mm (shop to confirm).
- 5L6L v10: flange screws M8×16 ISO 4762-12.9 (ABB requires 12.9). 1L2L/3L4L still M8×12 8.8 in model — open.
- 3L4L has test position B (63 + middle 80 moved 20/10 mm toward thin end).
- Dec 2026 (3L4L v5, 5L6L v11): bulkhead stiffeners made drop-in like 1L2L — side tabs run to flange top, flange slots open to top, bulkhead top flush with flange. Old closed windows could not be assembled. Interference clear at all 3 tilts.

## Payload / load-diagram check (Rocky's rule: every gripper)
Pouch mass 1.10 kg/L nominal; worst case 1.29 kg/L also checked. All pass mass, Z (CG below flange) and L limits.
- 1L2L: total 3.14 / 4.24 kg, Z 122 / 153 mm.
- 3L4L: total 6.11 / 6.99 kg, Z 180 / 188 mm.
- 5L6L v10: total 8.85 / 9.95 kg, Z 186 / 193 mm; J about CG 0.097 / 0.113 kg·m² > J0 0.08 (not a hard limit, robot runs slower).

## Motion guidance (estimates on data sheets)
3 robots; line 120/80/60/60/50/50 pouches/min (1/2/3.2/4/5/6 L); worst pick-to-place 932 mm. Grip limit from cup area at −60 kPa × 50 %, μ 0.5, SF 2 → suggested PathAccLim 50/20/15/10/15/10 m/s². Belt 32/42/50 m/min; last 20–30 mm at ≤0.3 m/s; GripLoad after vacuum-OK; blow 50–100 ms.

## Drawings
Robot data sheets PG-xxx-000 (A3, 2 sheets, text sized for A4 print): 1L2L v11, 3L4L v5, 5L6L v4 + `PG_<code>_tooldata_<rev>.mod` RAPID modules. Not yet updated for 3L4L v5 / 5L6L v11 bulkhead change (≈ +10 g). Flat DXFs need re-export after bulkhead change.

## Reach
CG000126-RCH-001 R2: worst case pouch against far belt edge — 1 L window 772 → 335 mm (0.63 s vs 1.5 s cycle, tight), 5/6 L 706 → 554 mm. Suggested (not decided): side guides ±25 mm or moved robot (RCH-002).

## Error fixes and tilt interference checks (Claude chat, 23 Nov 2026)
Method: rotate plate + cups + ejectors + fittings (+ pouches where they are occurrences) about the pivot axis (Y) by ±2.5°, move the M4 lock screws to the matching U hole, run `inspect.interference`, then reverse the moves exactly. +angle about +Y lowers the tilt on all three grippers.

| Gripper | Feature errors fixed | Lock tap → U hole offset | Result at the 3 tilts |
|---|---|---|---|
| 1L/2L v10 → v11 | Thread1 (M4 pivot + 3 lock taps) lost its face reference; re-picked 8 faces | 0.000 mm | Clear at 5.5 / 8 / 10.5° |
| 3.2L/4L v3 → v4 | M4 thread feature (272) lost its pivot face; re-picked 8 faces (before Move 296) | ≤ 0.06 mm (inside Ø4.3) | Clear at 10.5 / 13 / 15.5° (pouches only at 13°: they are fixed root bodies) |
| 5L/6L v8 | Thread1 moved to timeline end and re-pointed to plate v3; Thread2 suppressed (obsolete clamp bridge); old v3 window cut suppressed | exact | Clear at 9.5 / 12 / 14.5°, both cup positions A and B |

- Thread features lose their face picks every time the tapped holes are edited — re-pick after any hole/plate change.
- Overlaps left in every report are intended: screws in tapped holes, M4×20 into 80 ejectors (3L4L), QSL and G3/8 fittings in ejector ports, vendor-internal parts, the two alternate pouch SKUs.
- Not checkable (SolidCraft solid check fails on vendor STEP): pouch vs cup lip, QC90-A vs QC90-B, 63 ejector vs its cup fitting (3L4L).
- 3L4L: 8 suppressed pivot/lock screw joints still reference old hole faces — harmless while suppressed.
- 5L6L: M8×16 12.9 flange screw gives 10.5 mm thread engagement; 80 ejector M4×8 gives only ≈ 4.2 mm engagement (consider M4×10 after checking VGS4005 thread depth); holes 5.95 mm from bend; stale parameter Spacer63H = 8.5; vacuum holding ≈ 1050 N at −60 kPa → ≤ 40 m/s² horizontal at SF 2, μ 0.5.

## Open items
- Plugs in ejector side ports where QSL fittings go (1L2L ×2, 3L4L ×3, 5L6L 80) — modelled in the same G1/8 port as the QSL (260 mm³ overlap each); proposal: suppress them. Awaiting Rocky.
- 1L2L/3L4L flange screws to M8×16 12.9.
- 5L6L 80 ejector screws M4×8 → M4×10 (verify VGS4005 thread depth).
- Verify ABB flange thread depth + dowel position; tool0 X direction; weigh real pouches; LoadIdentify; RobotStudio checks.
