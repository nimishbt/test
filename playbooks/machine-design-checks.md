---
cluster: playbooks
description: "Rules M1–M3 for grippers, EOAT, fixtures and frames: edges, holes and fasteners; fittings, routing and openings; re-checks after every change (positions, payload)."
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

## M2 – Fittings, routing and openings

- [ ] Turn fittings so tubes and cables leave in the direction they will be routed (e.g. blow-off tubes straight up, +Z, through a plate window that lines up with them).
- [ ] After any change to a fitting or a plate, recheck every opening against the parts near it: at least 3 mm clearance, or accept the gap on purpose and record it.
- [ ] Before merging or enlarging openings, estimate the stiffness lost (second moment of area and torsion constant locally, overall deflection), or run FEA when it matters.

## M3 – Re-check after every change

- [ ] For a part with adjustable positions (tilt locks, strokes, slides), check interference at **every** position, not just the nominal one.
- [ ] For anything the robot carries, check the payload (mass, CG offset, inertia) against the robot's load diagram from the product specification, at nominal and worst-case product mass. Pouches: 1.10 kg/L nominal, 1.29 kg/L worst case.
- [ ] Make stiffeners and gussets symmetric unless there is a reason not to.

## Shaped by

- CG000126 pouch grippers, 5L6L v23–v26 (2026-12-10).
