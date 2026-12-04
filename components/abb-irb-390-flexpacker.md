---
author: Nimish Bhatt
category: robot — delta
cluster: components
controller: IRC5
description: ABB 4/5-axis delta robot (15 kg / 10 kg, 1300 mm) for secondary packaging; reference data for payload checks, frame design and cycle time.
family: IRB 390 FlexPacker
last_verified: 2026-12-04
manufacturer: ABB
sources:
  - resource: ../external-sources/abb-irb390-irc5-3hac066568-001-revJ/index.md
  - resource: ../external-sources/abb-robot-stopping-distances-3hac048645-001-revAF/19_IRB_390.md
spec_document: 3HAC066568-001 Rev J (checked in 2026-04-27)
tags:
  - component
  - robot
  - delta-robot
  - abb
  - irb-390
  - food
title: ABB IRB 390 FlexPacker (IRC5)
type: component
used_in:
  - projects/CG000126/brief
verdict: untested
---
## Summary

ABB's delta robot for secondary packaging and higher payloads, on the IRC5 controller with RobotWare. Two variants: 4-axis 15 kg and 5-axis 10 kg, both 1300 mm. ABB states it is 35 % faster than the IRB 360-8/1130 with 45 % more reachable volume. Vision-guided random-flow picking runs through PickMaster Twin. Source: [1.1](../external-sources/abb-irb390-irc5-3hac066568-001-revJ/01_structure_and_technical_data.md).

All values below are from ABB product specification **3HAC066568-001 Rev J** ([ingested copy](../external-sources/abb-irb390-irc5-3hac066568-001-revJ/index.md)), a Markdown conversion. For numbers a design depends on, confirm against the figure images in that folder or the ABB PDF.

## Key specs

### Variants

| Variant | Option | Axes | Payload (kg) | Nominal J0 (kgm²) | Robot mass (kg) | Max velocity (m/s) |
| --- | --- | --- | --- | --- | --- | --- |
| IRB 390-15/1300 | 435-140 | 4 | 15 | 0.08 | 133 | 5.7 |
| IRB 390-10/1300 | 435-141 | 5 | 10 | 0.15 | 148 | 5.0 |

Payload includes the gripper. Mounting: **hanging from the ceiling only** (0°); other orientations not allowed. ([1.1.3](../external-sources/abb-irb390-irc5-3hac066568-001-revJ/01_structure_and_technical_data.md), [1.5.1](../external-sources/abb-irb390-irc5-3hac066568-001-revJ/04_load_diagrams_and_dimensions.md))

### Working range

| Variant | a (mm) | b (mm) | c (mm) | d (mm) | e (mm) |
| --- | --- | --- | --- | --- | --- |
| 15/1300 | 1463 | 1274 | 1063 | 475 | 650 |
| 10/1300 | 1518 | 1329 | 1118 | 380 | 650 |

What a–e measure: see fig_22 / fig_23 in the source folder ([1.8.1](../external-sources/abb-irb390-irc5-3hac066568-001-revJ/05_maintenance_motion_and_cycle_times.md)). Working range can only be limited in software. Upper arm 425 mm, lower arm 975 mm (fig_20).

### Hygiene, environment, power

| Spec | Value | Source |
| --- | --- | --- |
| Protection | IP67 manipulator (option 287-4, only class offered); brake release box IP54 | [1.3.2](../external-sources/abb-irb390-irc5-3hac066568-001-revJ/03_installation_and_calibration.md) |
| Food contact | Exposed surfaces FDA-compliant for incidental food contact; gearbox oil and greases NSF-H1 | [1.1.1](../external-sources/abb-irb390-irc5-3hac066568-001-revJ/01_structure_and_technical_data.md) |
| Ambient, operating | +5 to +50 °C with food-grade lubrication (1.1.3 table says 0 °C; 1.3.2 says +5 °C, use +5 °C); warm-up recommended < 10 °C | same |
| Storage | −25 to +55 °C (+70 °C < 24 h) | same |
| Humidity | max 95 % at constant temperature | same |
| Noise | < 68 dB(A) Leq outside working space | same |
| Power, ISO cube at nominal payload | 1.25 kW (15/1300), 1.28 kW (10/1300) | same |
| Explosive atmosphere | not allowed | [1.3.2](../external-sources/abb-irb390-irc5-3hac066568-001-revJ/03_installation_and_calibration.md) |

### Payload, inertia and extra loads

- Nominal payload inertia in the load diagrams: J0 = 0.08 kgm² (15/1300), 0.15 kgm² (10/1300). Higher inertia reduces performance. **Max inertia about axes 4 and 5: 2 kgm².**
- Customer interface to axis-5 rotation centre: 0.097 m (10/1300).
- tooldata and loaddata with moment of inertia are mandatory. Wrong load data or loads outside the diagram void the warranty.

**Load diagram IRB 390-15/1300** (fig_11, `xx2000001805`). Values read off the figure by Claude on 2026-12-04, approx. ±0.005 m; check the figure before relying on a borderline case. Z = vertical CG distance below the tool flange, L = horizontal CG offset from axis 4.

| Mass (kg) | Max L (m), any Z up to the knee | Max Z (m) at L = 0 | Z at the knee (m) |
| --- | --- | --- | --- |
| 2 | 0.235 | 0.66 | 0.62 |
| 4 | 0.164 | 0.45 | 0.42 |
| 6 | 0.132 | 0.36 | 0.34 |
| 8 | 0.113 | 0.31 | 0.29 |
| 10 | 0.100 | 0.27 | 0.25 |
| 12 | 0.091 | 0.24 | 0.23 |
| 15 | 0.080 | 0.21 | 0.20 |

The 10/1300 diagram (fig_12) is not transcribed.

**Extra loads on the arms** ([1.5.2, 1.6](../external-sources/abb-irb390-irc5-3hac066568-001-revJ/04_load_diagrams_and_dimensions.md)):

| Location | Max extra load | Fixing |
| --- | --- | --- |
| Upper arm | 0.5 kg each | 2× M6 on top of each arm (fig_19); declare as arm load for joints 1–3 |
| Lower arm | 0.15 kg each | no holes; shaped clamp blocks or plastic ties, no metal on the arm |
| Delta housing | 0.5 kg | 3× M6 (fig_21); declare as `r1_load_4` |

Allowed CoG zones: fig_13 / fig_18. Tool flange screws: **12.9 only**. Tool flange drawings: fig_16 (15/1300), fig_17 (10/1300), not transcribed.

### Max TCP acceleration (at nominal load CoG, incl. gravity)

| Variant | E-stop (m/s²) | Controlled motion (m/s²) |
| --- | --- | --- |
| 15/1300 | 99 | 82 |
| 10/1300 | 141 | 98 |

Use the E-stop value for gripper holding-force checks (suction cups must hold the product through an E-stop).

### Accuracy (ISO 9283, rated load, 1.6 m/s)

| Metric | 15/1300 | 10/1300 |
| --- | --- | --- |
| AP / RP (mm) | 0.02 / 0.02 | 0.07 / 0.07 |
| PSt within 0.1 mm (s) | 0.14 | 0.30 |
| AT / RT (mm) | 0.65 / 0.03 | 1.29 / 0.05 |
| Backlash axes 4 and 5 | 20 arcmin | 20 arcmin |

Source: [1.8.2](../external-sources/abb-irb390-irc5-3hac066568-001-revJ/05_maintenance_motion_and_cycle_times.md).

### Typical cycle times (s per cycle)

Cycle 1 = 90/400/90 mm, Cycle 2 = 90/700/90 mm, both with 90° axis-4 rotation and 35 ms air at pick and at place ([1.9](../external-sources/abb-irb390-irc5-3hac066568-001-revJ/05_maintenance_motion_and_cycle_times.md)).

| Variant | Load | Cycle 1 | Cycle 2 |
| --- | --- | --- | --- |
| 15/1300 | 5 kg | 0.67 | 0.81 |
| 15/1300 | 15 kg | 0.79 | 0.96 |
| 10/1300 | 5 kg | 0.74 | 0.90 |
| 10/1300 | 10 kg | 0.79 | 0.98 |

Catalogue cycles on a fixed path, not tracked random-flow picking.

## Mounting and frame design

Loads on the foundation, suspended in the robot frame ([1.1.3](../external-sources/abb-irb390-irc5-3hac066568-001-revJ/01_structure_and_technical_data.md)). Extreme values; they never peak together.

| Load | Endurance (in operation) | Maximum (E-stop) |
| --- | --- | --- |
| Force xy | ±1.8 kN | ±4.0 kN |
| Force z | 1.4 ± 0.6 kN | 1.4 ± 1.9 kN |
| Torque xy | 2.0 kNm | 4.3 kNm |
| Torque z | 0.6 kNm | 1.2 kNm |

Mxy and Fxy can act in any direction in the XY plane.

- **Frame lowest natural frequency: ≥ 35 Hz** (robot mass incl. equipment on the pedestal stiffness). Other machinery at 10–20 Hz gets amplified; isolate if needed. Motion Process Mode can compensate for a flexible frame.
- Three support points, **0.3 mm flatness**; shim if needed.
- Screws: **3× M16 stainless, min A4-80, min 24 mm thread engagement, 250 Nm**. Washers 12.5×24×6.5 steel or 17×25×3 coated stainless; distance washer 3HAC070543-001 and sealing ring 3HAC074660-001 come with the robot (replace if damaged).
- Hole pattern and reference planes: fig_05, fig_06 (not transcribed).

Source: [1.3.3](../external-sources/abb-irb390-irc5-3hac066568-001-revJ/03_installation_and_calibration.md).

## Cables, options, controller

- Manipulator cable 3 / 7 / 15 / 22 / 30 m (210-1 … 210-5).
- Options: safety lamp 213-1 (on frame, 400 mm cable, lit in MOTORS ON); remote brake release 1584-1; axis-7 resolver connector on base 864-1; signs 334-1/-3.
- Optional brake release box: 24 V DC, 13 A continuous, shielded 2-core cable max 3 m, connects at R3.H1, IP54; place it so the button can't be pressed by accident.
- Calibration: Axis Calibration toolkit, guided on the FlexPendant.
- Warranty 438-1: 12 months from customer delivery or 18 months from factory shipment, whichever first; extensions 438-2/4/5/6/7; stock warranty 438-8. Yearly preventive maintenance by ABB required during warranty.

Source: [2](../external-sources/abb-irb390-irc5-3hac066568-001-revJ/06_variants_options_and_accessories.md).

## Safety

Designed to **ISO 10218-1:2011** (the IRB 360 OmniCore spec cites the 2025 edition); deviations in the declaration of incorporation. Region options ANSI/RIA R15.06, UL 1740, CSA Z434. ([1.2](../external-sources/abb-irb390-irc5-3hac066568-001-revJ/02_safety_standards.md))

### Stopping distances and times

From ABB 3HAC048645-001 Rev AF ([IRB 390 chapter](../external-sources/abb-robot-stopping-distances-3hac048645-001-revAF/19_IRB_390.md)). Category 0, max speed, arm fully stretched, max load, linear TCP distance:

| Variant | Distance (m) | Time (s) |
| --- | --- | --- |
| 1.3 m 15 kg, Standard | 0.72 | 0.28 |
| 1.3 m 10 kg, Standard | 0.71 | 0.29 |

Category 1 graphs (distance and time vs TCP speed) are in `images/19_IRB_390/` of that source; not read off yet. For the IRB 360 the Cat 1 worst case exceeded Cat 0, so check the Cat 1 graphs before using Cat 0 for safety distances. Safety distances, PL and guarding need ISO 13855 / ISO 13849 sources (TODO: needs source).

## CAD files

Models live in the Google Drive library (see [0001](../decisions/0001-cad-library-and-project-data-storage.md)).

| File | Format | Drive link | Source / download date |
| --- | --- | --- | --- |
| IRB 390-15/1300 3D | STEP | CG000126 project folder (not yet in the library) | not recorded |

## Integration notes

- PickMaster Twin for vision-guided random-flow picking with conveyor tracking.
- Related docs: Product specification Controller IRC5; Controller software IRC5; PickMaster Twin; product manual IRB 390; lubrication 3HAC042927-001; stopping distances 3HAC048645-001.
- Maintenance: AC motors maintenance-free, oil in gearboxes, fixed cabling.

## Field experience

Used in [CG000126 HUL pouch case packer](../projects/CG000126/brief.md): three IRB 390-15/1300 cells picking 1–6 L pouches. Gripper payload checks against the load diagram were done before the KB existed and are not documented yet; see [pouch grippers](../projects/CG000126/pouch-grippers.md).

## Alternatives

- [ABB IRB 360 FlexPicker](abb-irb-360-flexpicker.md): up to 8 kg, OmniCore, washdown/stainless options on the small variants.

## Verdict

Untested (in build on CG000126). Open: transcribe the 10/1300 load diagram and the tool flange drawing; read the Cat 1 stopping graphs; record the CG000126 payload checks.
