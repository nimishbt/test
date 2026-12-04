---
title: "ABB 3HAC066568-001 Rev J — 1.7 Maintenance, 1.8 Robot Motion, and 1.9 Typical Cycle Times"
description: "Verbatim Markdown conversion of ABB product specification IRB 390 FlexPacker (IRC5), 3HAC066568-001 Rev J — file 05_maintenance_motion_and_cycle_times.md."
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
