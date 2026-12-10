---
cluster: playbooks
description: Rules D1–D4 for every RoboTechMech drawing and data sheet (title block RTM-TB-A3, third angle, views from the 3D model, layout check, honest content), plus the title-block layout.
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
  - third-angle
  - robot-data-sheet
title: Drawing standard
type: playbook
---
# Drawing standard

Approved by Nimish (2026-12-10). Applies to every drawing: parts, assemblies, data sheets. First used on the CG000126 pouch-gripper robot data sheets. Related: [CAD workflow rules](./cad-workflow-rules.md) (associativity, vendor packages), [Machine design checks](./machine-design-checks.md).

## Rules

### D1 – Sheet standard

- [ ] Every drawing uses the RoboTechMech title block **RTM-TB-A3** (layout below) with the **RTM logo** at full resolution.
- [ ] **PROJECT** cell holds the project code (e.g. `CG000126`). **No customer field.**
- [ ] Author **Nimish Bhatt** in the DRAWN cell and in the file metadata.
- [ ] Projection is **always third angle**, shown by the ISO symbol and the words "third angle".
- [ ] Revision note: latest revision first, at most two lines. The full history lives in the project notes.

### D2 – Views come from the 3D model

- [ ] Don't use a CAD tool's drawing feature when it falls short (SolidCraft's does). Export views from the model and build the sheet from them.
- [ ] Before exporting, hide reference and product bodies (display only, don't save).
- [ ] Use one fixed camera set per tool. SolidCraft (Z up, `file.export_view_dxf`): front = yaw 0 (seen from −Y), right = yaw −π/2, left = yaw +π/2, bottom = pitch −π/2; target [0, 0, −80], distance 500000, fov 0.0012 (near-orthographic), curves "arcs", zero "origin"; use the VISIBLE layer only.
- [ ] Place the views in third angle: right view on the right of the front, left on the left, top above, bottom below. Name them FRONT / RIGHT / BOTTOM etc.
- [ ] Check the view extents after export (size, and mirroring against the previous export).

### D3 – Layout check

- [ ] View labels **below** the views, with name and scale.
- [ ] Dimensions clear of the views, the title block and each other.
- [ ] Render every sheet and look at it before delivery.
- [ ] Text stays readable when an A3 sheet is printed on A4: smallest text at least 3.6 mm on A3 (about 7 pt on A4). Split onto more sheets rather than shrink the text.

### D4 – Honest content

- [ ] A data sheet carries the key interface sizes its user needs. Gripper data sheets show the **Z height H**: flange face (tool0) to the top-most free cup lip point, at the middle lock, dimensioned on the front view and listed in the key data. They also carry tool data, TCPs, payload data, the load-diagram check and motion notes for the automation engineer (speeds, accelerations, pick/place sequence).
- [ ] Anything where the model does not yet match a known requirement (wrong fasteners, a height not modelled, an open design choice) is flagged on the sheet itself, and the STATUS cell says `PRELIMINARY` or `DRAFT` until it is fixed.

## Title block RTM-TB-A3: layout

180 × 61 mm, bottom-right corner of the A3 frame (frame 10 mm from the sheet edge). Cell rectangles in mm from the block's bottom-right corner (x to the left is negative, y up). Rows from the bottom:

| Row (y mm) | Cells (x mm) |
|---|---|
| 1 (0–14) | TITLE (−180…−90) · ASSEMBLY / PART NO. (−90…−45) · DRAWING NO. (−45…0) |
| 2 (14–24) | DRAWN (−180…−148) · CHECKED (−148…−116) · APPROVED (−116…−84) · DATE (−84…−58) · REV (−58…−46) · SHEET (−46…−35) |
| 3 (24–36) | PROJECT (−180…−110) · MASS (−110…−80) · SCALE (−80…−55) · PROJECTION (−55…−35, rows 3–4) |
| 4 (36–48) | Document-type row (−180…−55), see below |
| 5 (48–61) | REVISION NOTE (−180…−100) · STATUS (−100…−55) · SIZE (−55…−35) |
| 2–5 (14–61) | Logo cell (−35…0): `company_assets/RoboTechMech_logo.png`, 32 mm wide, centred, never resampled |

**Document-type row (row 4)** changes with the drawing type:

- Data sheet / assembly: DOCUMENT TYPE (−180…−120) · UNITS (−120…−55)
- Part drawing: MATERIAL · QTY · FINISH / Ra · GENERAL TOLERANCE *(cell widths to be set on the first part drawing)*

Other cell content:

- Drawing number `<project code>-<area>-<item>` (e.g. `CG000126-EOAT-5L6L`); assembly/part number in its own cell (e.g. `PG-5L6L-000`).
- Date `YYYY-MM-DD`; sheet `n/N`.
- Third-angle symbol: the cone's side view on the left, with its narrow end towards the two circles on the right.
- Small grey cell label at the top-left of each cell; the value below it.
- Don't repeat title-block content (mass, scale, drawn-by, date, revision, project) in notes or view labels.

## Tools and files

All in Claude storage on G:.

- Generator: `pouch_gripper/drawings/RTM_datasheet_gds.py` (`title_block()` draws RTM-TB-A3).
- Per-job configs: `PG_datasheets_make_all.py`.
- Cell definition: `company_assets/RoboTechMech_title_block_RTM-TB-A3.json`.

## Shaped by

- CG000126 pouch-gripper data sheets (5L6L rev C, 1L2L rev B, 3L4L rev B), 2026-12-10.
