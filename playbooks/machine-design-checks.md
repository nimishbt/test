---
cluster: playbooks
description: "Rules M1–M4 for grippers, EOAT, fixtures and frames: edges, holes and fasteners; fittings, routing and openings; re-checks after every change (positions, payload, height); assembly path."
disciplines:
  - mechanical
  - robotics
  - pneumatics
last_verified: 2026-12-10
owner: me
phase: detailed-design
status: approved
tags:
  - playbook
  - design
  - gripper
  - eoat
  - checks
title: Machine design checks
type: playbook
---
# Machine design checks

Approved by Nimish (2026-12-10), drawn from the CG000126 pouch grippers ([project notes](../projects/CG000126/pouch-grippers.md)). Applies to grippers, EOAT, fixtures and frames. Related: [CAD workflow rules](./cad-workflow-rules.md), [Drawing standard](./drawing-standard.md).

## M1 – Edges, holes and fasteners

- [ ] Cut-outs and trim corners get radii. **Exception:** corners that will be welded stay sharp.
- [ ] Screw holes are clearance holes for the thread actually on the vendor part. Check its datasheet; don't assume. Example: the Gimatic QC90-B has M5 threads, so the holes are Ø5.5 with M5×12 screws, not M4.
- [ ] Robot and flange interfaces use the fasteners the robot maker specifies. ABB: M8×16 ISO 4762-12.9.
- [ ] Check every screw's thread engagement against the tapped depth of the part it goes into (vendor datasheet).
- [ ] Adjustable positions (e.g. cup pitch) get two separate hole sets, not slots.
- [ ] Keep at least 2.5 mm of web between holes in 3 mm laser-cut sheet *(draft value, shop to confirm)*.

## M2 – Fittings, routing and openings

- [ ] Turn fittings so tubes and cables leave in the direction they will be routed (e.g. blow-off tubes straight up, +Z, through a plate window that lines up with them).
- [ ] After any change to a fitting or a plate, recheck every opening against the parts near it: at least 3 mm clearance, or accept the gap on purpose and record it.
- [ ] Before merging or enlarging openings, estimate the stiffness lost (second moment of area and torsion constant locally, overall deflection), or run FEA when it matters.
- [ ] Use the same lip-to-lip gap and the same blow-off fitting across a gripper family.
- [ ] One item per port: a fitting and a blanking plug never share a port in the model or the BOM.

## M3 – Re-check after every change

- [ ] For a part with adjustable positions (tilt locks, strokes, slides), check interference at **every** position, not just the nominal one.
- [ ] For anything the robot carries, check the payload (mass, CG offset, inertia) against the robot's load diagram from the product specification, at nominal and worst-case product mass. Pouches: 1.10 kg/L nominal, 1.29 kg/L worst case.
- [ ] Make stiffeners and gussets symmetric unless there is a reason not to.
- [ ] Define gripper height at the working tilt, with one reference point for the whole gripper family. Never set it at a build angle that a later move changes (CG000126 3L4L: parameter 170, real 178.9 mm).
- [ ] Payload inertia above J0 is not a fail: the robot only runs slower. Flag it on the data sheet.

## M4 – Assembly path

- [ ] Every tab-and-slot part must have a way in. Slots are open at the edge the part enters from; closed windows on both sides trap the part.
- [ ] A bulkhead or stiffener that drops into a channel sits flush with the flange top it locks into (as on the 1L2L gripper).

## Shaped by

- CG000126 pouch grippers, 5L6L v23–v26 (2026-12-10).
