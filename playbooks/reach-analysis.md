---
cluster: playbooks
description: "Rules R1 for robot reach and pick-window studies: worst-case product position, frame included, belt-speed studies at constant rate."
disciplines:
  - robotics
  - systems
last_verified: 2026-12-10
owner: me
phase: detailed-design
status: draft
tags:
  - playbook
  - robotics
  - reach
  - conveyor-tracking
title: Reach analysis
type: playbook
---
# Reach analysis

Draft, approved for adding by Nimish (2026-12-10). From CG000126 reach studies RCH-001 / RCH-002 ([project notes](../projects/CG000126/pouch-grippers.md)). Related: [Machine design checks](./machine-design-checks.md).

## R1 – Pick window

- [ ] Check the worst case: product against the far edge of the conveyor, not only centred. (CG000126: 1 L window 772 → 335 mm.)
- [ ] Include the frame and every member visible in the top view; they shorten the window.
- [ ] Belt-speed studies keep products per minute constant and let the gap grow.
- [ ] Report window length, time in window against the robot cycle, products in window and pick-to-place distances.

## R2 – Vertical reach with flexible products

- [ ] Use the **hanging** length (flange to lowest point, lifted) for lift clearance and drop height, never the lying height. Measure it with the ruler from the flange, per SKU. (CG000126: 1L lies 65, hangs ~140 below the lip.)
- [ ] Lift clearance = top of working range − hanging length − highest obstacle (belt, guides, box rim) on the path; target ≥ 30 mm.
- [ ] Drop height = lowest reachable flange at the drop radius − hanging length − receiving bottom. Lowest reach depends on r (IRB 390: deeper inside r 475).
- [ ] Check what else sits at belt height (box rims, guards) before choosing "lower the belt"; raising the robot moves the whole window.
- [ ] Confirm the calculation against the machine (what rubs, what clears) before acting.

## Shaped by

- CG000126 RCH-001 R1/R2, RCH-002 R0–R4 (Nov 2026).
- CG000126 vertical reach, 16 Dec 2026 — R2 ([note](../projects/CG000126/robot-reach-vertical.md)).