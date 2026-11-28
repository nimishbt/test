---
title: "ABB 3HAC079010-001 Rev F — 1.5 Maintenance, 1.6 Robot Motion, and 1.7 Typical Cycle Times"
description: "Verbatim Markdown conversion of ABB product specification IRB 360 (OmniCore), 3HAC079010-001 Rev F — file 05_maintenance_motion_and_cycle_times.md."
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
