---
title: primary — brief
description: "Pita bread primary packaging machine: ABB delta robots with vision and conveyor tracking pick random pitas, form stacks of 6, feed a flow wrapper or Multivac."
type: project
status: concept
industry: food — bakery primary packaging
disciplines:
  - mechanical
  - robotics
  - vision
  - controls
  - electrical
  - pneumatics
  - safety
started: on or before 2026-11-08 (exact date not recorded)
owner: me
drive_folder: G:\.shortcut-targets-by-id\1h0BzXrjFqtU6oKT5K3iEIYASNFCPt8tG\Nimish Bhatt\Claude\Primary (previously G:\My Drive\Claude\Primary)
related_projects:
  - Venturi (in-house vacuum ejector)
cluster: projects
tags:
  - project
  - delta-robot
  - food
  - washdown
  - pita
author: Nimish Bhatt
---
# primary — brief

Project name I chose: "primary". Run start to end, concept through completion. **Stage: concept.** No customer or project code recorded yet; the folder name uses `tbd` until they are known.

Everything here comes from my Drive project files listed under [Sources](#sources). "(AI)" marks something the assistant suggested that I haven't confirmed.

## Goal

A primary packaging machine for pita bread:

- ABB delta robots at very high picks/min, with a vision system and conveyor tracking, pick **randomly oriented** incoming pitas.
- The robots form **stacks of 6** and place them on a conveyor going to either a **flow wrap machine** or a **Multivac** machine.
- On the Multivac route, a **second set of robots** transfers stacks into packs, which are then vacuum packed.
- Everything food grade and washdown.

## Product data

| Item | Value | Source |
| --- | --- | --- |
| SKU | T130, oval pita | project file 2026-11-16 |
| Size, nominal | 180 × 100 mm | same |
| Size range | 162 × 90 to 198 × 110 mm | same |
| Thickness | 10 mm | same |
| Mass | 60 g | same |
| Stack | 6 pitas, about 360 g, about 60 mm tall | same |

## Key requirements

| Requirement | Target | Source |
| --- | --- | --- |
| Throughput | Defined in **picks/min** (one pita per pick), since that maps directly to robot performance. Stacks/min = picks/min ÷ 6. **Placeholder: 1440 picks/min for the whole machine (240 stacks/min)** — to be refined; Claude must remind me to confirm it before using it for machine-architecture calculations | my decision, 2026-11-28 |
| Part variants | T130 is the design SKU; other SKUs likely and will be added later, so design to an SKU envelope | this chat, 2026-11-08 |
| Infeed | Random orientation; rate and lane layout not given | open item |
| Downstream | Flow wrapper or Multivac; models and formats not given | open item |
| Hygiene | Food grade, washdown; target standard not given | project file / open item |
| Footprint / site | Not given | open item |
| Budget / deadline | Not given | — |

## Discipline scope

- **Robotics / motion:** ABB delta robots for pick-and-stack, plus a second robot set for Multivac pack loading. IRB 360 washdown (IP69K) likely; IRB 365 is IP54 and unsuitable (AI). Preliminary robot count done at about 100 picks/min per robot (AI; required rate not given). SolidCraft mechanism model of the IRB 360-6/1600: see [IRB 360-6/1600 model](./irb360-model.md).
- **Vision:** locates randomly oriented pitas for picking. Camera, lighting and software not chosen.
- **Controls:** conveyor tracking to the robots. Platform not chosen.
- **Pneumatics / gripping:** vacuum pick of a 60 g pita. This is the first application for the in-house Venturi vacuum ejector project; assumptions there are not yet confirmed (see [Related](#related)).
- **Mechanical:** frames, conveyors, stack forming; washdown design throughout.
- **Electrical:** not started.
- **Safety:** not started. A high-speed delta cell needs guarding and a risk assessment (see [Risks and unknowns](#risks-and-unknowns)).

## Design implications of the product (AI, not confirmed)

- Oval (about 1.8:1), so orientation matters: vision must report angle, axis 4 rotates each pita (at most ±90°), which adds cycle time.
- Gripper sized to the **smallest** SKU's MIN size; stack guides, pack length and Multivac cavity sized to the **largest** SKU's MAX.
- Belt width per lane set by the max length (198 mm), since pitas arrive at any angle.
- At 10 mm thick, a pita lying on another may fool 2D vision; decide 2D vs height/3D check.
- Multi-SKU: per-SKU vision recipe; change parts or adjustable guides; robot count sized on the worst-case SKU.
- Stack place height rises 10 mm per layer (per-layer Z offset vs fixed-height drop: test on samples).

## Simulation plan (AI, agreed in principle)

Free tools first, ABB tools last:

1. Rate and robot-count calculation (Claude, Python).
2. Pick-zone flow simulation: random pitas, belt speed, robot zones, allocation, missed picks. **Next step; start with a 300–900 pitas/min sweep.**
3. Delta motion and cycle-time analysis, incl. rotation and layer heights, peak acceleration vs vacuum hold.
4. Line buffer simulation (SimPy) to flow wrapper / Multivac.
5. Concept 3D layout, reach and collision: **SolidCraft** (replaces FreeCAD).
6. Frame stiffness/vibration: SolidWorks Simulation if licensed, else CalculiX on a STEP export. Open item.
7. Vacuum/gripper: bench test on real pitas; leakage can't be simulated reliably.
8. RobotStudio 30-day Premium trial only once the layout is ready (basic mode can't build stations). Ask ABB for a PickMaster Twin evaluation or for them to run the simulation.

## CAD workflow for this project

- Conceptual 3D only in SolidCraft (my decision, 2026-11-14), exported as STEP skeleton.
- Detailed design done manually in SolidWorks by the team, from modelling instruction documents Claude writes, one per sub-assembly. Each has: scope and owner, reference geometry and fixed interfaces, part list (material, stock, finish), modelling steps, hygienic design rules, bought-out items, hand-back checklist, open points.
- Needed from me: company SolidWorks template, naming and part-numbering standards (else Claude proposes a set).

## Constraints and assumptions

- Food contact and washdown for everything.
- ABB delta robots (my choice of brand).
- Assumed, not confirmed: about 100 picks/min per robot (AI).

## Risks and unknowns

- **Washdown vs robot variant (from the spec):** WashDown (IP67) and Stainless (IP69K) arm systems are not offered on IRB 360-1/1600, 8/1130 or 6/1600; only 1/1130 and 3/1130. The 6/1600 in our model cannot be washdown as specified. See [ABB IRB 360 FlexPicker](../../components/abb-irb-360-flexpicker.md). Confirm with ABB.
- **Rate unknown.** Robot count, layout and cost all hang on it.
- **Pita behaviour:** floppiness, and whether it arrives warm or cooled, are unknown. Both affect vacuum pick and stacking.
- **Vacuum pick leakage through the bread** is the biggest unknown for the gripper (from the Venturi work, AI estimate).
- **Safety:** robot stopping data now sourced (see [ABB IRB 360 FlexPicker — stopping distances](../../components/abb-irb-360-flexpicker.md)): washdown 1/1130 and 3/1130 stop in up to ≈ 0.8 m (Cat 1, worst case) / 0.65–0.69 m (Cat 0). Guarding, safety distances and required PL still need ISO 13855 / 13849 sources (TODO: needs source). Start a risk assessment once the layout exists.

## Open items

- [ ] Confirm machine rate: placeholder 1440 picks/min (whole machine). Remind me before any architecture calculation uses it. Also: gross infeed or good output?
- [ ] Pita floppiness; warm or cooled
- [ ] Infeed rate and lane configuration
- [ ] Flow wrapper and Multivac: model and format
- [ ] Target hygiene standard
- [ ] Customer, project code, site constraints
- [ ] Team member names and roles
- [ ] Relation to project FB000625 (pita breads, original order) and FB000625-1025 (repeat) — not stated
- [ ] Then: robot-count and throughput calculation
- [ ] Full SKU list (template size, pitas per stack, stacks/min per SKU)
- [ ] Robot variant: model is IRB 360-6/1600; AI suggested 1/1130 or 3/1130 (or 1/1600 for reach) for single-pita stacking. Is 6/1600 meant for the Multivac stack transfer?
- [ ] Does our SolidWorks licence include Simulation (frame FEA)?
- [ ] Company SolidWorks standards for the modelling instructions

## How I want it run

- One dedicated chat as the central hub: timeline chart, full BOM, simulations and motion analysis, distributing work across the team, and planning related work trips.
- Workstreams proposed by the AI (not confirmed): requirements, concept/layout, throughput/simulation, motion analysis, detailed design, electrical/controls, BOM, timeline, team/travel.
- Ask with options and list assumptions; don't assume.

## Decisions

- Keep the rev03 LA_CU / LA_CL parts in the IRB 360 model: they are spring clamps, not old arms (my decision, 2026-11-14). Details in [IRB 360-6/1600 model](./irb360-model.md).
- CAD workflow for this project follows [0001](../../decisions/0001-cad-library-and-project-data-storage.md) and [0002](../../decisions/0002-solidcraft-concept-solidworks-final.md).

## Related

- [IRB 360-6/1600 SolidCraft model](./irb360-model.md)
- Venturi: in-house venturi vacuum ejector, first application is this pita pick. Not yet a KB project.
- Risk assessment: not started
- Commissioning log: not started
- Retrospective: not started

## Sources

Ingested:

- [ABB IRB 360 (OmniCore) product specification 3HAC079010-001 Rev F](../../external-sources/abb-irb360-omnicore-3hac079010-001-revF/index.md) — load diagrams, working space, mounting loads, cycle times, washdown variants.


My own project records in Google Drive (not yet ingested into `external-sources/`):

- `primary - pita primary packaging machine - 2026-11-16.md` (project context file, latest version)
- `2026-11-16 0733 - primary + Venturi - IRB360 SolidCraft mechanism, venturi ejector start.md` (session note)
- `work - other project codes - 2026-11-10.md` (project code list)
