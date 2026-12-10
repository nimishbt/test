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

## Shaped by

- CG000126 RCH-001 R1/R2, RCH-002 R0–R4 (Nov 2026).