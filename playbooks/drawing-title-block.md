---
cluster: playbooks
description: "The one RoboTechMech title block used on every drawing and data sheet: layout, cells, what goes in each, and how drawings are produced."
disciplines:
  - mechanical
  - systems
last_verified: 2026-12-10
owner: me
phase: detailed-design
status: approved
tags:
  - playbook
  - cad
  - drawing
  - title-block
  - robot-data-sheet
title: Drawing title block (RTM-TB-A3)
type: playbook
---
# Drawing title block (RTM-TB-A3)

Approved by Nimish (2026-12-10), first used on the CG000126 pouch-gripper robot data sheets. Part of the [CAD workflow rules](./cad-workflow-rules.md).

## Rules

- [ ] **One title block for every drawing** (parts, assemblies, data sheets): RTM-TB-A3, 180 × 61 mm, bottom-right corner of the A3 frame (frame 10 mm from the sheet edge).
- [ ] **RTM logo on every drawing**, in the logo cell at the right of the block: `company_assets/RoboTechMech_logo.png`, 32 mm wide, centred, embedded at full resolution (never resampled, so it stays sharp when zoomed).
- [ ] **PROJECT cell holds the project code** (e.g. `CG000126`), in bold. **No CUSTOMER field.**
- [ ] **DRAWN is always Nimish Bhatt.** The PDF author metadata is Nimish Bhatt too.
- [ ] Drawing number: `<project code>-<area>-<item>`, e.g. `CG000126-EOAT-5L6L`. Assembly/part number in its own cell, e.g. `PG-5L6L-000`.
- [ ] Date as `YYYY-MM-DD`. Sheet as `n/N`. **Projection: always third angle** (Nimish, 2026-12-10), shown by the ISO symbol (cone side view on the left, its narrow end towards the two circles on the right) and the words "third angle".
- [ ] REVISION NOTE: latest revision first, at most two lines (`C: what changed. B: …`). The full history lives in the project notes.
- [ ] Don't repeat title-block content (mass, scale, drawn-by, date, revision, project) in notes or view labels.
- [ ] Mark data that is not final in STATUS (e.g. `DRAFT – INFO`, `PRELIMINARY`).

## Layout

Cell rectangles in mm from the block's bottom-right corner (x to the left is negative, y up). Rows from the bottom:

| Row (y mm) | Cells (x mm) |
|---|---|
| 1 (0–14) | TITLE (−180…−90) · ASSEMBLY / PART NO. (−90…−45) · DRAWING NO. (−45…0) |
| 2 (14–24) | DRAWN (−180…−148) · CHECKED (−148…−116) · APPROVED (−116…−84) · DATE (−84…−58) · REV (−58…−46) · SHEET (−46…−35) |
| 3 (24–36) | PROJECT (−180…−110) · MASS (−110…−80) · SCALE (−80…−55) · PROJECTION (−55…−35, rows 3–4) |
| 4 (36–48) | Document-type row (−180…−55), see below |
| 5 (48–61) | REVISION NOTE (−180…−100) · STATUS (−100…−55) · SIZE (−55…−35) |
| 2–5 (14–61) | Logo cell (−35…0) |

**Document-type row (row 4)** changes with the drawing type:

- Data sheet / assembly: DOCUMENT TYPE (−180…−120) · UNITS (−120…−55)
- Part drawing: MATERIAL · QTY · FINISH / Ra · GENERAL TOLERANCE *(cell widths to be set on the first part drawing)*

Small grey cell labels at the top-left of each cell; the value below it.

## How drawings are made

- [ ] **Don't use SolidCraft's drawing feature** (still missing basic drawing functions). Export view DXFs from SolidCraft (`file.export_view_dxf`, near-orthographic camera, VISIBLE layer only, hide reference bodies first) and build the sheet in Python.
- [ ] Generator: `pouch_gripper/drawings/RTM_datasheet_gds.py` (`title_block()` draws RTM-TB-A3); per-job configs in `PG_datasheets_make_all.py`. Machine-readable cell definition: `company_assets/RoboTechMech_title_block_RTM-TB-A3.json` (all in Claude storage on G:).
- [ ] Arrange views in **third angle**: the front view as base; right view (seen from +X) on its right, left view on its left, top view above, bottom view below. SolidCraft cameras for view DXFs (Z up): front = yaw 0 (seen from −Y), right = yaw −π/2, left = yaw +π/2, bottom = pitch −π/2. Name views FRONT / RIGHT / BOTTOM etc.
- [ ] View labels below the views, with name and scale. Dimensions clear of views, title block and each other. Render the sheet and check it before delivery.

## Robot data sheets (EOAT)

- [ ] Show the **Z height H** on every gripper data sheet: flange face (tool0) to the top-most free cup lip point, at the middle tilt lock. Dimension it on the side view and list it in the key data.
- [ ] Include tool data, TCPs, payload loaddata and the load-diagram check against the robot product specification (see [CAD workflow rules](./cad-workflow-rules.md)).

## Shaped by

- CG000126 pouch-gripper data sheets (5L6L rev C, 1L2L rev B, 3L4L rev B), 2026-12-10
