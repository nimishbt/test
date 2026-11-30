---
title: primary — IRB 360-6/1600 SolidCraft model
description: "Jointed SolidCraft mechanism model of the ABB IRB 360-6/1600 delta with a verified work-volume solid: geometry, decisions, modelling lessons, open issues."
type: project-note
status: concept
cluster: projects
tags:
  - project
  - delta-robot
  - abb
  - solidcraft
  - cad
---
# primary — IRB 360-6/1600 SolidCraft model

Part of [primary](./brief.md). Component reference: [ABB IRB 360 FlexPicker](../../components/abb-irb-360-flexpicker.md). Built 2026-11-14 to 2026-11-16 with Claude driving SolidCraft.

## Files

| File | Location |
| --- | --- |
| Mechanism model | `G:\My Drive\Claude\Primary\IRB360_6-1600_mechanism.sc` (saved 2026-11-14) |
| ABB source CAD | `G:\My Drive\Claude\Primary\IRB360_6-1600-STD-4D_rev05_STEP_J` (21 STEP parts) |
| Reference spec | ABB product specification 3HAC079010-001 Rev F (IRB 360 on OmniCore) — [ingested Markdown copy](../../external-sources/abb-irb360-omnicore-3hac079010-001-revF/index.md), 2026-11-28 |

## What the model has

- 3 revolute axes.
- Ball-joint lower-rod pairs with a "parallel" relation per pair.
- Spring clamps rigid to rod _1.
- Axis-4 telescopic shaft with two cross-piece U-joints and a slider.
- Work-volume solid at 10 % opacity, verified against the spec.
- To pose it: use `joint.reach` on `MovingPlate`.

## Geometry

From the ABB spec and CAD as recorded in the session note. Specs are not yet checked against an ingested copy of the spec.

| Item | Value |
| --- | --- |
| CAD origin | ABB base frame, Z = 0 at the mounting face |
| Motor axes | Z = -275 mm (spec dim F = 275) |
| Cover top | Z = +69 mm |
| Upper-arm pivots | (200, 0, -275) mm, rotated 0 / -120 / +120° |
| Upper arm length | 500 mm |
| Elbow ball centres | ±50 mm along the hinge axis |
| Lower rods | 1106.2 mm ball to ball |
| Plate ball centres at home | (48, ±50, -1168.385) mm |
| Tool flange (TCP) face at home, arms level | Z = -1230.885 mm |
| Work volume | R800 cylinder from Z -1107.5 to -1412.5 mm (305 mm tall), then a 155 mm cone to R600 at Z -1567.5 mm |
| Work-volume solid volume | 853,466,004 mm³ |
| Arm angles over the envelope | about -38 to +91° |
| Telescopic shaft over the envelope | -123 to +471 mm |
| All arms at top-centre of envelope | -15.9° |

The spec gives no axis angle limits or shaft stroke, so none are set in the model.

## Decisions

- **Keep the rev03 LA_CU / LA_CL parts.** They are the spring clamps holding each lower-rod pair onto the balls, not an older arm revision. rev04 LA_1/_2 are the only lower-arm rods. (My decision; I'd asked for the most recent arms, and no swap was needed.)
- **Work-volume opacity 0.1** (90 % see-through). Not confirmed that this is what I meant.

## Modelling lessons

Candidates for a `lessons/` page.

- Ball-to-ball rod pairs alone let the delta plate twist (anti-parallelogram). Add a "parallel" relation per rod pair, which is what the spring clamps do physically.
- `joint.reach` refuses closed loops over 64 joint values. A universal joint as ball + perpendicular costs 8 values; rebuild it as a small cross part with two revolutes (2 values).
- Relations created at the same point often need `flip: true`, otherwise you get a 180° conflict.
- Driving one axis lets the undriven axes drift. Pose a delta with `joint.reach` on the plate instead.
- Reach results were verified against an independent Python delta IK/FK to 0.01° at 9 envelope points.
- Joint geometry came from `body_topology` cylinders and sphere fits to edge points (Python least squares).
- Add joints as-built: the open chain in one batch, each loop-closing joint separately, checkpoint before changes.
- Check the envelope against the rendered PDF figures (spec pages 13, 34, 35), not only the extracted text.
- First attempt let the plate twist; it was only caught when I asked for the envelope to be rechecked.

## Open issues

- [ ] Base imported with 3 of 12 solids missing (pcurve failures).
- [ ] Confirm the work-volume opacity meaning.
- [ ] Axis angle limits and telescope stroke not set.
- [ ] SolidCraft only opens and saves inside its own temp folder; files are copied in and out of G: via the device bridge.
- [ ] 2026-11-14 check: model open from `AppData\Local\Temp\solidcraft-mcp-…`; one lower-rod face (LA2_2) not displayed (cosmetic); no parameters (mounting/belt height) yet. Save back to the Primary folder on G:.
- [ ] Variant question: why 6/1600 rather than 1/1130 or 3/1130 for pita stacking (see brief).

## Sources

My Google Drive records (not yet ingested):

- `primary - pita primary packaging machine - 2026-11-16.md`
- `2026-11-16 0733 - primary + Venturi - IRB360 SolidCraft mechanism, venturi ejector start.md`
