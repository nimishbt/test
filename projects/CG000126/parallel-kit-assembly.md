---
author: Nimish Bhatt
description: "Per-axis EAMM-U assembly data for Ax1/Ax2/Ax5 of RTM 2A_000226: torques, belt tension, motor orientation, drive torque limits, assembly guide link and PDF"
status: draft
tags:
  - project
  - cg000126
  - festo
  - eamm-u
  - parallel-kit
  - assembly
  - transfer-mechanism
title: CG000126 parallel kit (EAMM-U) assembly — values, decisions, guide
type: project-note
---
# CG000126 parallel kit (EAMM-U) assembly

Part of [[projects/CG000126/transfer-mechanism]]. Source data: [[external-sources/festo-eamm-u-8178456/index]] (Festo 8178456, 2025-09h).

## Deliverables (16 Dec 2026)

- Claude Doc: [Parallel kit assembly guide – CG000126 Ax1 / Ax2 / Ax5](https://claude.ai/artifact/NLCdYefZGev8vcJ15ef6bd) — overview tab + one tab per axis; Part A shop floor, Part B automation engineer.
- Printable PDF: CG000126_Parallel_Kit_Assembly_Guide_RevA.pdf (A4, 30 pages), saved in Claude storage 10_Projects/CG000126_HUL-pouch-case-packer/06_Docs.

## Motor orientation (stated by Nimish, 16 Dec 2026)

- Ax5 (ESBF-100): motor **on top** of the axis.
- Ax1 (ESBF-50-600): motor **beside** the axis.
- Ax2 (ESBF-50-400): motor **beside** the axis.

## Per-axis values

| | Ax1 pusher | Ax2 bed up/down | Ax5 tilter |
|---|---|---|---|
| Kit | EAMM-U-110-D50-100A-120 | EAMM-U-86-D50-80P-102 | EAMM-U-145-D100-150A-188 |
| Screws [10] axis | M8x20, 12 Nm | M8x20, 12 Nm | M10x20, 25 Nm |
| Screws [2] motor | M8x25, 18 Nm | M5x20, 6 Nm | M10x60, 30 Nm |
| Screws [8] cover | M8x50, 18 Nm | M6x40, 10 Nm | M8x50, 18 Nm |
| Screw [33] counter bearing | M8x40, 18 Nm | M8x30, 18 Nm | M8x40, 18 Nm |
| Pulley [6] torque (top of range, AI choice) | 80 Nm | 40 Nm | 180 Nm |
| Kit transferable at that torque | 25 Nm | 9.5 Nm | 50 Nm |
| Belt tension method | EADT, 0.4–0.8 Nm (motor beside) | by hand, 70–130 N | EADT, 2.0–2.5 Nm (motor above) |
| Belt tension | 120–300 N | 70–130 N | 200–450 N |
| Belt natural frequency | 116–183 Hz | 120–163 Hz | 65–97 Hz |
| Spanner / hex (Tab. 10) | 36 / 10 / 8 | 30 / 8 / 6 | not in Festo table (?) |

## Drive torque limits proposed (AI, not yet confirmed)

- 80 % of kit transferable torque (house rule): Ax1 ≤ 20 Nm, Ax2 ≤ 7.6 Nm, Ax5 ≤ 40 Nm.
- Ax2 and Ax5 motors can exceed the kit (13.5 vs 9.5 Nm; 87 vs 50 Nm): limit is mandatory.
- Ax5 brake 65 Nm > kit 50 Nm: engage at standstill only until Festo confirms.

## Open items

- BOM: LUB-KC1 grease, EADT-E-U1-110 (Ax1, Ax5), EAMG-U1 counter bearings (Festo recommends on every kit).
- Festo: spanner sizes for size 145; brake stop at speed on Ax5.
- Ax2 and Ax5 gravity loads: mechanical safeguard against belt failure.
- Confirm pulley torque choice (top of range) and drive limits.
