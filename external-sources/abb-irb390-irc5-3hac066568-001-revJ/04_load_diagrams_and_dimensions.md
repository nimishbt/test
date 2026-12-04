---
title: "ABB 3HAC066568-001 Rev J — 1.5 Load Diagrams & 1.6 Robot Dimensions"
description: "Verbatim Markdown conversion of ABB product specification IRB 390 FlexPacker (IRC5), 3HAC066568-001 Rev J — file 04_load_diagrams_and_dimensions.md."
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
# 1.5 Load Diagrams & 1.6 Robot Dimensions

## 1.5 Load Diagrams

### 1.5.1 Introduction

> **WARNING:** It is very important to always define correct actual load data and correct payload of the robot. Incorrect definitions of load data can result in overloading of the robot. If incorrect load data is used, and/or if loads outside the load diagram are used, the following parts can be damaged due to overload:
> - motors
> - gearboxes
> - mechanical structure

> **WARNING:** Robots running with incorrect load data and/or with loads outside the load diagram will not be covered by robot warranty.

- The load diagrams include a nominal payload inertia:
  - **IRB 390-15/1300:** $J_0 = 0.08\text{ kgm}^2$
  - **IRB 390-10/1300:** $J_0 = 0.15\text{ kgm}^2$
  - High inertia payloads affect performance.
- The maximum allowable inertia around axis 5 and 4 is **$2\text{ kgm}^2$**.
- The distance from the customer interface to axis 5 rotational center is **0.097 m**.
- The IRB 390 can **only be used hanging from the ceiling**; other orientations are not allowed.

---

### 1.5.2 Load Diagrams

> **Note:** The weight permitted for loads includes grippers etc. The data types `loaddata` and `tooldata` with moment of inertia must be used!

#### IRB 390-15/1300

![Load Diagram — IRB 390-15/1300](images/fig_11_load_diagram_15kg_xx2000001805.png)
*Figure: Load diagram for IRB 390-15/1300 (`xx2000001805`)*

#### IRB 390-10/1300

![Load Diagram — IRB 390-10/1300](images/fig_12_load_diagram_10kg_xx2000001806.png)
*Figure: Load diagram for IRB 390-10/1300 (`xx2000001806`)*

#### Extra Equipment Mounted on the Manipulator Arms

Upper arm loads have to be declared as arm loads for joint 1, 2, and 3 respectively. The extra load on the delta housing should be added as arm load data (identified in RobotWare as `r1_load_4`). The extra lower arm loads can be divided between the respective upper arm load and the delta housing load.

| Location | Maximum extra load |
| :--- | :--- |
| Upper arm | 0.5 kg |
| Lower arm | 0.15 kg |
| Delta housing | 0.5 kg |

![Extra Equipment Center of Gravity Zones](images/fig_13_extra_equipment_arms_xx2000002037.png)
*Figure: Allowed center of gravity for extra loads on upper and lower arms (`xx2000002037`)*

---

### 1.5.3 Maximum TCP Acceleration

| Robot type | E-stop Max acceleration at nominal load COG [m/s²] | Controlled Motion Max acceleration at nominal load COG [m/s²] |
| :--- | :--- | :--- |
| **IRB 390-15/1300** | 99 | 82 |
| **IRB 390-10/1300** | 141 | 98 |

> **Note:** Acceleration levels for E-stop and controlled motion include acceleration due to gravitational forces. Nominal load is defined with nominal mass and CoG with max offset in Z and L (see load diagram).

---

## 1.6 Fitting Equipment on the Robot (Robot Dimensions)

### Robot Dimensions — IRB 390-15/1300

*(View A-A is shown in [Attachment holes for extra loads on the delta unit](#attachment-holes-for-extra-loads-on-the-delta-unit) below.)*

![Robot Dimensions — IRB 390-15/1300](images/fig_14_dimensions_15kg_xx2000001845.png)
*Figure: Robot dimensions IRB 390-15/1300 (`xx2000001845`)*

### Robot Dimensions — IRB 390-10/1300

![Robot Dimensions — IRB 390-10/1300](images/fig_15_dimensions_10kg_xx2000001839.png)
*Figure: Robot dimensions IRB 390-10/1300 (`xx2000001839`)*

---

### Mechanical Interface of the Tool Flange

#### IRB 390-15/1300

![Tool Flange Mechanical Interface — IRB 390-15/1300](images/fig_16_tool_flange_15kg_xx2200001033.png)
*Figure: Mechanical interface of the tool flange, IRB 390-15/1300 (`xx2200001033`)*

#### IRB 390-10/1300

![Tool Flange Mechanical Interface — IRB 390-10/1300](images/fig_17_tool_flange_10kg_xx2000002064.png)
*Figure: Mechanical interface of the tool flange, IRB 390-10/1300 (`xx2000002064`)*

---

### Attachment Holes and Dimensions for Extra Loads

Extra loads can be mounted on the robot. Maximum allowed arm load depends on center of gravity of arm load and robot payload.

#### Center of Gravity for Extra Loads on Upper and Lower Arms

![Center of Gravity for Extra Loads on Upper and Lower Arms](images/fig_18_cog_extra_loads_arms_xx2000002341.png)
*Figure: Center of gravity zones (`xx2000002341`) — **A:** Allowed CoG for extra loads on upper arms; **B:** Allowed CoG for extra loads on lower arms.*

#### Attachment Holes for Extra Loads on the Upper Arms

There is a set of two M6 holes on top of each upper arm that can be used for attaching equipment. Maximum extra load: **0.5 kg/upper arm**.

![Attachment Holes for Extra Loads on Upper Arms](images/fig_19_attachment_holes_upper_arms_xx2000001847.png)
*Figure: Attachment holes on upper arms (`xx2000001847`)*

#### Attachment of Extra Loads on the Lower Arms

No holes for fitting extra equipment are available on the lower arms. If attaching extra equipment to the lower arms, use shaped clamping blocks. Plastic cable ties can be used but risk damaging the paint. Do not use metal directly on the lower arms. Maximum extra load: **0.15 kg/lower arm**.

![Lower Arms Dimensions](images/fig_20_lower_arms_dimensions_xx2000001849.png)
*Figure: Upper and lower arm lengths — 425 mm and 975 mm (`xx2000001849`)*

#### Attachment Holes for Extra Loads on the Delta Unit

There is a set of three M6 holes on top of the delta unit that can be used for attaching equipment. Maximum extra load on the delta unit: **0.5 kg**.

![Attachment Holes on Delta Unit (Section A-A)](images/fig_21_attachment_holes_delta_unit_xx2000001848.png)
*Figure: Attachment holes on the delta unit (`xx2000001848`)*

#### Fastener Quality

When fitting tools on the tool flange, **only use screws with quality 12.9**. For other equipment use suitable screws and tightening torque for your application.
