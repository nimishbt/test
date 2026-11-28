---
title: "ABB 3HAC079010-001 Rev F — 1.4 Load Diagrams, Hose Set, and Mechanical Interface"
description: "Verbatim Markdown conversion of ABB product specification IRB 360 (OmniCore), 3HAC079010-001 Rev F — file 04_load_diagrams_and_mechanical_interface.md."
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
