---
title: "ABB 3HAC079010-001 Rev F — 1.1 Structure"
description: "Verbatim Markdown conversion of ABB product specification IRB 360 (OmniCore), 3HAC079010-001 Rev F — file 01_structure_and_variants.md."
type: clip
publisher: ABB
document_id: 3HAC079010-001
revision: F
document_checked_in: 2026-04-27
models: [IRB 360-1/1130, IRB 360-3/1130, IRB 360-8/1130, IRB 360-1/1600, IRB 360-6/1600]
source: "Markdown conversion supplied by me (Nimish Bhatt) as IRB_360_OmniCore_Product_Specification_MD.zip; original PDF via ABB Robotics One"
accessed: 2026-11-28
author: Nimish Bhatt (ingest)
immutable: true
tags: [external-source, abb, delta-robot, irb-360, datasheet]
---
# 1.1 Structure

## 1.1.1 Introduction to Structure

### Robot Family

The IRB 360 is a high performance industrial robot from ABB. Based on the famous IRB 340 robot family in a modular design, it is specially designed for industries with a great need for flexible automation, such as pick and place operations and assembly. The IRB 360 is extremely powerful with an acceleration of up to 10 g's, and a handling capacity of up to 8 kg. Thanks to optimized drive-chains and ABB's patented QuickMove™ functions it is the fastest robot in its class, up to 200 picks per minute (defined by cycle and load).

### Operating System

The robot is equipped with the OmniCore C30 controller and robot control software, RobotWare. RobotWare supports every aspect of the robot system, such as motion control, development and execution of application programs, communication etc. See *Operating manual - OmniCore*.

### Safety

Safety standards valid for complete robot, manipulator and controller.

### Additional Functionality

For additional functionality, the robot can be equipped with optional software for application support, communication features, network communication, and advanced functions such as multi-tasking, sensor control, etc. For a complete description on optional software, see *Product specification - OmniCore C line RW 7*.

PickMaster® Twin is a PC and robot controller based application software for vision guided picking of random flow products on the fly. It provides task-oriented programming and execution of fast pick and place operations performed by up to 10 robots; see *Product specification - PickMaster® Twin*.

### Clean Room Robots

![Fraunhofer IPA Tested Device — Clean Room Class 5](images/fig_01_fraunhofer_ipa_xx0900000435.png)
*Figure: Fraunhofer IPA Tested Device (`xx0900000435`)*

The clean room robots are classified for room class 5 according to ISO 14644-1. For options not selectable together with Clean Room, see [Specification of variants and options](06_variants_options_and_accessories.md).

### Stainless Wash Down Robots

The stainless version of the wash down robot has a stainless steel base, and all other main parts, such as delta plate, arm system and telescopic shaft made of stainless steel/composites.

The stainless version is verified against the following detergents:

- **Strongly alkaline:** Topaz MD4 (3%)
- **Strongly alkaline with chloride:** Topaz CL2 (3%)
- **Strongly acid (for removing calcium oxide):** Topaz AC3 (3%)
- **Acid (for disinfection):** P3-topactive DES (1%)

#### Washdown Statement

All components for Stainless WashDown protection class have been found to comply with USDA/FDA, Code of Federal Regulations Title 21 regarding choice of material, material behavior, and sanitary operations, as per 31 December 2007. Changes in the USDA/FDA regulations will be incorporated in the specification when appropriate (relevant chapters of CFR are part 100–199). The intended use is incidental food contact. Any gripper to be used must be investigated separately.

### Manipulator Axes

![IRB 360 Manipulator Axes 1–4](images/fig_02_manipulator_axes_xx0900000412.png)
*Figure: Manipulator axes (`xx0900000412`)*

---

## 1.1.2 Different Robot Variants

The following standard robot variants are available:

| Robot variant | Handling capacity (kg) |
| :--- | :--- |
| IRB 360-1/1130 | 1 kg |
| IRB 360-3/1130 | 3 kg |
| IRB 360-8/1130 | 8 kg |
| IRB 360-1/1600 | 1 kg |
| IRB 360-6/1600 | 6 kg |

---

## 1.1.3 Definition of Version Designation

### Weight

| Manipulator | Weight |
| :--- | :--- |
| Standard / Wash Down | 120 kg |
| Stainless Wash Down | 145 kg |

### Other Technical Data

| Data | Description | Note |
| :--- | :--- | :--- |
| Airborne noise level | The sound pressure level outside the working space | <70 dB (A) Leq (acc. to Machinery directive 2006/42/EG) |

### Power Consumption at Max Load

| Type of movement | IRB 360/1 |
| :--- | :--- |
| Typical pick-and-place cycle with 1 kg payload | 0.477 kW |

### Dimensions and Workspace Overview

*Applies to IRB 360-1, IRB 360-3, IRB 360-8, IRB 360-1/800, IRB 360-1/1600 and IRB 360-6/1600.*

![IRB 360 Dimensions and Workspace](images/fig_03_dimensions_workspace_xx0900000411.png)
*Figure: Dimensions and workspace (`xx0900000411`)*

| Robot variant | A (mm) | B (mm) | C (mm) | R (mm) |
| :--- | :--- | :--- | :--- | :--- |
| IRB 360-1/1130 | 865 | 250 | 50 | 565 |
| IRB 360-3/1130 | 865 | 250 | 50 | 565 |
| IRB 360-8/1130 | 892 | 250 | 100 | 565 |
| IRB 360-1/1600 | 1112 | 300 | 50 | 800 |
| IRB 360-6/1600 | 1107.5 | 305 | 155 | 800 |
