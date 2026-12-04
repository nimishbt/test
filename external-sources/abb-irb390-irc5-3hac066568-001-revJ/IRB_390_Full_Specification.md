---
title: "ABB 3HAC066568-001 Rev J — ABB IRB 390 FlexPacker (IRC5) — Product Specification (3HAC066568-001, Rev J)"
description: "Verbatim Markdown conversion of ABB product specification IRB 390 FlexPacker (IRC5), 3HAC066568-001 Rev J — file IRB_390_Full_Specification.md."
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
# ABB IRB 390 FlexPacker (IRC5) — Product Specification (3HAC066568-001, Rev J)

![ABB IRB 390 FlexPacker](images/fig_00_cover_irb390.png)


---

# Overview of This Manual

## Document Metadata

| Field | Value |
| :--- | :--- |
| **Title** | Product specification — IRB 390 FlexPacker (IRC5) |
| **Models Covered** | IRB 390-15/1300, IRB 390-10/1300 |
| **Controller** | IRC5 |
| **Document ID** | `3HAC066568-001` |
| **Revision** | J |
| **Trace-back Info** | Workspace 26-1 version a20, Checked in 2026-04-27, Skribenta version 5.6.019 |
| **Copyright** | © Copyright 2020–2026 ABB. All rights reserved. Specifications subject to change without notice. |

> **Legal Notice:** The information in this manual is subject to change without notice and should not be construed as a commitment by ABB. ABB assumes no responsibility for any errors that may appear in this manual. Except as may be expressly stated anywhere in this manual, nothing herein shall be construed as any kind of guarantee or warranty by ABB for losses, damage to persons or property, fitness for a specific purpose or the like. In no event shall ABB be liable for incidental or consequential damages arising from use of this manual and products described herein. This manual and parts thereof must not be reproduced or copied without ABB's written permission. Original instructions.

---

## About This Manual

This manual contains instructions for:

- Mechanical and electrical installation of the robot
- Maintenance of the robot
- Mechanical and electrical repair of the robot

### Usage

This manual should be used during:

- Installation, from lifting the robot to its work site and securing it to the foundation, to making it ready for operation
- Maintenance work
- Repair work and calibration

### Who Should Read This Manual?

- Installation personnel
- Maintenance personnel
- Repair personnel

### Prerequisites

A maintenance/repair/installation craftsman working with an ABB Robot must:

- Be trained by ABB and have the required knowledge of mechanical and electrical installation/repair/maintenance work.

---

## References

| Document name | Document ID |
| :--- | :--- |
| Product manual, spare parts - IRB 390 | `3HAC066567-001` |
| Product manual - IRB 390 | `3HAC066566-001` |
| Product specification - Controller IRC5 (IRC5 with main computer DSQC1000) | `3HAC047400-001` |
| Product specification - Controller software IRC5 (IRC5 with main computer DSQC1000 and RobotWare 6) | `3HAC050945-001` |
| Technical reference manual - System parameters | `3HAC050948-001` |
| Technical reference manual - Lubrication in gearboxes | `3HAC042927-001` |
| Circuit diagram - IRB 390 | `3HAC060545-009` |

---

## Revision History

| Revision | Description |
| :--- | :--- |
| **A** | First edition. |
| **B** | Published in release 21A. Minor changes. |
| **C** | Published in release 21B. Text regarding fastener quality is updated. Updated the general description in Load diagrams section. |
| **D** | Published in release 21D. Modified the value for Performance according to ISO 9283. Dimension changed in tool flange, see Mechanical interface of the tool flange. |
| **E** | Published in release 22B. New option `1584-1` Remote Brake Release added. |
| **F** | Published in release 22C. Updated dimension of attachment holes on delta unit mechanical interface for IRB 390-10/1300. |
| **G** | Published in release 22D. The general introduction for Load diagrams updated. |
| **H** | Published in release 25.3. Company name updated to reflect current legal entities. Updated portal name from myABB to ABB Robotics One. |
| **J** | Published in release 26.1. Company name updated to reflect current legal entities. |


---

# 1.1 Structure & Technical Data

## 1.1.1 Introduction to Structure

### Robot Family

The IRB 390 FlexPacker™ can support customized packaging, vertical packing, and high-speed, high-variation sorting and on-demand order picking in logistics and e-commerce fulfillment centers.

The IRB 390 FlexPacker robot is available as a four- and five-axis variant delta robot. It is 35 percent faster than the IRB 360-8/1130 FlexPicker, with a 45 percent increase in reachable volume and payload of up to 15 kg.

Designed for customers in Food & Beverage, logistics, pharmaceutical, and consumer-packaged goods industries, the IRB 390 is ideal for secondary packaging and higher payload applications, with the speed and flexibility to support Shelf Ready Packaging (SRP) and Retail Ready Packaging (RRP).

### Operating System

The robot is equipped with the IRC5 controller and robot control software, RobotWare. RobotWare supports every aspect of the robot system, such as motion control, development and execution of application programs, communication, etc. See *Product specification - Controller IRC5*.

### Safety

Safety standards valid for complete robot, manipulator, and controller.

### Additional Functionality

For additional functionality, the robot can be equipped with optional software for application support (for example gluing and welding), communication features, network communication, and advanced functions such as multitasking, sensor control, etc. For a complete description on optional software, see *Product specification - Controller software IRC5*.

PickMaster® is a specific application software for vision-guided picking with high-speed conveyors. It provides task-oriented programming and execution of random flow pick and place operations on the fly; see *Product specification - PickMaster® Twin*.

### Hygienic Compliance

All exposed surfaces are compliant with FDA regulations for incidental food contact. The gearboxes are lubricated with food-grade oil of class **NSF-H1** (H1 lubricants are food-grade lubricants used in food-processing environments where there is the possibility of incidental food contact). All greases behind exposed seals, and recommended service greases, are NSF-H1 compliant materials.

### Robot Axes

![IRB 390 Robot Axes 1–5](images/fig_01_robot_axes_xx2000000006.png)
*Figure: Robot axes (`xx2000000006`)*

| Pos | Description | Pos | Description |
| :--- | :--- | :--- | :--- |
| **1** | Axis 1 | **2** | Axis 2 |
| **3** | Axis 3 | **4** | Axis 4 |
| **5** | Axis 5 | — | — |

---

## 1.1.2 Different Robot Variants

The IRB 390 is available in two different standard variants:

| Robot variant | Handling capacity (kg) |
| :--- | :--- |
| IRB 390-15/1300 | 15 kg |
| IRB 390-10/1300 | 10 kg |

---

## 1.1.3 Technical Data

### Weight, Robot

| Robot model | Nominal weight |
| :--- | :--- |
| IRB 390-15/1300 | 133 kg |
| IRB 390-10/1300 | 148 kg |

> **Note:** The weight does not include additional options, tools, and other equipment fitted on the robot.

### Mounting Positions

| Mounting position | Installation angle |
| :--- | :--- |
| Suspended in robot frame | 0° |

> **Note:** The actual mounting angle must always be configured in the system parameters, otherwise the performance and lifetime is affected. See the product manual for details.

### Loads on Foundation, Robot

![Loads on Foundation — Force and Torque Directions](images/fig_02_loads_foundation_xx2000000862.png)
*Figure: Loads on foundation (`xx2000000862`)*

> **Note:** These forces and torques are extreme values that are rarely encountered during operation. The values also never reach their maximum at the same time.

> **WARNING:** The robot installation is restricted to the mounting options given in the following load table.

#### Suspended in Robot Frame

| Force / Torque | Endurance load (in operation) | Maximum load (emergency stop) |
| :--- | :--- | :--- |
| **Force xy** | ±1.8 kN | ±4.0 kN |
| **Force z** | 1.4 ± 0.6 kN | 1.4 ± 1.9 kN |
| **Torque xy** | 2.0 kNm | 4.3 kNm |
| **Torque z** | 0.6 kNm | 1.2 kNm |

### Requirements, Foundation

| Requirement | Value | Note |
| :--- | :--- | :--- |
| **Flatness of foundation surface** | 0.3 mm | Flat foundations give better repeatability of the resolver calibration compared to original settings on delivery from ABB. The value for levelness aims at the circumstance of the anchoring points in the robot base. |
| **Minimum resonance frequency** | 35 Hz | Recommended for optimal performance due to foundation stiffness (consider robot mass including equipment). Having a lower resonance frequency than recommended may affect manipulator lifetime. For compensating for foundation flexibility, see *Motion Process Mode* in the controller software option manual. |

> **Note on Resonance Frequency:** The minimum resonance frequency given should be interpreted as the frequency of the robot mass/inertia (robot assumed stiff) when a foundation translational/torsional elasticity is added—i.e., the stiffness of the pedestal where the robot is mounted—not the resonance frequency of the building or floor. Disturbances from other machinery in the **10–20 Hz** region will be amplified (though somewhat damped by servo control) and may require isolating the robot from the environment.

### Storage Conditions, Robot

| Parameter | Value |
| :--- | :--- |
| Minimum ambient temperature | -25 °C |
| Maximum ambient temperature | 55 °C |
| Maximum ambient temperature (less than 24 hrs) | 70 °C |
| Maximum ambient humidity | 95% |

### Operating Conditions, Robot

| Parameter | Value |
| :--- | :--- |
| Minimum ambient temperature | 0 °C *(Note: Section 1.3.2 specifies +5 °C for manipulator with food-grade lubrication)* |
| Maximum ambient temperature | +50 °C |
| Maximum ambient humidity | 95% at constant temperature |

> **Note:** At low environmental temperature (< 10 °C), as with any other machine, a warm-up phase is recommended to be run with the robot. Otherwise there is a risk that the robot stops or runs with lower performance due to temperature-dependent oil and grease viscosity.

### Protection Classes, Robot

| Protection type | Protection class (IEC 60529) |
| :--- | :--- |
| Manipulator, protection type Standard | IP67 |
| External brake release box (option) | IP54 |

### Environmental Information

The product complies with **IEC 63000** (*Technical documentation for the assessment of electrical and electronic products with respect to the restriction of hazardous substances*).

### Other Technical Data

| Data | Description | Note |
| :--- | :--- | :--- |
| Airborne noise level | The sound pressure level outside the working space | < 68 dB (A) Leq (acc. to Machinery directive 2006/42/EG) |

### Representative Power Consumption at Nominal Payload

| Type of movement | IRB 390-15/1300 | IRB 390-10/1300 |
| :--- | :--- | :--- |
| **ISO Cube** — Average power consumption (kW) | 1.25 kW | 1.28 kW |

![ISO Cube Test Path](images/fig_03_iso_cube_xx1000000101.png)
*Figure: ISO Cube (`xx1000000101`), where dimension **A = 320 mm**.*


---

# 1.2 Safety Standards

## 1.2.1 Applicable Standards

> **Note:** The listed standards are valid at the time of the release of this document. Phased-out or replaced standards are removed from the list when needed.

### General

The product is designed in accordance with **ISO 10218-1:2011**, *Robots for industrial environments - Safety requirements - Part 1 Robots*, and applicable parts in the normative references, as referred to from ISO 10218-1:2011. In case of deviations from ISO 10218-1:2011, these are listed in the declaration of incorporation which is part of the product delivery.

### Normative Standards as Referred to from ISO 10218-1

| Standard | Description |
| :--- | :--- |
| ISO 9283:1998 | Manipulating industrial robots - Performance criteria and related test methods |
| ISO 10218-2 | Robots and robotic devices - Safety requirements for industrial robots - Part 2: Robot systems and integration |
| ISO 12100 | Safety of machinery - General principles for design - Risk assessment and risk reduction |
| ISO 13849-1:2006 | Safety of machinery - Safety related parts of control systems - Part 1: General principles for design |
| ISO 13850 | Safety of machinery - Emergency stop - Principles for design |
| IEC 60204-1 | Safety of machinery - Electrical equipment of machines - Part 1: General requirements |

### Deviations from ISO 10218-1:2011 for IRC5 with MultiMove

A deviation exists towards ISO 10218-1:2011, paragraph 5.9 *Control of simultaneous motion*, for the option MultiMove. See the application manual for MultiMove.

### Region Specific Standards and Regulations

| Standard | Description |
| :--- | :--- |
| ANSI/RIA R15.06 | Safety requirements for industrial robots and robot systems |
| ANSI/UL 1740 | Safety standard for robots and robotic equipment |
| CAN/CSA Z 434 | Industrial robots and robot systems - General safety requirements |

### Other Standards Used in Design

| Standard | Description |
| :--- | :--- |
| ISO 9787:2013 | Robots and robotic devices - Coordinate systems and motion nomenclatures |
| IEC 61000-6-2 | Electromagnetic compatibility (EMC) - Part 6-2: Generic standards - Immunity standard for industrial environments |
| IEC 61000-6-4 | Electromagnetic compatibility (EMC) - Part 6-4: Generic standards - Emission standard for industrial environments *(Note: Replaced by IEC 60974-10:2014 for arc welding robots)* |
| ISO 13732-1:2006 | Ergonomics of the thermal environment - Part 1 |
| IEC 60974-1:2012 | Arc welding equipment - Part 1: Welding power sources *(Valid for arc welding robots)* |
| IEC 60974-10:2014 | Arc welding equipment - Part 10: EMC requirements *(Valid for arc welding robots)* |
| ISO 14644-1:2015 | Classification of air cleanliness *(Only robots with protection Clean Room)* |
| IEC 60529:1989 + A2:2013 | Degrees of protection provided by enclosures (IP code) |


---

# 1.3 Installation & 1.4 Calibration and References

## 1.3 Installation

### 1.3.1 Introduction to Installation

IRB 390 is adapted for normal industrial environment. Depending on the robot version, an end effector with max. weight including payload can be mounted on the tool flange (axis 6). See [Load diagrams](04_load_diagrams_and_dimensions.md).

- **Extra loads:** The upper arm can handle an additional load of **0.5 kg**.
- **Working range limitation:** Working range can only be limited by software, not mechanically. Customer can set Cartesian workspace limits if needed.

---

### 1.3.2 Operating Requirements

#### Protection Standard

| Robot variant | Protection standard IEC 60529 |
| :--- | :--- |
| All variants, manipulator | IP67 |

#### Explosive Environments

The robot must not be located or operated in an explosive environment.

#### Working Range Limitations

No mechanical limitation.

#### Ambient Temperature & Relative Humidity

| Description | Protection class | Value |
| :--- | :--- | :--- |
| Manipulator with food-grade lubrication during operation | Standard | +5 °C (41 °F) to +50 °C (122 °F) |
| Complete robot relative humidity (operation, transportation, storage) | Standard | Max. 95% at constant temperature |

> **Note:** At low environmental temperature < 10 °C, as with any other machine, a warm-up phase is recommended to be run with the robot. Otherwise there is a risk that the robot stops or runs with lower performance due to temperature-dependent oil and grease viscosity.

---

### 1.3.3 Mounting the Manipulator

#### Assembly Illustration & Order

![IRB 390 Assembly Illustration](images/fig_04_assembly_illustration_xx2000000683.png)
*Figure: Assembly illustration (`xx2000000683`)*

> **Note:** The mounting washer (a) and sealing (b) are packed separately in the delivery.

1. Install the base unit.
2. Move the upper arms into synchronization position.
3. Attach the lower arms to the upper arms.
4. Attach the delta unit to the lower arms.
5. Attach the telescopic unit.
6. Calibrate the robot.

#### Note Regarding $M_{xy}$ and $F_{xy}$

The bending torque ($M_{xy}$) can occur in any direction in the XY-plane of the base coordinate system. The same applies to the transverse force ($F_{xy}$).

#### Fastening Holes Robot Base (View from Above)

![Fastening Holes Robot Base — View from Above](images/fig_05_fastening_holes_base_xx2000002050.png)
*Figure: Fastening holes robot base (`xx2000002050`)*

#### Hole Configuration, Base

![Hole Configuration, Base](images/fig_06_hole_config_base_xx2000000018.png)
*Figure: Hole configuration, base (`xx2000000018`)*

| Pos | Description |
| :--- | :--- |
| **1** | Axis-1 gearbox |
| **2** | Axis-2 gearbox |
| **3** | Axis-3 gearbox |
| **A** | Attachment holes for lifting eyes |
| **B** | Robot mounting holes |
| **G1, G2, G3** | Reference plane for each gearbox |

The three support points of the manipulator base box shall be mounted against three flat surfaces with a flatness within the specification (**0.3 mm**). Use shims if necessary.

#### Attachment Screws

| Parameter | Specification |
| :--- | :--- |
| **Suitable screws** | M16 stainless steel. Minimum length of thread engagement: 24 mm |
| **Quantity** | 3 pcs |
| **Quality** | Minimum quality: A4-80 |
| **Suitable washer** | 12.5×24×6.5 Steel; 17×25×3 coated stainless steel |
| **Distance washer and sealing** | Distance washer: `3HAC070543-001`; Sealing ring: `3HAC074660-001` *(Included in manipulator delivery; replace if damaged)* |
| **Tightening torque** | **250 Nm** |
| **Level surface requirements** | **0.3 mm** |

![Distance Washer and Sealing Ring](images/fig_07_distance_washer_sealing_xx2000000260.png)
*Figure: Distance washer and sealing ring (`xx2000000260`)*

---

### 1.3.4 Type of Lubrication in Gearboxes

Information about the type of lubrication, article number, as well as the amount in the specific gearbox can be found in *Technical reference manual - Lubrication in gearboxes* (`3HAC042927-001`) via ABB Robotics One (`https://one.robotics.abb.com/en/knowledge-hub`).

![Location of Gearboxes](images/fig_08_location_gearboxes_xx1900000303.png)
*Figure: Location of gearboxes (`xx1900000303`)*

| Pos | Description |
| :--- | :--- |
| **A** | Axis-1 gear |
| **B** | Axis-2 gear |
| **C** | Axis-3 gear |
| **D1** | Axis-4 gear prestage |
| **D2** | Axis-4 gear |
| **E1** | Axis-5 gear prestage |
| **E2** | Axis-5 gear |

---

### 1.3.5 Installing a Brake Release Box (Option)

The robot cable harness is prepared for connecting a brake release box, as an option and as an addition to the standard brake release button. This option is valuable if access to the standard brake release button is limited.

> **CAUTION:** Risk of unintended contact with the push button. Place the brake release box in a way that eliminates the risk of unintended contact with the push button.

> **Note:** The equipment must be installed in accordance with the specified protection class (IP54). Place the equipment in a manner that makes it obvious which manipulator it is connected to.

![Brake Release Box Installation](images/fig_09_brake_release_box_xx2200000273.png)
*Figure: Brake release box routed to SMB battery compartment (`xx2200000273`)*

| Pos | Description |
| :--- | :--- |
| **A** | Brake release box assembly |
| **B** | Connection to robot cable harness connector `R3.H1` |

#### Technical Specification

| Function | Data |
| :--- | :--- |
| Signal | 24V DC |
| Current | 13A continuously |

#### Required Equipment

| Equipment | Note |
| :--- | :--- |
| 2-core cable, shielded | Maximum cable length: 3 m. |
| Cable connector | — |
| Cable gland | To be installed in the SMB battery cover. |
| Push button, momentary push to make | Passive actuator with open spring return push button. Must not be susceptible to ESD. Make an installation assembly with the push button, to be fitted to the robot frame or a similar appropriate location. |

---

## 1.4 Calibration and References

### 1.4.1 Calibration Methods

| Type of calibration | Description | Calibration method |
| :--- | :--- | :--- |
| Standard calibration | The calibrated robot is positioned at calibration position. Standard calibration data is found on the SMB (serial measurement board) or EIB in the robot. | Axis Calibration |

**Axis Calibration** is the standard recommended method for IRB 390, supporting:
- Fine calibration
- Update revolution counters
- Reference calibration

The calibration equipment for Axis Calibration is delivered as a toolkit, and step-by-step instructions are guided on the FlexPendant.

### 1.4.2 Fine Calibration

Fine calibration is performed using the Axis Calibration method.

![IRB 390 Axes Overview](images/fig_01_robot_axes_xx2000000006.png)
*Figure: Axes 1–5 (`xx2000000006`)*

### 1.4.3 Synchronization Marks and Axis Movement Directions

#### 1.4.3.1 Synchronization Marks and Synchronization Position for Axes

![Synchronization Marks — IRB 390-10/1300 and IRB 390-15/1300](images/fig_10_synchronization_marks_xx2000000004.png)
*Figure: Synchronization marks (`xx2000000004`)*

#### 1.4.3.2 Calibration Movement Directions for All Axes

When calibrating, the axis must consistently be run towards the calibration position in the same direction in order to avoid position errors caused by backlash in gears. Calibration service routines handle calibration movements automatically and may differ from the positive jogging directions shown below.

![Calibration Movement and Jogging Directions](images/fig_01_robot_axes_xx2000000006.png)
*Figure: Positive and negative jogging/calibration directions (`xx2000000006`)*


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


---

# 1.7 Maintenance, 1.8 Robot Motion, and 1.9 Typical Cycle Times

## 1.7 Maintenance and Troubleshooting

The robot requires only minimum maintenance during operation. It has been designed to make it as easy to service as possible:

- Maintenance-free AC motors are used.
- Oil is used for the gear boxes.
- All cabling is fixed, with no movements. In the unlikely event of a failure, its modular design makes it easy to change.

The maintenance intervals depend on the use of the robot; the required maintenance activities also depend on selected options. For detailed information on maintenance procedures, see *Product manual - IRB 390*.

---

## 1.8 Robot Motion

### 1.8.1 Working Range

#### Illustration, Working Range IRB 390-15/1300

This illustration shows the unrestricted working range of the robot.

![Working Range — IRB 390-15/1300](images/fig_22_working_range_15kg_xx1900001423.png)
*Figure: Working range IRB 390-15/1300 (`xx1900001423`)*

| Measurement a | Measurement b | Measurement c | Measurement d | Measurement e |
| :--- | :--- | :--- | :--- | :--- |
| 1,463 mm | 1,274 mm | 1,063 mm | 475 mm | 650 mm |

#### Illustration, Working Range IRB 390-10/1300

This illustration shows the unrestricted working range of the robot.

![Working Range — IRB 390-10/1300](images/fig_23_working_range_10kg_xx1900001422.png)
*Figure: Working range IRB 390-10/1300 (`xx1900001422`)*

| Measurement a | Measurement b | Measurement c | Measurement d | Measurement e |
| :--- | :--- | :--- | :--- | :--- |
| 1,518 mm | 1,329 mm | 1,118 mm | 380 mm | 650 mm |

---

### 1.8.2 Performance According to ISO 9283

At rated load and 1.6 m/s velocity on the ISO test plane with all four robot axes in motion, with different payloads. Values in the table below are the average result of measurements on a small number of robots. Results may differ depending on where in the working range the robot is positioning, velocity, arm configuration, approach direction, load direction, and gearbox backlash.

![ISO 9283 Performance Measurement Definitions](images/fig_24_iso9283_performance_xx0800000424.png)
*Figure: ISO 9283 AP, RP, AT, and RT definitions (`xx0800000424`)*

| Position | Description | Position | Description |
| :--- | :--- | :--- | :--- |
| **A** | Programmed position | **E** | Programmed path |
| **B** | Mean position at program execution | **D** | Actual path at program execution |
| **AP** | Mean distance from programmed position | **AT** | Max deviation from E to average path |
| **RP** | Tolerance of position B at repeated positioning | **RT** | Tolerance of the path at repeated program execution |

#### ISO 9283 Test Results

| Metric | IRB 390-15/1300 | IRB 390-10/1300 |
| :--- | :--- | :--- |
| Pose accuracy, AP¹ (mm) | 0.02 | 0.07 |
| Pose repeatability, RP (mm) | 0.02 | 0.07 |
| Pose stabilization time, PSt (s) within 0.1 mm of the position | 0.14 | 0.30 |
| Pose stabilization overshoot, PSo | 0.16 | 0.29 |
| Path accuracy, AT (mm) | 0.65 | 1.29 |
| Path repeatability, RT (mm) | 0.03 | 0.05 |

*¹ AP according to the ISO test above is the difference between the teached position (position manually modified in the cell) and the average position obtained during program execution.*

#### Backlash Axis 4 and 5

| Protection class | Value |
| :--- | :--- |
| Standard | 20 arc minute |

#### Velocity

| Robot variant | Max Velocity |
| :--- | :--- |
| IRB 390-15/1300 | 5.7 m/s |
| IRB 390-10/1300 | 5 m/s |

---

### 1.8.3 Robot Stopping Distances and Times

The stopping distances and times for category 0 and category 1 stops, as required by EN ISO 10218-1 Annex B, are listed in *Product specification - Robot stopping distances according to ISO 10218-1* (`3HAC048645-001`).

---

## 1.9 Typical Cycle Times

### 1.9.1 Introduction to Typical Cycle Times

Both cycles incorporate an air activation time of **35 ms for picking** and **35 ms for placing**. Air activation takes place during the cycle time.

- **Cycle 1:** 90 – 400 – 90 mm movement, with 90° rotation of axis 4.
- **Cycle 2:** 90 – 700 – 90 mm movement, with 90° rotation of axis 4.

### Approximate Cycle Times (seconds)

#### IRB 390-15/1300

| Cycle | 5.0 kg | 15.0 kg |
| :--- | :--- | :--- |
| **Cycle 1** | 0.67 s | 0.79 s |
| **Cycle 2** | 0.81 s | 0.96 s |

#### IRB 390-10/1300

| Cycle | 5.0 kg | 10.0 kg |
| :--- | :--- | :--- |
| **Cycle 1** | 0.74 s | 0.79 s |
| **Cycle 2** | 0.90 s | 0.98 s |


---

# 2 Specification of Variants and Options & 3 Accessories

## 2.1 Introduction to Variants and Options

The different variants and options for the IRB 390 are described in the following sections. The same option numbers are used here as in the specification form. The variants and options related to the robot controller are described in the product specification for the controller.

---

## 2.2 Manipulator

### Variants

| Option | Description |
| :--- | :--- |
| `435-140` | IRB 390-15/1300 |
| `435-141` | IRB 390-10/1300 |

### Protection Class

| Option | Description |
| :--- | :--- |
| `287-4` | Standard, IP67 |

### Signs on Manipulator

| Option | Description |
| :--- | :--- |
| `334-1` | ABB |
| `334-3` | NONE |

### Resolver Connection, Axis 7

A connector for resolver signals for axis 7 located on the base box.

| Option | Description |
| :--- | :--- |
| `864-1` | On base |

![Resolver Connection Axis 7 on Base Box](images/fig_25_resolver_axis7_xx2000002036.png)
*Figure: Resolver connection axis 7 (`xx2000002036`)*

### Safety Lamp

| Option | Description |
| :--- | :--- |
| `213-1` | A safety lamp with an orange fixed light can be mounted on the robot frame. Cable length 400 mm. The lamp is active in MOTORS ON mode. |

### Remote Brake Release Kit

| Option | Description |
| :--- | :--- |
| `1584-1` | Remote brake release |

The remote brake release is an extra brake release button not installed on the manipulator. With a cable connected to the manipulator it can be located where it is suitable in or outside of the production cell.

![Remote Brake Release Kit](images/fig_26_remote_brake_release_xx2100002104.png)
*Figure: Remote brake release kit (`xx2100002104`)*

---

## 2.3 Floor Cables

### Manipulator Cable - Length

| Option | Description |
| :--- | :--- |
| `210-1` | 3 m |
| `210-2` | 7 m |
| `210-3` | 15 m |
| `210-4` | 22 m |
| `210-5` | 30 m |

---

## 2.4 Process

### Process Module

| Option | Type | Description |
| :--- | :--- | :--- |
| `768-1` | Empty cabinet small | See *Product specification - Controller IRC5 with FlexPendant* |
| `768-2` | Empty cabinet large | See *Product specification - Controller IRC5 with FlexPendant* |
| `715-1` | Installation kit | See *Product specification - Controller IRC5 with FlexPendant* |

---

## 2.5 Warranty

For the selected period of time, ABB will provide spare parts and labor to repair or replace the non-conforming portion of the equipment without additional charges. During that period, it is required to have a yearly Preventative Maintenance according to ABB manuals to be performed by ABB. If due to customer restraints no data can be analyzed with ABB Connected Services for robots with OmniCore controllers, and ABB has to travel to site, travel expenses are not covered. The Extended Warranty period always starts on the day of warranty expiration. Warranty Conditions apply as defined in the Terms & Conditions.

*(Note: This description above is not applicable for option Stock warranty `[438-8]`.)*

| Option | Type | Description |
| :--- | :--- | :--- |
| `438-1` | Standard warranty | Standard warranty is 12 months from Customer Delivery Date or latest 18 months after Factory Shipment Date, whichever occurs first. Warranty terms and conditions apply. |
| `438-2` | Standard warranty + 12 months | Standard warranty extended with 12 months from end date of the standard warranty. Warranty terms and conditions apply. Contact Customer Service in case of other requirements. |
| `438-4` | Standard warranty + 18 months | Standard warranty extended with 18 months from end date of the standard warranty. Warranty terms and conditions apply. Contact Customer Service in case of other requirements. |
| `438-5` | Standard warranty + 24 months | Standard warranty extended with 24 months from end date of the standard warranty. Warranty terms and conditions apply. Contact Customer Service in case of other requirements. |
| `438-6` | Standard warranty + 6 months | Standard warranty extended with 6 months from end date of the standard warranty. Warranty terms and conditions apply. |
| `438-7` | Standard warranty + 30 months | Standard warranty extended with 30 months from end date of the standard warranty. Warranty terms and conditions apply. |
| `438-8` | Stock warranty | Maximum 6 months postponed start of standard warranty, starting from factory shipment date. Note that no claims will be accepted for warranties that occurred before the end of stock warranty. Standard warranty commences automatically after 6 months from Factory Shipment Date or from activation date of standard warranty in WebConfig. Special conditions apply; see *Robotics Warranty Directives*. |

---

# 3 Accessories

## 3.1 Introduction to Accessories

There is a range of tools and equipment available, especially designed for the manipulator.

- **Basic software and software options for robot and PC:** See *Product specification - Controller IRC5* and *Product specification - Controller software IRC5*.
- **PickMaster and vision system:** See *Product specification - PickMaster® Twin*.

---

## ABB Robotics Contact Information

- **ABB Robotics Sweden AB** — S-721 71 VÄSTERÅS, Sweden | Tel: +46 10-732 50 00
- **ABB Robotics Norway AS** — Nordlysvegen 7, N-4340 BRYNE / Box 265, N-4349 BRYNE, Norway | Tel: +47 22 87 2000
- **ABB Robotics (Shanghai) Limited** — No. 39, 99 Miaoqiao Road, Pudong New Area, Shanghai, 201315, China | Tel: +86 21 6105 6666
- **ABB Robotics LLC** — 1250 Brown Road, Auburn Hills, MI 48326, USA | Tel: +1 248 391 9000
- **Web:** https://abb.com/robotics
