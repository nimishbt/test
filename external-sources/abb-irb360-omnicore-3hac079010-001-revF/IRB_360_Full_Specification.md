---
title: "ABB 3HAC079010-001 Rev F — ABB IRB 360 (OmniCore) — Product Specification (3HAC079010-001, Rev F)"
description: "Verbatim Markdown conversion of ABB product specification IRB 360 (OmniCore), 3HAC079010-001 Rev F — file IRB_360_Full_Specification.md."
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
# ABB IRB 360 (OmniCore) — Product Specification (3HAC079010-001, Rev F)

![ABB IRB 360](images/fig_00_cover_irb360.png)


---

# Overview of This Specification

## Document Metadata

| Field | Value |
| :--- | :--- |
| **Title** | Product specification — IRB 360 (OmniCore) |
| **Models Covered** | IRB 360-1/1130, IRB 360-3/1130, IRB 360-8/1130, IRB 360-1/1600, IRB 360-6/1600 |
| **Controller** | OmniCore |
| **Document ID** | `3HAC079010-001` |
| **Revision** | F |
| **Trace-back Info** | Workspace 26-1 version a20, Checked in 2026-04-27, Skribenta version 5.6.019 |
| **Copyright** | © Copyright 2020–2026 ABB. All rights reserved. Specifications subject to change without notice. |

> **Legal Notice:** The information in this manual is subject to change without notice and should not be construed as a commitment by ABB. ABB assumes no responsibility for any errors that may appear in this manual. Except as may be expressly stated anywhere in this manual, nothing herein shall be construed as any kind of guarantee or warranty by ABB for losses, damage to persons or property, fitness for a specific purpose or the like. In no event shall ABB be liable for incidental or consequential damages arising from use of this manual and products described herein. This manual and parts thereof must not be reproduced or copied without ABB's written permission. Original instructions.

---

## About This Product Specification

### Usage

This product specification describes the performance of the manipulator or a complete family of manipulators in terms of:

- The structure and dimensional prints
- The fulfilment of standards, safety, and operating equipment
- The load diagrams, mounting or extra equipment, the motion, and the robot reach
- The specification of available variants and options

The specification covers the manipulator using the OmniCore controller.

Product specifications are used to find data and performance about the product, for example to decide which product to buy. How to handle the product is described in the product manual.

The specification is intended for:

- Product managers and product personnel
- Sales and marketing personnel
- Order and customer service personnel
- Integrators and customers

### References

| Reference | Document ID |
| :--- | :--- |
| Product specification - OmniCore C line RW 7 | `3HAC065034-001` |
| Product manual - IRB 360 | `3HAC030005-001` |
| Product specification - Robot user documentation, OmniCore with RobotWare 7 | `3HAC065042-001` |

> **Tip:** All documents can be found via ABB Robotics One: https://one.robotics.abb.com/en/knowledge-hub

### Revisions

| Revision | Description |
| :--- | :--- |
| **A** | First edition. |
| **B** | Published in release 21C. Text regarding fastener quality is updated. |
| **C** | Published in release 24B. Added Mains cable `[3203-x]`. Added Stainless `[3328-3]`. |
| **D** | Published in release 24D. The option for inverted mounting is phased out. Added missing acceleration data for IRB 360-1/1600. Minor corrections. Updated options `[3203-X]` Mains cable. |
| **E** | Published in release R25.2. Company name updated to reflect current legal entities. Updated portal name from myABB to ABB Robotics One. |
| **F** | Published in release R26.1. Protection class Wash-Down Stainless added. Company name updated to reflect current legal entities. Added support for OmniCore C30 Type B and RobotWare 8. |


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


---

# 1.2 Safety Standards

## 1.2.1 Applicable Standards

### General

This product is designed according to the global product standard **ISO 10218-1:2025**, *Robots for industrial environments - Safety requirements - Part 1 Robots*. In case of deviation from ISO 10218-1:2025, these are listed in the declaration of incorporation. The declaration of incorporation is part of the delivery.

### Robot Standards

| Standard | Description |
| :--- | :--- |
| ISO 9283 | Manipulating industrial robots - Performance criteria and related test methods |
| ISO 9787 | Robots and robotic devices - Coordinate systems and motion nomenclatures |
| ISO 9946 | Manipulating industrial robots - Presentation of characteristics |

### Other Standards Used in Design

| Standard | Description |
| :--- | :--- |
| ISO 9283 | Manipulating industrial robots - Performance criteria and related test methods |
| ISO 9787 | Robots and robotic devices - Coordinate systems and motion nomenclatures |
| ISO 9946 | Manipulating industrial robots - Presentation of characteristics |
| IEC 61000-6-2 | Electromagnetic compatibility (EMC) - Part 6-2: Generic standards - Immunity standard for industrial environments |
| IEC 61000-6-4 | Electromagnetic compatibility (EMC) - Part 6-4: Generic standards - Emission standard for industrial environments |
| IEC 61326-3-1 | Immunity requirements for safety-related systems and for equipment intended to perform safety-related functions (functional safety) - General industrial applications |

### Region Specific Standards

| Standard | Description |
| :--- | :--- |
| UL 1740 (option) | Standards For Safety - Robots and Robotic Equipment (Valid for USA and Canada) |
| CSA Z434 (option) | Industrial robots and robot systems - General safety requirements (Valid for USA and Canada) |


---

# 1.3 Installation

## 1.3.1 Introduction to Installation

Depending on robot variant, an end effector with a max weight of 1 to 8 kg including payload can be mounted on the robot mounting flange. See [Load diagrams](04_load_diagrams_and_mechanical_interface.md). Other equipment, such as a hose, can be mounted on the upper and lower arm, max weight 300 g/m. See [Hose set mounted on the manipulator arms](04_load_diagrams_and_mechanical_interface.md#143-hose-set-mounted-on-the-manipulator-arms).

---

## 1.3.2 Operating Requirements

### Protection Standards

| Description | Protection standard IEC529 |
| :--- | :--- |
| Standard | IP54 |
| Wash-Down | IP67 |
| Wash-Down Stainless (WDS) | IP69K |
| Clean Room, Stainless Clean Room | IP54 |

### Clean Room Standards

| Description | Protection standard DIN ISO 14644 |
| :--- | :--- |
| Standard | Class 7 |
| Clean Room | Class 5 |
| Stainless Clean Room | Class 5 |

### Explosive Environments

The robot must not be located or operated in an explosive environment.

### Ambient Temperature

| Description | Standard/Option | Temperature |
| :--- | :--- | :--- |
| Manipulator during operation | Standard | 0 °C (+32 °F) to +45 °C (+113 °F) |
| For the controller | Standard/Option | See *Product specification - OmniCore C line RW 7* |
| Complete robot during transportation and storage | Standard | -25 °C (-13 °F) to +55 °C (+131 °F) |

> **Note:** At low environmental temperature (< 10 °C), as with any other machine, a warm-up phase is recommended to be run with the robot. Below 5 °C this warm-up phase is mandatory. Otherwise there is a risk that the robot stops or runs with lower performance due to temperature-dependent oil and grease viscosity.

### Relative Humidity

| Description | Relative humidity |
| :--- | :--- |
| Complete robot during transportation and storage | Max. 95% at constant temperature |
| Complete robot during operation | Max. 95% at constant temperature |

---

## 1.3.3 Mounting the Manipulator

### General

Maximum load in relation to the base coordinate system (see figure below).

#### Robot version IRB 360-1/800, IRB 360-1/1130, IRB 360-1/1600, IRB 360-3/1130

| Force | Max. load in operation | Torque | Max. load in operation |
| :--- | :--- | :--- | :--- |
| **Fx** | ±330 N | **Mx** | ±200 Nm |
| **Fy** | ±260 N | **My** | ±230 Nm |
| **Fz** | -1500 ±170 N | **Mz** | ±100 Nm |

#### Robot version IRB 360-8/1130, IRB 360-6/1600

| Force | Max. load in operation | Torque | Max. load in operation |
| :--- | :--- | :--- | :--- |
| **Fx** | ±550 N | **Mx** | ±380 Nm |
| **Fy** | ±500 N | **My** | ±440 Nm |
| **Fz** | -1500 ±460 N | **Mz** | ±180 Nm |

*Robot frame is not included in the delivery.*

### Stiffness of Robot Frame

The stiffness of the robot frame must be designed to minimize the influence on the dynamic behavior of the robot. It is recommended that a frame with a lowest natural frequency (with the robot mounted in the frame) higher than **17 Hz** is used for robot versions IRB 360-1/1130, IRB 360-3/1130, IRB 360-1/1600 and a frame with a lowest natural frequency higher than **40 Hz** is used for robot versions IRB 360-8/1130, IRB 360-6/1600. `TuneServo` can be used for adapting the robot tuning to a non-optimal foundation.

> **Note:** The working space is shown in the first figure in [Robot motion](05_maintenance_motion_and_cycle_times.md#16-robot-motion).

### Mounting Base Coordinate System and Support Points

![Mounting Base Coordinate System and Flatness](images/fig_04_mounting_base_coords_en0900000413.png)
*Figure: Mounting base coordinate system and flatness specification (`en0900000413`)*

The three support points of the manipulator base box shall be mounted against three flat surfaces within the specification above (0.5 mm flatness). Shims are used if necessary.

### Fastening the Robot

![Fastening the Robot — Frame Layout and Section B-B](images/fig_05_fastening_robot_xx0900000414.png)
*Figure: Fastening the robot (`xx0900000414`)*

| Position | Description |
| :--- | :--- |
| **A** | M12 screw |
| **B** | Bonded seal washer, rubber/metal (if a waterproof joint is not required, a plain washer can be used) |
| **C** | Washer, EPDM-rubber, compressed 50% (if no waterproof joint is required, disregard the rubber washer) |
| **D** | Spacer, metal |
| **E** | Robot frame |

### Mounting Hole Detail and Screw Specification

![Mounting Hole Detail](images/fig_06_mounting_hole_detail_xx0900000415.png)
*Figure: Mounting hole detail (`xx0900000415`)*

| Parameter | Specification |
| :--- | :--- |
| **Recommended screws for fastening the robot to the frame** | M12 x (50) 8.8 screw with yield strength 640 N/mm² or M12 x (50) screw A2-70 with yield strength 450 N/mm². The length of the screws depends on the design of the robot frame. |
| **Torque value** | 70 Nm |

### Detection of Collisions

The IRB 360 has a basic feature that can detect a collision. This system detects divergence between calculated and actual motor torques. The controller can also stop the robot if load parameters are defined incorrectly, due to torque deviation from the calculated value. An advanced option that includes the possibility to manually set parameters is called **Collision Detection**. For more detailed information see *Product specification - OmniCore C line RW 7*.

### Fastener Quality

When fitting tools on the tool flange, **only use screws with quality 12.9**. For other equipment use suitable screws and tightening torque for your application.


---

# 1.4 Load Diagrams, Hose Set, and Mechanical Interface

## 1.4.1 Introduction to Load Diagrams

> **WARNING:** It is very important to always define correct actual load data and correct payload of the robot. Incorrect definitions of load data can result in overloading of the robot. If incorrect load data is used, and/or if loads outside the load diagram are used, the following parts can be damaged due to overload:
> - motors
> - gearboxes
> - mechanical structure

> **WARNING:** Robots running with incorrect load data and/or with loads outside the load diagram will not be covered by robot warranty.

---

## 1.4.2 Load Diagrams

> **Note:** The weight permitted for loads includes grippers etc. The data types `loaddata` and `tooldata` with moment of inertia must be used!

### IRB 360-1/1130, IRB 360-1/1600, and IRB 360-1/800

Loads 0.1 kg, 0.5 kg, and 1.0 kg:

![Load Diagram — IRB 360-1/1130, 1/1600, 1/800](images/fig_07_load_diagram_1kg_xx0900000416.png)
*Figure: Load diagram for 1 kg variants (`xx0900000416`). Valid for $J_{0zz}$ from $0 - 0.0018\text{ kgm}^2$.*

| Parameter | Description |
| :--- | :--- |
| **Z** | See the above diagram and the coordinate system in *Product specification - OmniCore C line RW 7*. |
| **L** | Distance in X-Y plane from Z-axis to the mass center of gravity of the load. |
| **tooldata** | Weight of the gripper (kg), center of gravity of the gripper (mm), moment of inertia of the gripper (kgm²). No value or wrong value may damage the robot. See *Technical reference manual - RAPID Instructions, Functions and Data types*. |
| **loaddata** | Weight of the product (kg), center of gravity of the product (mm), moment of inertia of the product (kgm²). No value or wrong value may damage the robot. See *Technical reference manual - RAPID Instructions, Functions and Data types*. |
| **Max allowed inertia** | When $L = 0$, $J_{0zz} = 0.012\text{ kgm}^2$. For large offsets in z-direction, some combinations of $J_0$ and robot movement require RAPID commands `AccSet` and/or `TuneServo` to minimize tool vibration (e.g., limited gripper stiffness or shaking bag). |

> **Note:** Best possible performance of the IRB 360 is achieved when the gripper's center of gravity is close to axis 4 ($L = 0$ mm in load diagram). $J_0$ = own moment of inertia of the total handled weight.

---

### IRB 360-3/1130

Load 1.0 kg – 3.0 kg:

![Load Diagram — IRB 360-3/1130](images/fig_08_load_diagram_3kg_xx0900000419.png)
*Figure: Load diagram for IRB 360-3/1130 (`xx0900000419`). Valid for $J_{0zz}$ from $0 - 0.0212\text{ kgm}^2$.*

| Parameter | Description |
| :--- | :--- |
| **Z** | See the above diagram and the coordinate system in *Product specification - OmniCore C line RW 7*. |
| **L** | Distance in X-Y plane from Z-axis to the mass center of gravity of the load. |
| **tooldata** | Weight (kg), center of gravity (mm), and moment of inertia (kgm²) of the gripper. |
| **loaddata** | Weight (kg), center of gravity (mm), and moment of inertia (kgm²) of the product. |
| **Max allowed inertia** | Max. allowed mass moment of inertia is $J_{0zz} = 0.055\text{ kgm}^2$. For increasing values of $J_{0zz}$, the allowed L-offset of the center of gravity decreases linearly from the values in the load diagrams down to zero. |

#### High Inertia Example ($J_{0zz} = 0.04\text{ kgm}^2$)

![Load Diagram — IRB 360-3/1130 at J0zz = 0.04 kgm²](images/fig_09_load_diagram_3kg_high_inertia_xx1100000102.png)
*Figure: Load diagram for IRB 360-3/1130 with $J_{0zz} = 0.04\text{ kgm}^2$ (`xx1100000102`).*

---

### IRB 360-8/1130

Load 1.0 kg – 8.0 kg:

![Load Diagram — IRB 360-8/1130](images/fig_10_load_diagram_8kg_xx1200001391.png)
*Figure: Load diagram for IRB 360-8/1130 (`xx1200001391`). Valid for $J_{0zz}$ from $0 - 0.1\text{ kgm}^2$.*

- **Max. allowed mass moment of inertia:** $J_{0zz} = 0.15\text{ kgm}^2$.
- For large offsets in z-direction, some combinations of $J_0$ and robot movement require RAPID commands `AccSet` and/or `TuneServo` to minimize tool vibration.
- Best possible performance is achieved when the gripper's center of gravity is close to axis 4 ($L = 0$ mm).

---

### IRB 360-6/1600

Load 1.0 kg – 6.0 kg:

![Load Diagram — IRB 360-6/1600](images/fig_11_load_diagram_6kg_xx1300000861.png)
*Figure: Load diagram for IRB 360-6/1600 (`xx1300000861`). Valid for $J_{0zz}$ from $0 - 0.1\text{ kgm}^2$.*

- **Max. allowed mass moment of inertia:** $J_{0zz} = 0.15\text{ kgm}^2$.
- For large offsets in z-direction, some combinations of $J_0$ and robot movement require RAPID commands `AccSet` and/or `TuneServo` to minimize tool vibration.
- Best possible performance is achieved when the gripper's center of gravity is close to axis 4 ($L = 0$ mm).

---

### Extra Equipment Mounted on the Manipulator Arms

![Extra Equipment Mounted on Manipulator Arms](images/fig_12_extra_equipment_arms_xx0900000420.png)
*Figure: Extra equipment center of gravity limitation zones (`xx0900000420`)*

| Zone | Description |
| :--- | :--- |
| **M1** | Limitation lines for center of gravity for M1 (blue dashed zone, lower arm) |
| **M2** | Limitation lines for center of gravity for M2 (red dashed zone, upper arm / elbow) |

The robot is tuned for the Vacuum system or medium sized hose (options). If one of these options is used, no extra load should be defined. If neither the vacuum system nor the medium sized hose is chosen:

- If both **M1** and **M2** are less than 175 g each, the robot can run with full performance and no extra load should be defined.
- If **M1** is more than 175 g, an extra load should be defined in the load definition: `Extra load = M1 - 175 g`. Maximum extra load allowed is 175 g ($M1_{\max} = 350\text{ g}$).
- If **M2** is more than 175 g, an extra load should be defined in the load definition: `Extra load = M2 - 175 g`. Maximum extra load allowed is 175 g ($M2_{\max} = 350\text{ g}$).
- The extra load should be defined in **TCP 0**.

---

## 1.4.3 Hose Set Mounted on the Manipulator Arms

![Hose Set Mounted on Manipulator Arms](images/fig_13_hose_set_arms_xx0900000422.png)
*Figure: Hose set routing and mounting dimensions (`xx0900000422`)*

---

## 1.4.4 Mechanical Interface

### IRB 360-1/1130, IRB 360-3/1130, IRB 360-1/1600

![Mechanical Interface — 1 kg and 3 kg Variants](images/fig_14_mech_interface_1_3kg_xx0700000471.png)
*Figure: Mechanical interface for IRB 360-1/1130, 3/1130, 1/1600 (`xx0700000471`)*

| Position | Description |
| :--- | :--- |
| **A** | Free space, depth 6 mm |
| **B** | R1/4" |
| **C** | Ø 14 H8 depth 4 mm |
| **D** | Key grip = width 22 mm, height 5.5 mm |
| **E** | Ø 25 h8 depth 6 mm |

### IRB 360-8/1130, IRB 360-6/1600

![Mechanical Interface — 8 kg and 6 kg Variants](images/fig_15_mech_interface_6_8kg_xx1300000170.png)
*Figure: Mechanical interface for IRB 360-8/1130 and IRB 360-6/1600 (`xx1300000170`)*

### Interface Without Axis 4 (IRB 360-1/1130, IRB 360-3/1130, IRB 360-1/800)

![Mechanical Interface Without Axis 4](images/fig_16_mech_interface_no_axis4_en0900000424.png)
*Figure: Mechanical interface without axis 4 (`en0900000424`)*


---

# 1.5 Maintenance, 1.6 Robot Motion, and 1.7 Typical Cycle Times

## 1.5 Maintenance and Troubleshooting

### 1.5.1 Introduction to Maintenance and Troubleshooting

The robot requires only minimum maintenance during operation. It has been designed to make it as easy to service as possible:

- Maintenance-free AC motors are used.
- Oil is used for the gear boxes.
- All cabling is fixed, with no movements. In the unlikely event of a failure, its modular design makes it easy to change.

The maintenance intervals depend on the use of the robot; the required maintenance activities also depend on selected options. For detailed information on maintenance procedures, see *Product manual - IRB 360*.

---

## 1.6 Robot Motion

### 1.6.1 Introduction to Robot Motion

> **Note:** The extreme position of the robot arm is shown in the [Extreme Position](#extreme-position) figure below.

![IRB 360 Working Space](images/fig_17_working_space_xx0900000426.png)
*Figure: Working space and base coordinate system (`xx0900000426`)*

| Position | Description |
| :--- | :--- |
| **A** | Extreme position (see Extreme Position figure below) |
| **B** | Maximum working space inside cylinder. Working space can be reduced in x-y-z coordinates. |
| **C** | Marked area = actual working area |
| **D** | Base coordinate system |
| **E** | Radius 565 mm for IRB 360-1(3, 8)/1130, 400 mm for IRB 360-1/800, and 800 mm for IRB 360-1(6)/1600 |

#### Extreme Position

![IRB 360 Extreme Position](images/fig_18_extreme_position_xx0900000427.png)
*Figure: Extreme position (`xx0900000427`)*

| Position | Description |
| :--- | :--- |
| **A** | TCP (this position: x=0, y=0, z=865; valid for IRB 360-8/1130: x=0, y=0, z=892) |

| Robot variant | A (mm) | B (mm) | C (mm) | D (mm) | E (mm) | F (mm) | R (mm) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| IRB 360-1/800 | 1160 | 960 | 480 | — | — | 275 | 251 |
| IRB 360-1(3)/1130 | 1115 | 865 | 646 | 28.5 | 389.5 | 275 | 366 |
| IRB 360-1/1600 | 1412 | 1112 | 880 | 95 | 438 | 275 | 447 |
| IRB 360-8/1130 | 1142 | 892 | 650 | 28.5 | 389.5 | 275 | 366 |
| IRB 360-6/1600 | 1412.5 | 1107.5 | 883 | 148.3 | 478.9 | 275 | 515 |

---

### 1.6.2 Performance According to ISO 9283

At rated load and 0.8 m/s velocity on the ISO test plane with all four robot axes in motion, with different payloads. Values in the tables below are the average result of measurements on a small number of robots. Results may differ depending on position in the working range, velocity, arm configuration, approach direction, load direction, and gearbox backlash.

![ISO 9283 Performance Measurement Definitions](images/fig_19_iso9283_performance_xx0800000424.png)
*Figure: ISO 9283 AP, RP, AT, and RT definitions (`xx0800000424`)*

| Position | Description | Position | Description |
| :--- | :--- | :--- | :--- |
| **A** | Programmed position | **E** | Programmed path |
| **B** | Mean position at program execution | **D** | Actual path at program execution |
| **AP** | Mean distance from programmed position | **AT** | Max deviation from E to average path |
| **RP** | Tolerance of position B at repeated positioning | **RT** | Tolerance of the path at repeated program execution |

#### IRB 360-1/1130, IRB 360-3/1130, and IRB 360-8/1130

| Metric | At 0.1 kg | At 1.0 kg | At 3.0 kg | At 8.0 kg |
| :--- | :--- | :--- | :--- | :--- |
| Pose accuracy, AP (mm) | 0.01 | 0.04 | 0.10 | 0.04 |
| Pose repeatability, RP (mm) | 0.10 | 0.09 | 0.06 | 0.07 |
| Pose stabilization time, Pst (s) within 0.2 mm | *N/A* | 0.03 | 0.05 | 0.05 |
| Path accuracy, AT (mm) | 0.51 | 0.52 | 1.00 | 2.32 |
| Path repeatability, RT (mm) | 0.30 | 0.21 | 0.14 | 0.10 |

*(Note: Data not yet available for Pst at 0.1 kg.)*

#### IRB 360-1/800

| Metric | At 1.0 kg |
| :--- | :--- |
| Pose accuracy, AP (mm) | 0.07 |
| Pose repeatability, RP (mm) | 0.04 |
| Pose stabilization time, Pst (s) | 0.03 |
| Path accuracy, AT (mm) | 0.22 |
| Path repeatability, RT (mm) | 0.15 |

#### IRB 360-1(6)/1600

| Metric | At 1.0 kg | At 6.0 kg |
| :--- | :--- | :--- |
| Pose accuracy, AP (mm) | 0.04 | 0.01 |
| Pose repeatability, RP (mm) | 0.03 | 0.03 |
| Pose stabilization time, Pst (s) | 0.08 | 0.38 |
| Path accuracy, AT (mm) | 0.42 | 1.91 |
| Path repeatability, RT (mm) | 0.33 | 0.13 |

#### Backlash Axis 4

| Protection class | Value |
| :--- | :--- |
| Standard | 0.8° |
| Wash-Down | 1.0° |
| Wash-Down Stainless | 0.8° |

#### Velocity

| Direction | Description |
| :--- | :--- |
| x, y, z | 10 m/s |
| θ | 2880 °/s |

---

### 1.6.3 Acceleration

| Direction | IRB 360-1/800 | IRB 360-1/1130 | IRB 360-3/1130 | IRB 360-8/1130 | IRB 360-1/1600 | IRB 360-6/1600 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **x, y, z [m/s²]** | 150 | 150 | 100 | 100 | 150 | 100 |
| **θ [rad/s²]** | 1,200 | 1,200 | 1,200 | 1,200 | 1,200 | 1,200 |

---

### 1.6.4 Robot Stopping Distances and Times

The stopping distances and times for category 0 and category 1 stops, as required by EN ISO 10218-1 Annex B, are listed in *Product specification - Robot stopping distances according to ISO 10218-1* (`3HAC048645-001`).

---

## 1.7 Typical Cycle Times

### 1.7.1 Introduction to Typical Cycle Times

Both cycles incorporate an air activation time of **35 ms for picking** and **35 ms for placing**. Air activation takes place during the cycle time.

- **Cycle 1:** 25 – 305 – 25 mm movement, with 90° rotation of axis 4.
- **Cycle 2:** 90 – 400 – 90 mm movement, with 90° rotation of axis 4.

### Approximate Cycle Times (ppm = picks per minute)

*Valid for robots with protection class Standard and WashDown.*

#### IRB 360-1/1130 & IRB 360-3/1130

| Cycle | IRB 360-1/1130 (0.1 kg) | IRB 360-1/1130 (1.0 kg) | IRB 360-3/1130 (0.1 kg) | IRB 360-3/1130 (1.0 kg) | IRB 360-3/1130 (3.0 kg) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Cycle 1** | 200 | 170 | 150 | 150 | 115 |
| **Cycle 2** | 135 | 120 | 100 | 100 | 80 |

#### IRB 360-8/1130

| Cycle | 1.0 kg | 4.0 kg | 8.0 kg |
| :--- | :--- | :--- | :--- |
| **Cycle 1** | 160 | 140 | 100 |
| **Cycle 2** | 110 | 90 | 65 |

#### IRB 360-1/800 & IRB 360-1/1600

| Cycle | IRB 360-1/800 (0.1 kg) | IRB 360-1/800 (1.0 kg) | IRB 360-1/1600 (0.1 kg) | IRB 360-1/1600 (1.0 kg) |
| :--- | :--- | :--- | :--- | :--- |
| **Cycle 1** | 180 | 155 | 170 | 150 |
| **Cycle 2** | 120 | 115 | 120 | 110 |

#### IRB 360-6/1600

| Cycle | 1.0 kg | 3.0 kg | 6.0 kg |
| :--- | :--- | :--- | :--- |
| **Cycle 1** | 140 | 125 | 100 |
| **Cycle 2** | 105 | 95 | 75 |

### 1-Phase Power Supply

No noticeable reduction in cycle time has been observed for typical pick and place cycles (25/305/25) for an IRB 360-3/1130 with 3 kg payload with 220 V and default settings. RobotStudio can be used to test cycle time. For detailed information, see the system parameter `Mains tolerance min` in *Technical reference manual - System parameters*.


---

# 2 Specification of Variants and Options & 3 Accessories

## 2.1 Introduction to Variants and Options

The different variants and options for the IRB 360 are described in the following sections. The same option numbers are used here as in the specification form. The variants and options related to the robot controller are described in the product specification for the controller.

---

## 2.2 Manipulator

### Variants

| Option | Description | Note |
| :--- | :--- | :--- |
| `3300-22` | IRB 360-1/1130 | |
| `3300-23` | IRB 360-3/1130 | |
| `3300-24` | IRB 360-1/1600 | Not together with options `3328-2`, `3328-3`, and `3329-1` |
| `3300-25` | IRB 360-8/1130 | Not together with options `3351-5`, `3328-2`, `3328-3`, and `3329-1` |
| `3300-26` | IRB 360-6/1600 | Not together with options `3351-5`, `3328-2`, `3328-3`, and `3329-1` |

### Manipulator Protection

| Option | Description | Note |
| :--- | :--- | :--- |
| `3351-5` | Cleanroom 5 | ISO Class 5 |

### Base Box

| Option | Protection class | Note |
| :--- | :--- | :--- |
| `3327-1` | Standard/WashDown | |
| `3327-2` | Stainless | |

### Arm System

| Option | Protection class | Note |
| :--- | :--- | :--- |
| `3328-1` | Standard | Not together with option `3351-5` |
| `3328-2` | WashDown | |
| `3328-3` | Stainless | |

### Axis 4

No telescopic shaft and a delta plate without swivel are delivered.

| Option | Description | Note |
| :--- | :--- | :--- |
| `3329-1` | No axis 4 | Not together with option `3328-3` |

---

## 2.3 Floor Cables

> **Note:** To comply with the EMC directive, the total cable length (including cables for the motor connection box) must not exceed **30 m** between:
> - Controller and robot (IRB)
> - Controller and motor & gear units (MU/GU) or track motion (IRT)
> - Controller and positioner (IRP)

### Manipulator Cable - Length

| Option | Description |
| :--- | :--- |
| `3200-1` | 3 m |
| `3200-2` | 7 m |
| `3200-3` | 15 m |

### Mains Cable

| Option | Lengths | Description |
| :--- | :--- | :--- |
| `3203-1` | EU mains cable, 3 m | Cable assembly with CEE7/VII line-side plug |
| `3203-5` | CN mains cable, 3 m | Cable assembly with CPCS-CCC line-side plug |
| `3203-6` | AU mains cable, 3 m | Cable assembly with AS/NZS 3112 line-side plug |
| `3203-7` | All regions cable, 5 m | Cable assembly without line-side plug |

> **Tip:** The option Mains cable requires option `3000-105` OmniCore E10 or `3000-130` OmniCore C30.

---

## 2.4 Warranty

For the selected period of time, ABB will provide spare parts and labor to repair or replace the non-conforming portion of the equipment without additional charges. During that period, it is required to have a yearly Preventative Maintenance according to ABB manuals performed by ABB. If due to customer restraints no data can be analyzed with ABB Connected Services for robots with OmniCore controllers, and ABB has to travel to site, travel expenses are not covered. The Extended Warranty period always starts on the day of warranty expiration. Warranty Conditions apply as defined in the Terms & Conditions.

*(Note: This description above is not applicable for option Stock warranty `[438-8]`.)*

| Option | Type | Description |
| :--- | :--- | :--- |
| `438-1` | Standard warranty | 12 months from Customer Delivery Date or latest 18 months after Factory Shipment Date, whichever occurs first. |
| `438-2` | Standard warranty + 12 months | Standard warranty extended with 12 months from end date of the standard warranty. |
| `438-4` | Standard warranty + 18 months | Standard warranty extended with 18 months from end date of the standard warranty. |
| `438-5` | Standard warranty + 24 months | Standard warranty extended with 24 months from end date of the standard warranty. |
| `438-6` | Standard warranty + 6 months | Standard warranty extended with 6 months from end date of the standard warranty. |
| `438-7` | Standard warranty + 30 months | Standard warranty extended with 30 months from end date of the standard warranty. |
| `438-8` | Stock warranty | Maximum 6 months postponed start of standard warranty, starting from factory shipment date. No claims accepted for warranties occurring before the end of stock warranty. Standard warranty commences automatically after 6 months from Factory Shipment Date or from activation date in WebConfig. Special conditions apply; see *Robotics Warranty Directives*. |

---

# 3 Accessories

## 3.1 Introduction to Accessories

There is a range of tools and equipment available, especially designed for the manipulator.

- **Basic software and software options for robot and PC:** See *Product specification - OmniCore C line RW 7*.
- **PickMaster and vision system:** See *Product specification - PickMaster® Twin*.

## 3.2 User Documentation

The user documentation describes the robot in detail, including service and safety instructions.

> **Tip:** All documents can be found via ABB Robotics One: https://one.robotics.abb.com/en/knowledge-hub

---

## ABB Robotics Contact Information

- **ABB Robotics Sweden AB** — S-721 71 VÄSTERÅS, Sweden | Tel: +46 10-732 50 00
- **ABB Robotics Norway AS** — Nordlysvegen 7, N-4340 BRYNE / Box 265, N-4349 BRYNE, Norway | Tel: +47 22 87 2000
- **ABB Robotics (Shanghai) Limited** — No. 39, 99 Miaoqiao Road, Pudong New Area, Shanghai, 201315, China | Tel: +86 21 6105 6666
- **ABB Robotics LLC** — 1250 Brown Road, Auburn Hills, MI 48326, USA | Tel: +1 248 391 9000
- **Web:** https://abb.com/robotics
