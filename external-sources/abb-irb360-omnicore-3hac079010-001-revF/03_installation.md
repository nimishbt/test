---
title: "ABB 3HAC079010-001 Rev F — 1.3 Installation"
description: "Verbatim Markdown conversion of ABB product specification IRB 360 (OmniCore), 3HAC079010-001 Rev F — file 03_installation.md."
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
