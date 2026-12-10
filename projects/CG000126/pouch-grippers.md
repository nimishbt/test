---
author: Nimish Bhatt
status: draft
tags:
  - CG000126
  - gripper
  - EOAT
  - IRB390
title: CG000126 pouch grippers — design state, checks, drawings
updated: 2026-12-10
---
# CG000126 pouch grippers — design state (Dec 2026)

Part of [[projects/CG000126/brief]]. Robot ABB IRB 390-15/1300 (tool flange Ø100, 6 × M8 on PCD 80, max TCP accel 99 m/s²). Files in Claude storage `pouch_gripper` (G:). Models are SolidCraft `.sc`, saved as new versions only.

## Current models
| Gripper | Model | Cups | Tilt (locks) | Gripper mass |
|---|---|---|---|---|
| 1L/2L | gripper_1L_2L_v13 | 2 × Piab BGI80S50 B1 Ø80 | 8° (5.5/8/10.5) | 2.09 kg |
| 3.2L/4L | gripper_3L2_4L_v8 (4 Dec 2026) | 2 × Ø80 B1 + 1 × BGI63-2S50 B3 | 13° (10.5/13/15.5) | 2.48 kg |
| 5L/6L | gripper_5L_6L_v26 (10 Dec 2026) | 1 × BGI80S50 B3 + 4 × BGI63-2S50 B1 | 12° (9.5/12/14.5) | 2.99 kg |

Intermediate saves: 3L4L v6, v7 (pre-session), 5L6L v12–v14, v16–v21. Design rule from Rocky (4 Dec 2026): match cups at the **compressed** lip plane (under vacuum), not the free lip. All cutouts and trim corners get corner radii.

Common build: Al adapter Ø100×14 (spigot Ø56 g6, dowel Ø8×16) → Gimatic QC90 (A: 3 × M6×16, B: 6 × M5×12 + washer into Ø5.5 holes — QC90-B has M5 threads; 5L6L since v23, 1L2L/3L4L still M4×8 in model, to change) → sheet-metal inverted U (MS) → tilting cup plate (3 mm MS) on pivot + M4 lock screws in tapped plate holes. One Piab VGS4005 ejector per cup; blow-off via Festo QSL-G1/8-6 in a spare G1/8 vacuum port, Ø6 tube. Lip-to-lip gap 10 mm on all grippers.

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
Robot data sheets PG-xxx-000 (A3, 2 sheets), current as of 10 Dec 2026, all with the standard [RTM-TB-A3 title block](../../playbooks/drawing-standard.md) (RTM logo, PROJECT CG000126) and the Z height H (flange face → top-most free lip, middle lock):

| Sheet | Rev | Model | H | RAPID module |
|---|---|---|---|---|
| PG-5L6L-000_robot_data_sheet_v7.pdf (CG000126-EOAT-5L6L) | C | v26 | 170.0 mm | PG_5L6L_tooldata_v6.mod |
| PG-1L2L-000_robot_data_sheet_v13.pdf (CG000126-EOAT-1L2L) | B | v13 | 190.0 mm | PG_1L2L_tooldata_v12.mod |
| PG-3L4L-000_robot_data_sheet_v7.pdf (CG000126-EOAT-3L4L) | B, PRELIMINARY | v8 | 166.6 mm (target 170) | PG_3L4L_tooldata_v6.mod |

Built in Python from SolidCraft view DXFs (`pouch_gripper/drawings/RTM_datasheet_gds.py`, configs in `PG_datasheets_make_all.py`), not with SolidCraft's drawing feature. Flat DXFs of the 5L6L plate not regenerated after v23–v26.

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

## Changes and checks, 4 Dec 2026 (Claude chat)

### 3.2L/4L → v8
- 12.6 mm spacers under both 80 ejectors removed; 80 ejectors (+ plugs, check valve, QSL, cups, compressed-lip markers) moved 12.6 mm along the 13° cup axis so the ejector tops sit flush on the plate underside. Note: the two 80 ejectors are one component placed twice — move only one placement set or they move twice.
- 80 ejector screws M4×20 → M4×10 (screw part shank edited 20 → 10; ≈ 7 mm thread into VGS4005).
- Pouch bodies had Default material (7.18 / 7.65 kg) → own materials, now 3.52 / 4.40 kg at 1.10 kg/L.
- Checks: no timeline errors; no structural clashes (remaining overlaps = threads, reference bodies).
- Payload: gripper 2.56 kg, CG 76.2 mm below flange, L 25.1 mm. Totals: 3.2L 6.08 kg / Z 179.2; 4L 6.96 kg / Z 187.4; 4L nominal 5.16 kg → 7.72 kg / Z 193.7 (allowed ≈ 314 mm). Pass, same as v5.
- **Open:** measured geometry (not the marker discs) shows the 63 B3 compressed lip 13.8 mm short of the 80 B1s (free lips 1.2 mm apart; strokes 25 vs 10). The 63 ejector hangs 16.3 mm below the plate with nothing holding it (MC6S 4×10 do not reach). Options shown to Rocky: A = ≈30 mm spacer under 63 ejector (+ longer screws); B = 63 ejector flush + longer 10 mm-stroke cup (~15 mm longer). Undecided. Compressed-lip marker discs are 5–6 mm off the true planes — re-place after the fix.

### 5L/6L → v15
- 80 B3 cup moved 26.31 mm along the 12° cup axis (in its own frame) so its compressed lip is coplanar with the 63 B1s; all five compressed lips at 135.51 mm along the axis (checked).
- Tilting plate stepped contour: upper flat lowered 26.31 mm (t 121.4 → 95.09), riser 40.5 → 14.2 mm; upper-flat hole sketches (80 bolt holes, Ø11 plug, lightening D±, pos B) moved with it.
- 80 ejector + plugs, check valve, QSL, 4 × M4×8 + washers moved 26.31 mm along the cup axis, flush under the new upper flat, then turned 180° about the cup/port axis: body now overhangs the upper flat front edge by ≈70 mm (accepted by Rocky), 2.7 mm clear of the riser, exhaust blows forward into free air. Fixes the 63 QSL clash.
- Bulkhead Ø19 exhaust hole removed (suppressed). Old riser window replaced.
- Front side flanges 14.1 → 17.18 mm, bottom flush with lower-flat underside (17.19 exactly breaks the rear flange rip; 0.01 mm short). Front trim corner R10 → R5 at the new bottom.
- Flat-pattern cut (sketch 409 / feature 410, between Unfold and Refold): Ø6 vacuum-connector + tube slot 19 mm wide (Y ±9.5), flat x −62.5…−5, all corners R1 (param d179); R5 on the 4 flange corners at the riser (arcs overlap edges 0.05 mm — exactly tangent arcs fail the boolean). 6.7 mm web left to the 80 ejector bolt holes.
- Cleanup: obsolete pre-v3 bridge-hole cut (285) suppressed; move features renamed.
- Checks: no errors/warnings; refold clean; no structural clashes.
- Payload: gripper 3.29 kg, CG 88.4 mm below flange, L 22.4. Totals: 5L 8.79 kg / Z 187.4 / L 0.1; 6L 9.89 kg / Z 194.2 / L 2.2 (allowed ≈ 273 mm). Pass, ≈ v10.
- Aluminium option (not decided): sheet parts steel 1.313 kg (plate 769, U 414, bulkhead 111, gussets 20 g). Al 3 mm −861 g; Al 4 mm (≈ equal bending stiffness) −711 g → gripper ≈ 2.58 kg; Al 5 mm −560 g. Needs 5052-H32, bend radius ≥ t, Helicoils/through-bolts for M4 lock taps, steel pivot bush, U-bracket stiffness check.

## Changes and checks, 9 Dec 2026 (Claude chat)

Gripper heights (robot flange to the lip closest to the flange) set by Rocky: **1L/2L 190, 3.2L/4L 170, 5L/6L 170 mm**. Only 5L/6L done so far.

### 5L/6L v16 → v22
- **v17:** position B hole sets suppressed (features 414, 416): one hole set per vacuum generator. 80-ejector M4 holes (feature 320, d146 10 → 30) now actually cut. Ø11 port holes added at the front 63 pair. Plate front shortened 14 mm (sketches 313, 317, 321).
- **v18:** height 177.38 → 170 mm. Robot adapter and QC90 unchanged; U side profile and pivot/lock holes moved 7.38 mm; feature 443 moves everything below the U up by `177.38 mm − GripperH`. Added sloped trim at the rear flange. The four 63 ejectors are one shared component: moving their bodies moved them ≈29 mm (once per instance); fixed by moving occurrences 87–90 in world space.
- **v19:** rear (up) flange height reduced to the minimum for the 9.5–14.5° range: d142 43.5 → 23.1 mm. Pivot + lock tap holes (sketch 116) moved 17 mm down; U wall holes, pivot/lock screws and washers moved (3.53, −16.63 mm in X, Z). Legacy feature 130 suppressed. At v18 the gusset touched the plate at 9.5°; clear at all three angles after v19.
- **v20:** front (down) flange d140 17.18 → 21.19 mm so the selected faces are flush on both sides.
- **v21:** cut-outs and corners.
  - Cut-outs A±, B±, C replaced by one centre spine slot (Rocky's choice) in the flat cut (sketch 409): ±9.5 mm wide with R5 ends, widened to ±17.5 mm behind the bulkhead with a smooth R5 flare. Webs: ≥ 5.8 mm to the bulkhead tab slots, 7.4 mm to the nearest M4 hole. Front notch (sketch 317) removed.
  - The widening is needed because the rear 63 ejectors' QSL-G1/8-6 fittings had clashed with the plate (~150 mm³ each) once cut-out C was gone; ≥ 2 mm clear now.
  - Corners rounded in the flat: R5 front end, R5 front-flange rear end, R5 rear-flange front-top, R3 at the pivot ear. Bulkhead tab notches kept sharp (Rocky's choice).
  - Plate volume 81,061 → 76,722 mm³.
- **v22:** pivot-ear corner (R7 + R3) merged into one **R10.4** corner tangent to the flange top and rear end (sketch 317 redrawn; R3 flat cuts deleted). Pivot hole sits 7 mm below the top and 10.4 mm from the rear end; ≥ 7 mm material around it; max radius from the pivot unchanged (10.9 mm). Plate volume 76,800 mm³.
- **Checks:** no timeline errors (thread 278 re-picked after each edit). Plate + bulkhead turned about the pivot to 9.5 / 12 / 14.5°: no contact with the inverted U.
- **Modelling notes:** SolidCraft won't fillet the outline edges of a sheet-metal body, so corners are cut in the flat (sketch 409). Exactly tangent cut arcs fail ("SMLib face has coincident edges", "cut passes … from a corner"); each arc overshoots its tangency by 1°, leaving a ≈0.001 mm step.

## Changes and checks, 10 Dec 2026 (Claude chat)

### 5L/6L v22 → v26
- **v23:** welded corners made sharp (front-flange rear-end R5 cuts removed). QC90-B holes in the inverted U Ø4.5 → **Ø5.5 clearance** (QC90-B has M5 threads); 6 × **M5×12 ISO 4762-8.8 + M5 washers** replace the M4×8.
- **v24:** middle-63 blow-off QSL fittings turned (±101.7° about the thread axis) so the tubes point straight up (+Z); plate window 1 re-cut to line up with them (s −11.8…15.4, Y ±19.5, R5). QSL clearance 3.5 mm.
- **v25:** rear cut-out pair merged into window 2 (s 20…53, Y ±44); spine slot widened to ±10 over the riser, flare to Y ±18.5. Fitting clearances ≥ 3.0 mm; ejector plugs stay at 0.35 mm in the Ø11 holes (enlarging would leave a 1.6 mm web). Hand estimate of the merge: −15 % I, −17 % J locally, ≈ 4–6 % more overall deflection (not FEA).
- **v26:** U corner gussets made symmetric, isosceles 22 × 22 mm (6.2 g each); U wall slots Z −20.55…−14.45. Tilt check: rear gussets 3.0 / 3.2 / 3.3 mm from the plate at 9.5 / 12 / 14.5°.
- **Payload v26:** gripper 2.99 kg, CG [−24.4, 0, 84.7] in tool0. 5 L 8.49 kg / Z 185 (allowed 300); 6 L 9.59 kg / Z 191 (279); 6 L at 1.29 kg/L 10.73 kg / Z 196 (262). Pass. TCP on the compressed lip plane [−16.15, 0, 180.21].
- Thread1 (feature 278) re-picked after each plate edit (same 8 points).

### Drawings
- New robot data sheets for all three grippers with the RTM-TB-A3 title block and the Z height H (see Drawings above).

## Open items
- 1L2L / 3L4L: QC90-B screws M4×8 → M5×12 + washer and U holes → Ø5.5 (as 5L6L v23); flagged on their data sheets.
- 3.2L/4L height 178.9 → 170 mm (decided 9 Dec, not yet modelled).
- 5L6L: corner cluster at the riser not rounded yet (first attempt with an L cut + relief circles failed to build).
- 5L6L v26: regenerate the plate flat DXF.
- 3L4L: choose A or B for the 63 stack (unmounted ejector + 13.8 mm compressed-lip mismatch); then re-place lip markers.
- Plugs in ejector side ports where QSL fittings go (1L2L ×2, 3L4L ×3, 5L6L ×5) — modelled in the same G1/8 port as the QSL (260 mm³ overlap each). The 5L6L 63 ejectors are one shared component and the clashing plug alternates sides, so removing it needs independent ejector components. Awaiting Rocky.
- 1L2L/3L4L flange screws to M8×16 12.9.
- 5L6L 80 ejector screws M4×8 → M4×10 (≈4.2 mm engagement now; verify VGS4005 thread depth).
- 5L6L pouch reference bodies still at the old free-lip plane (80 B3 bellow cuts into them) — move to compressed plane?
- 3L4L tab slots / U notches have sharp corners — add R0.5 reliefs?
- Aluminium sheet metal (4 mm) as v16?
- Verify ABB flange thread depth + dowel position; tool0 X direction; weigh real pouches; LoadIdentify; RobotStudio checks.
