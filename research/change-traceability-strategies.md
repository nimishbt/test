---
author: Nimish Bhatt
created: 2026-12-17
description: "Ideation (research phase): strategies to trace design changes across interconnected actuators, sensors and electrics, and across interlinked mechanical assemblies with motion. To become playbooks once implemented."
status: draft
tags:
  - research
  - provisional
  - traceability
  - change-management
  - controls
  - mechanical
  - interfaces
title: Change traceability — electrical/pneumatic loops and interlinked moving assemblies
type: research-note
---
> **Research phase — ideation only.** Strategies discussed with Claude on 2026-12-17. Nothing here is implemented yet. Move to `playbooks/` once a strategy has been used on a real cell (likely CG000126 first). Agent-proposed from general engineering practice; no external sources ingested yet.

## Question

Many electrical devices, actuators and sensors are interconnected, and mechanical assemblies with motion depend on each other. Every design change means backtracking by memory to check each loop and each neighbouring assembly. What strategies make the impact of a change visible and the recheck repeatable?

## Sources cited

- None yet. Standards named below (IEC 81346, IEC 60848) are from general knowledge (TODO: needs source — ingest before promoting).

## Findings

### A. Electrical, pneumatic and control loops

1. **One tag per device, used everywhere.** IEC 81346 reference designation (e.g. `=S1-1A1` cylinder, `=S1-1Y1` valve, `=S1-1B1` sensor), identical in CAD part name, pneumatic schematic, EPLAN page, PLC symbol and HMI alarm. EPLAN already works with these designations.
2. **Tag register = single source of truth.** One row per tag; columns: function, CAD part/assembly, pneumatic (valve, port, tube size), EPLAN page/terminal, PLC IO address, sequence step, interlocks, safety function. No new tag without a row.
3. **Function loops, not device lists.** Per motion: command → valve → actuator → feedback sensors → interlocks → alarm. Changes are reviewed loop by loop.
4. **Cause-and-effect matrix for interlocks.** Rows = causes (sensors, robot states, safety devices), columns = effects (actuators), X where one blocks or triggers the other. Shows the impact of changing or removing a sensor; feeds the safety review.
5. **Generated map, never hand-drawn.** Either one KB page per function loop wiki-linked to device pages (backlinks/graph view become the map), or a network diagram generated from the register (nodes = tags, edges = signal/air/power).
6. **Change routine.** Find the tag → list everything linked → tick each affected view (CAD, air, EPLAN, PLC, C&E matrix) → bump revision.
7. **Sequences in GRAFCET (IEC 60848).** Each step names the tags it switches and waits for, linking the sequence back to the register.

Candidate first use: CG000126, starting from the known pneumatic list (17 cylinder valves, 6 vacuum/blow-off valves).

### B. Interlinked mechanical assemblies with motion

1. **Machine skeleton as master.** One layout part with the machine origin, key planes/points and a frame per interface (CG000126 example: robot mount 3150, belt top 1710, receiving station 374 below belt, QC90 flange frame, collation drop point). Assemblies mate only to the skeleton, never to each other's faces.
2. **Interface register.** One row per interface (e.g. I-07 gripper QC90 flange ↔ robot): the two assemblies, owner, reference frame, what is fixed (bolt pattern, height, envelope), allowed limits, revision. If no interface row changes, the change stays inside its assembly; if one does, the row names exactly what to recheck.
3. **Motion envelopes as reserved space.** Swept-volume solid per moving assembly covering full stroke and all adjustments (e.g. all gripper tilt locks) plus product sag. Neighbours check clearance against envelopes, not a frozen pose (lesson: the 9.5° lock, not nominal 12°, was the worst case on the 5L/6L gripper).
4. **Cycle/timing chart for shared space.** Displacement-step diagram shows where each axis is at each step. Envelope overlap is allowed only where the chart proves the two are never there together, and each such overlap is backed by an interlock (links to A4).
5. **Driven numbers, not typed numbers.** Chains such as belt height → gripper Z height → robot mount → drop height as formulas (as `GripperH` already drives `PivotZ`), so one change re-solves the chain and out-of-limit results show immediately.
6. **Automated recheck after every change.** Step each motion through its range, check clearance against envelopes and neighbours, flag gaps below minimum. Can be run in SolidCraft per version; SolidWorks motion-study collision detection (unverified against licence). Turns rule M3 in [Machine design checks](../playbooks/machine-design-checks.md) into a repeatable run.

### C. Further strategies

1. **Classify each change first:** internal (no interface or envelope moves), interface, or envelope/timing. Only the last two need a wider check.
2. **Freeze interfaces early, keep internals free.** Fix interface rows at concept stage.
3. **Design in margins.** Declared clearance budget per interface/envelope (e.g. 5 mm reserved, 2 mm minimum); changes within budget need no neighbour recheck. Today margins are found afterwards (e.g. 7.3 mm under the gussets).
4. **Dependency matrix (DSM).** Assemblies × assemblies, marking dependencies; exposes hidden couplings and what to merge or decouple.
5. **Modular boundaries.** Group parts so each module meets others at as few interfaces as possible (one mounting frame, one motion envelope).
6. **Standard interfaces.** Like the QC90: anything behind a standard interface changes freely. Candidates: standard sensor bracket, standard valve manifold footprint.
7. **One combined map.** Device tags and interface IDs as nodes in one graph; a cylinder links to its valve and PLC address on one side and its mounting interface and envelope on the other. One query answers "what does this change touch?".

## Open questions

- Which strategies to pilot first, and on which cell.
- Where the tag/interface register lives (sheet, KB pages, or EPLAN export) and who owns it.
- Tag scheme details for mechanical interfaces (I-xx) vs IEC 81346 device tags.
- Whether the SolidWorks licence supports motion-study collision detection.
- Ingest IEC 81346 and IEC 60848 references before promoting to playbooks.
