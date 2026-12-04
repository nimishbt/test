---
title: "ABB 3HAC066568-001 Rev J — 1.1 Structure & Technical Data"
description: "Verbatim Markdown conversion of ABB product specification IRB 390 FlexPacker (IRC5), 3HAC066568-001 Rev J — file 01_structure_and_technical_data.md."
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
