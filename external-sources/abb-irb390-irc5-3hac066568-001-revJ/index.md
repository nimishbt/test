---
title: "ABB IRB 390 FlexPacker (IRC5) product spec 3HAC066568-001 Rev J"
description: "Verbatim Markdown conversion of ABB product specification IRB 390 FlexPacker (IRC5), 3HAC066568-001 Rev J — file README.md."
type: clip
publisher: ABB
document_id: 3HAC066568-001
revision: J
document_checked_in: 2026-04-27
models: [IRB 390-15/1300, IRB 390-10/1300]
controller: IRC5
source: "Markdown conversion supplied by me (Nimish Bhatt) as 81710927-IRB_390_IRC5_Product_Specification_MD.zip; original PDF via ABB Robotics One"
accessed: 2026-12-04
author: Nimish Bhatt (ingest)
immutable: true
projects: [CG000126]
tags: [external-source, abb, delta-robot, irb-390, datasheet]
---
# ABB IRB 390 FlexPacker (IRC5) — Product Specification

![ABB IRB 390 FlexPacker](images/fig_00_cover_irb390.png)

- **Document ID:** `3HAC066568-001` | **Revision:** J
- **Models:** IRB 390-15/1300 (4-axis, 15 kg), IRB 390-10/1300 (5-axis, 10 kg)
- **Controller:** IRC5

---

## Markdown Files

| File | Sections Covered |
| :--- | :--- |
| [00_overview.md](00_overview.md) | Document Metadata, Usage, References, Revision History (A–J) |
| [01_structure_and_technical_data.md](01_structure_and_technical_data.md) | 1.1 Structure, Hygienic Compliance (FDA / NSF-H1), Axes, Variants, Weight, Foundation Loads/Stiffness, Environment, IP67, Power |
| [02_safety_standards.md](02_safety_standards.md) | 1.2 Applicable Safety, Normative, EMC, and Region-Specific Standards |
| [03_installation_and_calibration.md](03_installation_and_calibration.md) | 1.3 Installation, Mounting Base & Screws, Lubrication, Brake Release Box; 1.4 Calibration & Sync Marks |
| [04_load_diagrams_and_dimensions.md](04_load_diagrams_and_dimensions.md) | 1.5 Load Diagrams (15 kg & 10 kg), Extra Arm Loads, Max TCP Acceleration; 1.6 Robot Dimensions & Tool Flanges |
| [05_maintenance_motion_and_cycle_times.md](05_maintenance_motion_and_cycle_times.md) | 1.7 Maintenance, 1.8 Working Range, ISO 9283 Performance, Backlash, Velocity, Stopping, 1.9 Cycle Times |
| [06_variants_options_and_accessories.md](06_variants_options_and_accessories.md) | 2 Variants & Options (Manipulator, Cables, Process, Warranty), 3 Accessories, ABB Contacts |
| [IRB_390_Full_Specification.md](IRB_390_Full_Specification.md) | Complete combined specification in a single Markdown file |

---

## Extracted Images (`images/`)

| Filename | Figure ID | Description |
| :--- | :--- | :--- |
| `fig_00_cover_irb390.png` | Cover | ABB IRB 390 FlexPacker Delta Robot |
| `fig_01_robot_axes_xx2000000006.png` | `xx2000000006` | Robot Axes (Axes 1–5) & Calibration/Jogging Directions |
| `fig_02_loads_foundation_xx2000000862.png` | `xx2000000862` | Loads on Foundation (Force & Torque Directions) |
| `fig_03_iso_cube_xx1000000101.png` | `xx1000000101` | ISO Cube Power Consumption Path (A = 320 mm) |
| `fig_04_assembly_illustration_xx2000000683.png` | `xx2000000683` | Manipulator Assembly Sequence Illustration |
| `fig_05_fastening_holes_base_xx2000002050.png` | `xx2000002050` | Fastening Holes Robot Base (View from Above) |
| `fig_06_hole_config_base_xx2000000018.png` | `xx2000000018` | Hole Configuration & Reference Planes, Base |
| `fig_07_distance_washer_sealing_xx2000000260.png` | `xx2000000260` | Distance Washer (`3HAC070543-001`) & Sealing Ring (`3HAC074660-001`) |
| `fig_08_location_gearboxes_xx1900000303.png` | `xx1900000303` | Location of Gearboxes (A–E2) |
| `fig_09_brake_release_box_xx2200000273.png` | `xx2200000273` | Brake Release Box Installation |
| `fig_10_synchronization_marks_xx2000000004.png` | `xx2000000004` | Synchronization Marks — IRB 390-10/1300 & 15/1300 |
| `fig_11_load_diagram_15kg_xx2000001805.png` | `xx2000001805` | Load Diagram — IRB 390-15/1300 |
| `fig_12_load_diagram_10kg_xx2000001806.png` | `xx2000001806` | Load Diagram — IRB 390-10/1300 |
| `fig_13_extra_equipment_arms_xx2000002037.png` | `xx2000002037` | Allowed CoG Zones for Extra Loads on Arms |
| `fig_14_dimensions_15kg_xx2000001845.png` | `xx2000001845` | Robot Dimensions — IRB 390-15/1300 |
| `fig_15_dimensions_10kg_xx2000001839.png` | `xx2000001839` | Robot Dimensions — IRB 390-10/1300 |
| `fig_16_tool_flange_15kg_xx2200001033.png` | `xx2200001033` | Tool Flange Mechanical Interface — IRB 390-15/1300 |
| `fig_17_tool_flange_10kg_xx2000002064.png` | `xx2000002064` | Tool Flange Mechanical Interface — IRB 390-10/1300 |
| `fig_18_cog_extra_loads_arms_xx2000002341.png` | `xx2000002341` | Center of Gravity for Extra Loads on Upper and Lower Arms |
| `fig_19_attachment_holes_upper_arms_xx2000001847.png` | `xx2000001847` | Attachment Holes for Extra Loads on Upper Arms (6× M6) |
| `fig_20_lower_arms_dimensions_xx2000001849.png` | `xx2000001849` | Upper & Lower Arm Dimensions (425 mm / 975 mm) |
| `fig_21_attachment_holes_delta_unit_xx2000001848.png` | `xx2000001848` | Attachment Holes on Delta Unit (Section A-A, 3× M6) |
| `fig_22_working_range_15kg_xx1900001423.png` | `xx1900001423` | Working Range — IRB 390-15/1300 |
| `fig_23_working_range_10kg_xx1900001422.png` | `xx1900001422` | Working Range — IRB 390-10/1300 |
| `fig_24_iso9283_performance_xx0800000424.png` | `xx0800000424` | ISO 9283 Performance Measurement Definitions |
| `fig_25_resolver_axis7_xx2000002036.png` | `xx2000002036` | Resolver Connection Axis 7 on Base Box |
| `fig_26_remote_brake_release_xx2100002104.png` | `xx2100002104` | Remote Brake Release Kit |
