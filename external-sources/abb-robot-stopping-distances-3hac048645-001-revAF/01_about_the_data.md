---
title: "ABB 3HAC048645-001 Rev AF — 1 About the Data"
description: "Verbatim Markdown conversion of ABB Product specification - Robot stopping distances according to ISO 10218-1, 3HAC048645-001 Rev AF — file 01_about_the_data.md."
type: clip
publisher: ABB
document_id: 3HAC048645-001
revision: AF
document_checked_in: 2026-06-15
source: "Markdown conversion supplied by me (Nimish Bhatt) as ABB_Robot_Stopping_Distances_ISO_10218-1_MD.zip; original PDF via ABB Robotics One"
accessed: 2026-11-28
author: Nimish Bhatt (ingest)
immutable: true
ingest_note: "Text of all 28 files ingested. Images ingested only for front matter, IRB 1200, IRB 360, IRB 365, IRB 390 (80 of 978); add other families' graphs from the original zip when needed."
tags: [external-source, abb, safety, stopping-distance, iso-10218-1]
---
# 1 About the Data

## Robot Stopping Distances and Times

For articulated and SCARA robots, all measurements and calculations of stopping distances and times are done according to **ISO 10218-1**, with single axis motion on axes 1, 2, and 3. If more than one axis is used for the movement, then the stopping distance and time can be longer or shorter. The movement of the axes does not necessarily represent the actual application. Therefore, the braking distance must be validated for each application.

Normal delays of the hardware and software are taken into account. See [Reading the data](#reading-the-data).

For **delta robots** (parallel arm), the values are based on movement by all axes, as these axes always move together. Only stopping times and linear stopping distances are presented.

For **positioners**, the values are based on single axis movement.

The stop categories 0 and 1 are according to **IEC 60204-1**.

---

## Stop Category 0

The stopping distance and time for stop category 0 are simulated using maximum speed, maximum payload, and the arm stretched out to the maximum reach.

> **Note:** For SCARA robots without brakes on axis 1 and 2, the stopping distances for stop category 0 in actual applications can be longer than those stated in this document because without brakes, it is friction that will stop the robot.

---

## Stop Category 1

### Robots

The stop category 1 data are based on calculations in simulation of worst case scenarios and are verified by measurements.

The simulations and verifications are done with the default value (100%) for the system parameter `AccSet`. Changing this value will affect the stopping distances and times (only for robots running on versions prior to RobotWare 6.01).

> **Note:** Stop category 1 is a controlled stop and will therefore have less deviation from the programmed path compared with stop category 0.

For robots, the stopping distance and time for stop category 1 is provided for three arm extensions and three payloads: **100%**, **66%**, and **33%** of the maximum values for the robot. Speed and zone data in simulations are based on **TCP0**.

### Positioners

For positioners, stopping distance and time is provided for three payloads (**100%**, **66%**, and **33%** of maximum values). No extension zones are applicable. Positioners with more than one station are presented with only one station data as the stations are identical.

### Loads

The used loads represent the rated load, with rated inertia in the load diagram, maximum CoG Z, and zero CoG X and CoG Y. No arm load is used. At 66% load and 33% load, the mass and inertia are reduced to 66% and 33%, while CoG Z remains the same as for 100% load.

### Extension Zones for Articulated Robots

The extension zone for stop category 1 is based on the **wrist center point (WCP)**. Radius R is measured from the axis-1 center.

| Zone | Definition | Diagram |
| :--- | :--- | :--- |
| **Zone 0 (Z0)** | Radius (R) is 0–33% of maximum reach of the WCP | ![Zone 0 (Z0) — xx1300002264](images/00_front_matter/fig_01_zone0_xx1300002264.jpg) |
| **Zone 1 (Z1)** | Radius (R) is 33–66% of maximum reach of the WCP | ![Zone 1 (Z1) — xx1300002265](images/00_front_matter/fig_02_zone1_xx1300002265.jpg) |
| **Zone 2 (Z2)** | Radius (R) is 66–100% of maximum reach of the WCP | ![Zone 2 (Z2) — xx1300002266](images/00_front_matter/fig_03_zone2_xx1300002266.jpg) |

### Speed

- For **robots**, TCP0 speed is measured in **meters per second (m/s)** when the stop is triggered.
- For **positioners**, speed is angular speed in **radians per second (rad/s)**.

### Stopping Distances

The stopping distance is measured in **degrees (°)** for articulated robots and positioners.

> **Note:** The stopping distances are presented as angles. Large angles with TCP0 close to the rotation center do not necessarily correspond to a long stopping distance. Therefore a large stop angle can represent a short TCP stop distance.

> **Note:** The stopping distance for **delta robots** is measured in **meters (m)**.

### Stopping Times

The stopping time is measured in **seconds (s)**.

---

## Limitations

- The stopping distance can vary depending on additional loads on the robot.
- The stopping distance for stop category 0 can vary depending on individual brakes and their friction.
- This document includes the robot variants that are part of the official product offer at the time of release of this revision.

---

## Reading the Data

- Stop category 0 data is presented in tables (or graphs for IRBP positioners), with distance and time for each axis.
- Stop category 1 data is presented as graphs with curves representing the different loads (`m=100%`, `m=66%`, `m=33%`).

There is a short delay in the stop, which means that if the axis is accelerating when the stop is initiated (C), it will continue to accelerate during this delay time. This can result in graphs where a higher load (A) gives a shorter stopping distance than a smaller load (B).

![TCP Speed vs Time During Stop Delay](images/00_front_matter/fig_04_tcp_speed_delay_xx2300001041.png)
*Figure: Effect of stop delay on accelerating axis (`xx2300001041`). The TCP speed is the actual speed when the stop is initiated, which is not necessarily the programmed speed.*

---

## Naming of Product Variants in This Document

The product variants presented in this document are named according to their reach and capacity. This corresponds to their official variant name, with a few exceptions due to different data sources (e.g., IRB 6650S 125/3.5 listed as IRB 6650S 3.45 m 125 kg).
