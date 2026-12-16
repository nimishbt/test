---
author: Nimish Bhatt
description: "Latest state of the RTM 2A_000226 pouch collation/cartoning transfer mechanism: Festo ESBF axes, parallel kits, motors, drives, Ax5 crank geometry and DAMS layout at 100 mm floor clearance, mounting options, accessories, bolt check, pouch-bed friction findings and open items."
project_code: CG000126
status: detailed-design
tags:
  - project
  - festo
  - esbf
  - servo-sizing
  - tilter
  - transfer-mechanism
  - cg000126
title: CG000126 pouch transfer mechanism (RTM 2A_000226) — Festo axes, Ax5 mounting and findings
type: project-note
---
# CG000126 pouch transfer mechanism (RTM 2A_000226)

Part of [CG000126 HUL pouch case packer](brief.md). Collected 2026-11-30 from my Claude chats of 14–21 Nov 2026 and the Rev. V.1 servo-sizing handoff (19 Oct 2026). "(AI)" marks the assistant's calculations or suggestions that I haven't confirmed; "(?)" marks details left uncertain.

## Architecture (final, 19 Oct 2026)

- Festo actuators + Festo EMMT-AS motors + Festo CMMT-AS drives; Allen-Bradley dropped.
- Three servo axes: **Ax1 pusher**, **Ax2 collation bed up/down**, **Ax5 tilter**. Ax3 (width) is manual; Ax4 (hopper slider) removed.
- Ax1 and Ax2 must be rod-type cylinders (no rodless). THK HSR15 / HSR20 guides take the side loads, so the cylinders are sized for thrust only.
- **Parallel kit (EAMM-U) on all three axes**; motors cannot be inline. Assembly values, belt tension and drive limits: [[projects/CG000126/parallel-kit-assembly]]. Motor orientation: Ax5 on top, Ax1 and Ax2 beside the axis.
- Cycle 7.2 s per station (25 boxes/min over 3 stations).

## Axis selection (latest)

| Axis | Cylinder | Parallel kit | Motor | Drive |
|---|---|---|---|---|
| Ax1 pusher | ESBF-BS-50-600-20P | EAMM-U-110-D50-100A-120 | EMMT-AS-100-M-HS-RMB | CMMT-AS-C5-11A-P3-MP-S1 |
| Ax2 bed up/down | ESBF-BS-50-400-20P | EAMM-U-86-D50-80P-102 | EMMT-AS-80-H-HS-RMB | CMMT-AS-C5-11A-P3-MP-S1 |
| Ax5 tilter | **ESBF-BS-100-650-40P** | EAMM-U-145-D100-150A-188 | EMMT-AS-150-L-HS-R3MB | CMMT-AS-C25-11A-P3-MP-S1 |

- Ax5 lead must be **40P**; 20P fails on speed (0.67 m/s limit).
- Ax5 now uses a 650 mm stroke cylinder; the 600 mm Festo BOM version no longer covers the stroke (621.5 mm used).
- No counterweight needed on Ax5 after the CAD mass/CG update (AI).

## Ax5 tilter geometry and kinematics

- Tilt **95°**: from −5° (below horizontal) to 90° (vertical). Trapezoid motion profile 1/3–1/3–1/3; tilt time used 0.906 s (AI).
- **Crank radius R = 421.5 mm** (the 420 mm crank from CAD), stroke used 621.5 of 650 mm.
- Coordinates in DXF **1A_000226_00** (mm): tilt pivot O = (−1597.5, −1085.85); floor Y −1703.5; pedestal base-plate underside Y −1375.5 (floor is 328 mm below it); base right edge X −1422.5.
- Rod-eye pin at rest (fixed, unchanged): (−1186.7, −991.3); at 90°: (−1727.5, −684.9).
- Moving rod/payload side: rod 17.4 kg (AI). Mounting-side mass (cylinder + kit + motor): catalogue **64.8 kg** (cylinder 23.7, kit 11.4, motor 29.7) + DAMT 2.1 kg; SolidWorks shows **70.5 kg** (override mass didn't reconcile; component masses still to check). CAD CG from SolidWorks: X 1259.10, Y 630.40, Z 47.29 mm.
- Motor is mounted **above** the cylinder, centres in one vertical plane; motor-to-cylinder axis spacing 188 mm.

### Geometry image

![Ax5 tilter geometry, DAMS at kit end, 100 mm floor clearance](./images/ax5-geometry-dams-100mm.svg)

Schematic redrawn 30 Nov 2026 from the layout coordinates (the original A3 drawing files weren't kept). Positions of O, pins and DAMS pivot are exact; cylinder, kit and motor outlines are indicative.

### Centre of gravity (cylinder + kit + motor)

| Item | Value | Source |
|---|---|---|
| Mass, catalogue | 64.8 kg (cylinder 23.7, kit 11.4, motor 29.7) + DAMT 2.1 kg | Festo data |
| Mass, CAD | 70.5 kg (70 491 g) | SolidWorks; override mass did not reconcile |
| CG, CAD | X 1259.10, Y 630.40, Z 47.29 mm | SolidWorks mass properties, assembly 3A_005326_00 own frame (origin as in that model) |
| CG, side-load model | 607.6 mm back from the front cap along the cylinder axis, 101 mm off-axis towards the motor (?) | Model inputs CG_FC 0.6076 m, CG_OFF 0.101 m (AI) |
| CG at rest, layout frame | about 407 mm from DAMS pivot along the axis, 101 mm towards the motor (?) | Derived for the image (AI) |
| Moving rod (with payload side) | 17.4 kg | Model (AI) |

- Z 47.29 mm is the small out-of-plane offset of the CG from the assembly plane.
- The CG sits between DAMS pivot and rod eye, which is why the rod side load reaches 232 %.

### Selected mounting: DAMS swivel flange at the kit end, rod eye fixed, 100 mm floor clearance

Drawing set *Ax5_DAMS_layout_100mm* (A3 PDF/PNG + DXF in 1A_000226_00 coordinates), drawn 18 Nov 2026.

- DAMS swivel pivot: **(−135.7, −1561.9)** = +1461.8 / −476.1 from tilt pivot; 141.6 mm above floor; 186.4 mm below base-plate underside.
- Cylinder angle 28.5° at rest → 33.95° at 90°; pivot-to-pin 1195.9 → 1817.4 mm.
- Axial lengths for 3D modelling: 41, 99.5, 874, 181.4 and 1195.9 mm.

| Check (AI) | Value | Status |
|---|---|---|
| Rod push / pull | 4.98 kN (71 %) / 4.73 kN | OK |
| Belt kit torque | 39.9 Nm (79.9 % of 50 Nm; limit 80 %) | OK, at limit |
| Motor peak | 42.7 Nm (49 % of 87 Nm) | OK |
| Motor RMS | 18.7 Nm (65 %; house limit 70 %) | OK |
| Peak speed | 1.157 m/s, 1735 rpm (86 %) | OK |
| DAMS load | 29 % of 17 kN | OK |
| Rod eye load | 55 % of 9 kN | OK |
| Floor clearance | 100 mm | OK |
| **Rod side load** | **232 % of Festo limit** | **Not OK** |

- Side load: with the swivel at the kit end, the whole mounted mass hangs between DAMS pivot and rod eye. Needs a **cylinder weight support near the front cap** (own design) or Festo confirmation of a dead-weight limit.
- Belt kit trade-off: 84 % at 0.906 s tilt, 79.9 % at 0.95 s (AI).
- E-stop: rod deceleration ≤ 4.7 m/s² to stay within the kit limit, ≤ 3.3 m/s² for 80 % (AI).
- Swept volume against cable chain, Ax1 and frame not yet checked in CAD.

### Other Ax5 mounting options studied (AI)

- **Trunnion DAMT-V1-100-A + LNZG-100/125 supports.** Side load best with the trunnion about 650 mm from the rod end (side load 30–38 %, but under the motor); option A at 520 mm. With 837 mm trunnion-to-pivot and 21.28° retracted angle (motor above): side load 117 %.
- Trunnion at the rod-side end: studied, not chosen.
- Rod-eye-up option (rod eye moved up 15°): **rejected by me** — actuator interferes with the pusher/slider assembly.
- Side-load model: Fq = |Σ mᵢ·g·xᵢ| / L (weight moment about the trunnion over trunnion-to-pin distance), compared with the Festo ESBF rod side-load curve vs rod length l = 51 + 15 + rod position (operating instructions 8227363, p.19). Buckling depends on rod length only.
- Festo catalogue pivot-to-pin retracted is ~1100–1140 mm (DAMS XC 415.5 + stroke) vs 997 mm in the early model; superseded by the DAMS layout above.

## Ax1 / Ax2 mounting

- EAHF profile mounting (1547781) with FK-M16x1.5 self-aligning coupler (6142) at the rod.
- Foot mounting (HNC) removed for Ax1/Ax2.
- Festo requires motor support with the parallel kit; method with EAHF still to confirm.
- Mounting report: *RTM_2A000226_Festo_Actuator_Mounting_Rev3.pdf* (all options, from 8227363 and 203032).

## Accessories (sensors, cables, resistors excluded at my request)

- Ax1, Ax2: EAHF profile mounting, FK-M16x1.5 coupler.
- Ax5: DAMS-K-V1-100-V-R3 swivel flange (1560237); LBG-100 clevis foot (31766, confirm it matches the DAMS); SGS-M20x1.5 rod eye (9264) or SG clevis (6147); cylinder weight support (own design).
- Still open: FK/SGS lock nuts included or not; EAMG counter bearing (optional); Ax1 EADT clamping element missing from BOM; Ax5 braking resistor (regeneration ~1.1 kW peak) not in BOM.

## Ax5 pivot shaft flange (UCP210)

- 6 × M8 at PCD 90, Ø110 flange. Grade 8.8 socket head, 24.6 Nm; checked by simplified VDI 2230 for shear and torque transfer (AI). Spigot Ø50 j6 in H7 bore takes the shear, so the bolts carry clamp load only.
- Pivot bearing callout: UC210 with set-screw locking.

## Pouch bed friction (findings, 21 Nov 2026)

- Soft liquid pouches cling to smooth 2B/polished stainless: real contact ≈ apparent area, so adhesion (τ₀·A), suction and dried-soap tack dominate over the Amontons μW term. Apparent μ = α + τ₀/p rises at low contact pressure (AI).
- Options ranked (AI): raised dimple textured stainless (Rigidized **5WL**-type, raised side up) best for general beds; longitudinal ribs for one-way pusher lanes; perforated where leaks are likely; UHMW-PE runners as quick retrofit/benchmark; avoid chequer plate and bead blasting.
- **5WL preferred over 6WL**: finer pitch, more crests under a pouch, less film sag and seal-edge catching, easier cleaning. Pattern codes vary by supplier — order by sample, ask pitch/depth/crest side.
- For elongated lozenge patterns, run pouches **along the long axis** of the lozenges; mark pattern direction on the drawing.
- Validate with an incline test: real pouches on 2B, textured and UHMW-PE samples, dry and with dried soap. Ask pouch supplier for film-to-metal μ per ASTM D1894 (~0.2–0.3).

## Open items

- Ax5 rod side load 232 %: design the weight support or get Festo's dead-weight limit.
- Festo: DAMS/LBG-100 match, motor clearance for trunnion option, Ax5 at 415 V / 40 °C, braking resistor, Ax1 4-move EMS run, EAMM-U-86 kit data.
- Reconcile 70.5 kg CAD vs 64.8 kg catalogue (component masses).
- Ax5 swept-volume clearance check in CAD.
- Ax1 EADT and Ax5 braking resistor into BOM.
- Save drawing files to Claude storage folder `Ax5_DAMS_layout`.

## Sources

- Festo ESBF-BS/-LS operating instructions 8227363 (2025-10); Festo ESBF documentation 203032.
- RTM_2A000226_Servo_Sizing_HANDOFF.md and calculator Rev. V.1 (19 Oct 2026).
- DXFs 1A_000226_00, 2A_000226_00, 3A_005326_00.