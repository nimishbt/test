---
author: Nimish Bhatt
category: robot — delta
cluster: components
controller: OmniCore C30
description: ABB 4-axis delta robot family (1–8 kg, 1130/1600 mm) for high-speed pick and place; reference data for sizing, frame design, washdown and option selection.
family: IRB 360 FlexPicker
last_verified: 2026-11-28
manufacturer: ABB
sources:
  - resource: ../external-sources/abb-irb360-omnicore-3hac079010-001-revF/index.md
  - resource: ../external-sources/abb-robot-stopping-distances-3hac048645-001-revAF/17_IRB_360.md
spec_document: 3HAC079010-001 Rev F (checked in 2026-04-27)
tags:
  - component
  - robot
  - delta-robot
  - abb
  - washdown
  - food
title: ABB IRB 360 FlexPicker (OmniCore)
type: component
used_in:
  - projects/2026-tbd-primary/brief
verdict: untested
---
## Summary

ABB's 4-axis delta (parallel) robot for high-speed pick and place, on the OmniCore C30 controller. Up to 10 g acceleration, up to 8 kg handling capacity and "up to 200 picks per minute (defined by cycle and load)". Vision-guided random-flow picking with conveyor tracking runs through PickMaster Twin, up to 10 robots per application. Source: [1.1 Structure](../external-sources/abb-irb360-omnicore-3hac079010-001-revF/01_structure_and_variants.md).

All values below are from ABB product specification **3HAC079010-001 Rev F** ([ingested copy](../external-sources/abb-irb360-omnicore-3hac079010-001-revF/index.md)), a Markdown conversion. For numbers a design depends on, confirm against the figure images in that folder or the ABB PDF.

## Key specs

### Variants and dimensions

Working space = cylinder of radius R and height B, then a cone of height C. A = distance from mounting face to bottom of the cylinder section. ([1.1.3](../external-sources/abb-irb360-omnicore-3hac079010-001-revF/01_structure_and_variants.md))

| Variant | Option | Payload (kg) | Work dia. (mm) | A (mm) | B cylinder (mm) | C cone (mm) | Accel. x,y,z (m/s²) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| IRB 360-1/1130 | 3300-22 | 1 | 1130 | 865 | 250 | 50 | 150 |
| IRB 360-3/1130 | 3300-23 | 3 | 1130 | 865 | 250 | 50 | 100 |
| IRB 360-8/1130 | 3300-25 | 8 | 1130 | 892 | 250 | 100 | 100 |
| IRB 360-1/1600 | 3300-24 | 1 | 1600 | 1112 | 300 | 50 | 150 |
| IRB 360-6/1600 | 3300-26 | 6 | 1600 | 1107.5 | 305 | 155 | 100 |

Payload includes the gripper. Extreme-position table (A–F, R per variant) and figure: [1.6.1](../external-sources/abb-irb360-omnicore-3hac079010-001-revF/05_maintenance_motion_and_cycle_times.md). Motor axis plane F = 275 mm below the mounting face on all variants.

### Washdown and option compatibility — check first

| Arm system option | Protection | IP (IEC 529) | Not available on |
| --- | --- | --- | --- |
| 3328-1 Standard | Standard | IP54 | (not with Cleanroom 3351-5) |
| 3328-2 WashDown | Wash-Down | IP67 | **1/1600, 8/1130, 6/1600** |
| 3328-3 Stainless | Wash-Down Stainless (WDS) | IP69K | **1/1600, 8/1130, 6/1600** |

Per the options table, **only IRB 360-1/1130 and 3/1130 can take the WashDown or Stainless arm system.** Base box: 3327-1 Standard/WashDown, 3327-2 Stainless. Cleanroom 3351-5 (ISO class 5, IP54) not on 8/1130 or 6/1600. "No axis 4" 3329-1 not with Stainless arms. ([2.2](../external-sources/abb-irb360-omnicore-3hac079010-001-revF/06_variants_options_and_accessories.md), [1.3.2](../external-sources/abb-irb360-omnicore-3hac079010-001-revF/03_installation.md)) Confirm with ABB for current availability.

Stainless washdown version: stainless base; delta plate, arms and telescopic shaft stainless/composite. Verified detergents: Topaz MD4 3 %, Topaz CL2 3 %, Topaz AC3 3 %, P3-topactive DES 1 %. Materials comply with USDA/FDA 21 CFR (parts 100–199) as of 31 Dec 2007; **intended use is incidental food contact; any gripper must be investigated separately.** ([1.1.1](../external-sources/abb-irb360-omnicore-3hac079010-001-revF/01_structure_and_variants.md))

### Mass, environment, power

| Spec | Value | Source |
| --- | --- | --- |
| Manipulator mass | 120 kg Standard/WashDown; 145 kg Stainless WashDown | [1.1.3](../external-sources/abb-irb360-omnicore-3hac079010-001-revF/01_structure_and_variants.md) |
| Ambient, operating | 0 to +45 °C; warm-up recommended < 10 °C, mandatory < 5 °C | [1.3.2](../external-sources/abb-irb360-omnicore-3hac079010-001-revF/03_installation.md) |
| Transport/storage | −25 to +55 °C | same |
| Humidity | max 95 % at constant temperature | same |
| Noise | < 70 dB(A) Leq outside working space | [1.1.3](../external-sources/abb-irb360-omnicore-3hac079010-001-revF/01_structure_and_variants.md) |
| Power | 0.477 kW, typical pick-and-place cycle, 1 kg (IRB 360/1) | same |
| Explosive atmosphere | not allowed | [1.3.2](../external-sources/abb-irb360-omnicore-3hac079010-001-revF/03_installation.md) |

### Payload, inertia and extra loads

| Variant | Load diagram valid for J0zz | Max J0zz | Figure |
| --- | --- | --- | --- |
| 1/1130, 1/1600, 1/800 | 0 – 0.0018 kgm² | 0.012 kgm² at L = 0 | fig_07 |
| 3/1130 | 0 – 0.0212 kgm² | 0.055 kgm² (allowed L falls linearly to 0) | fig_08, fig_09 (J0zz 0.04) |
| 8/1130 | 0 – 0.1 kgm² | 0.15 kgm² | fig_10 |
| 6/1600 | 0 – 0.1 kgm² | 0.15 kgm² | fig_11 |

- L = horizontal offset of the load CG from axis 4; best performance at L = 0. Allowed L vs Z per payload: read from the load-diagram figures ([1.4.2](../external-sources/abb-irb360-omnicore-3hac079010-001-revF/04_load_diagrams_and_mechanical_interface.md)); values not transcribed here yet.
- tooldata (gripper) and loaddata (product) with mass, CG and inertia are mandatory. Loads outside the diagram or wrong load data void the warranty.
- Large Z offsets / soft grippers: use AccSet and/or TuneServo against tool vibration.
- Arm-mounted equipment: M1 (lower arm) and M2 (upper arm) up to 175 g each at full performance; above that define extra load (M − 175 g) in TCP 0; max 350 g each. Not needed with the vacuum-system or medium-hose options. Hoses on arms max 300 g/m. ([1.4.2, 1.3.1](../external-sources/abb-irb360-omnicore-3hac079010-001-revF/04_load_diagrams_and_mechanical_interface.md))

### Motion and accuracy

| Spec | Value |
| --- | --- |
| Max velocity | 10 m/s (x, y, z); 2880 °/s (θ) |
| Max acceleration θ | 1200 rad/s² (all variants) |
| Axis 4 backlash | 0.8° Standard; 1.0° Wash-Down; 0.8° Wash-Down Stainless |
| Repeatability RP | 0.03–0.10 mm (variant/load) |
| Path accuracy AT | 0.42–2.32 mm (variant/load) |
| Pose stabilisation Pst (0.2 mm) | 1/1130 family 0.03–0.05 s; 1/1600 at 1 kg 0.08 s; 6/1600 at 6 kg 0.38 s |
| Stopping distances/times | separate doc 3HAC048645-001 (not ingested) |

Source: [1.6](../external-sources/abb-irb360-omnicore-3hac079010-001-revF/05_maintenance_motion_and_cycle_times.md). Full ISO 9283 tables there.

### Typical cycle times (picks/min)

Cycle 1 = 25/305/25 mm, Cycle 2 = 90/400/90 mm, both with 90° axis-4 rotation and 35 ms air at pick and at place. **Valid for Standard and WashDown; Stainless not stated.** ([1.7](../external-sources/abb-irb360-omnicore-3hac079010-001-revF/05_maintenance_motion_and_cycle_times.md))

| Variant | Load | Cycle 1 | Cycle 2 |
| --- | --- | --- | --- |
| 1/1130 | 0.1 kg | 200 | 135 |
| 1/1130 | 1.0 kg | 170 | 120 |
| 3/1130 | 0.1 kg | 150 | 100 |
| 3/1130 | 1.0 kg | 150 | 100 |
| 3/1130 | 3.0 kg | 115 | 80 |
| 8/1130 | 1 / 4 / 8 kg | 160 / 140 / 100 | 110 / 90 / 65 |
| 1/1600 | 0.1 kg | 170 | 120 |
| 1/1600 | 1.0 kg | 150 | 110 |
| 6/1600 | 1 / 3 / 6 kg | 140 / 125 / 100 | 105 / 95 / 75 |

These are catalogue cycles on a fixed path, not random-flow tracked picking.

## Mounting and frame design

| Spec | 1/1130, 3/1130, 1/1600 (and 1/800) | 8/1130, 6/1600 |
| --- | --- | --- |
| Fx | ±330 N | ±550 N |
| Fy | ±260 N | ±500 N |
| Fz | −1500 ±170 N | −1500 ±460 N |
| Mx | ±200 Nm | ±380 Nm |
| My | ±230 Nm | ±440 Nm |
| Mz | ±100 Nm | ±180 Nm |
| Frame lowest natural frequency (robot mounted) | **> 17 Hz** | **> 40 Hz** |

Max loads in operation, base coordinate system. Frame not supplied by ABB. TuneServo can adapt to a non-optimal foundation. ([1.3.3](../external-sources/abb-irb360-omnicore-3hac079010-001-revF/03_installation.md))

- Three support points on flat surfaces, **0.5 mm flatness**; shim if needed (fig_04).
- Screws: M12 × (50) 8.8 (yield 640 N/mm²) or M12 × (50) A2-70 (yield 450 N/mm²); **70 Nm**. Hole detail M12 / Ø24 H8 (fig_06).
- Waterproof joint stack: bonded seal washer + EPDM washer compressed 50 % + metal spacer (fig_05).
- Tool flange screws: **12.9 only**.
- Flange interface 1/1130, 3/1130, 1/1600: ×25 h8 × 6 deep, ×14 H8 × 4 deep, R1/4" port, key grip 22 × 5.5 mm (fig_14). 6/1600 and 8/1130: different flange, fig_15 (not transcribed). No-axis-4 plate: fig_16.

## Cables and controller

- Manipulator cable 3 / 7 / 15 m (3200-1/2/3). EMC: total cable length controller–robot max 30 m.
- Mains cable options 3203-x need OmniCore E10 (3000-105) or C30 (3000-130).
- Warranty 438-1: 12 months from customer delivery or 18 months from factory shipment, whichever first; extensions 438-2/4/5/6/7; stock warranty 438-8. Yearly preventive maintenance by ABB required during warranty.

Source: [2.3–2.4](../external-sources/abb-irb360-omnicore-3hac079010-001-revF/06_variants_options_and_accessories.md).

## Safety

Designed to ISO 10218-1:2025; deviations listed in the declaration of incorporation. UL 1740 / CSA Z434 as options. ([1.2](../external-sources/abb-irb360-omnicore-3hac079010-001-revF/02_safety_standards.md))

### Stopping distances and times

From ABB 3HAC048645-001 Rev AF ([IRB 360 chapter](../external-sources/abb-robot-stopping-distances-3hac048645-001-revAF/17_IRB_360.md), [how to read the data](../external-sources/abb-robot-stopping-distances-3hac048645-001-revAF/01_about_the_data.md)). Stop categories per IEC 60204-1. For deltas, values are for all axes moving together and are **linear TCP distances in metres**. Normal hardware/software delays are included. ABB: the braking distance must be validated for each application.

**Category 0** (uncontrolled stop: max speed, arm fully stretched, max load):

| Variant | Standard | Wash down | 3AXES | Stainless |
| --- | --- | --- | --- | --- |
| 0.8 m 1 kg | 0.57 m / 0.18 s | 0.56 m / 0.18 s | 0.57 m / 0.17 s | — |
| 1.13 m 1 kg | 0.69 m / 0.19 s | 0.69 m / 0.19 s | 0.73 m / 0.18 s | 0.67 m / 0.19 s |
| 1.13 m 3 kg | 0.65 m / 0.21 s | 0.65 m / 0.21 s | 0.62 m / 0.20 s | 0.64 m / 0.22 s |
| 1.13 m 8 kg | 0.65 m / 0.33 s | — | — | — |
| 1.6 m 1 kg | 0.90 m / 0.22 s | — | — | — |
| 1.6 m 6 kg | 0.93 m / 0.36 s | — | — | — |

Only Standard data exists for 8/1130, 1/1600 and 6/1600, which matches the washdown option limits above.

**Category 1** (controlled stop): graphs of distance and time vs TCP speed at 33/66/100 % load, per protection type. Read off the Wash Down graphs (approximate, ±0.02 m / ±0.005 s; check the figure before use):

| Variant (Wash Down) | Distance, worst case | Time, worst case | At 3 m/s (100 % load) |
| --- | --- | --- | --- |
| 1.13 m 1 kg | ≈ 0.84 m (33 % load, ≥ 9.6 m/s) | ≈ 0.21 s | ≈ 0.25 m, ≈ 0.18 s |
| 1.13 m 3 kg | ≈ 0.78 m (33 % load, ≥ 7.8 m/s) | ≈ 0.24 s | ≈ 0.32 m, ≈ 0.20 s |

- **Cat 1 worst-case distance exceeds Cat 0** for these variants, and lighter loads give the longest distances at top speed (stop-delay effect explained in the source). Use the Cat 1 graphs, at the real max TCP speed, for safety distances when Cat 1 stops are used.
- Limiting TCP speed in the program or with SafeMove-type speed supervision shortens the distance; any such limit must come from a validated safety function (TODO: needs source for the OmniCore safety option).
- Figures: `images/17_IRB_360/` in the source folder. Time-graph legends are mislabelled "z0"; colours match the distance graphs (blue 33 %, green 66 %, red 100 %).
- Safety distances, required PL and guarding are not derived here: they need ISO 13855 / ISO 13849 sources (TODO: needs source).

## CAD files

Models live in the Google Drive library (see [0001](../decisions/0001-cad-library-and-project-data-storage.md)). This page links to them; it does not store them.

| File | Format | Drive link | Source / download date |
| --- | --- | --- | --- |
| IRB 360-6/1600 3D | STEP (ABB rev05, 21 parts) | Primary project folder (not yet in the library) | ABB; see [IRB 360-6/1600 model](../projects/2026-tbd-primary/irb360-model.md) |
| IRB 360-6/1600 jointed concept model | SolidCraft .sc | Primary project folder | built 2026-11-14 |
| Other variants | STEP | | not downloaded |

## Integration notes

- PickMaster Twin for vision-guided random-flow picking with conveyor tracking, up to 10 robots and 10 cameras; licensed separately.
- Collision detection is basic (torque deviation); advanced Collision Detection is an OmniCore option.
- Maintenance: AC motors maintenance-free; oil in gearboxes; fixed cabling. Intervals in product manual 3HAC030005-001.
- Related docs: OmniCore C line RW7 spec 3HAC065034-001; product manual 3HAC030005-001; stopping distances 3HAC048645-001.

## Field experience

None yet. Used in [primary](../projects/2026-tbd-primary/brief.md) (concept).

## Alternatives

- ABB IRB 365 (5-axis, 1.5 kg) — IP54 per public catalogue, so not washdown (not ingested).
- [ABB IRB 390 FlexPacker](abb-irb-390-flexpacker.md) (up to 15 kg, IRC5, IP67).

## Verdict

Untested. Open: transcribe the load-diagram L/Z limits for 1/1130 and 3/1130; confirm washdown option availability with ABB.
