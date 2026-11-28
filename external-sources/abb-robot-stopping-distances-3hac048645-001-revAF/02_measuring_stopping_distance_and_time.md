---
title: "ABB 3HAC048645-001 Rev AF — 2 Measuring Stopping Distance and Time"
description: "Verbatim Markdown conversion of ABB Product specification - Robot stopping distances according to ISO 10218-1, 3HAC048645-001 Rev AF — file 02_measuring_stopping_distance_and_time.md."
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
# 2 Measuring Stopping Distance and Time

## Preparations Before Measuring

For measurement and calculation of overall system stopping performance, see **ISO 13855:2010**.

The measurement shall be done for the selected stop category. The emergency stop button on the robot controller is configured for **stop category 0** on delivery. A risk assessment can conclude the need for another stop category. The stop category can be changed through the system parameter `Function` (topic `Controller`, type `Safety Run Chain`).

> **CAUTION:** The measurement and calculation of overall stopping performance for a robot must be tested with its correct load, speed, and tools, in its actual environment, before the robot is taken into production. Validating the actual data can be part of a yearly maintenance routine.
>
> All load and tool data must be correctly defined (weight, CoG, moment of inertia). The load identification service routine can be used to identify the data.

> **CAUTION:** Follow the safety instructions in the respective product manual for the robot.

---

## Measuring with TuneMaster

The software **TuneMaster** can be used to measure stopping distances and times for ABB robots.

1. Download TuneMaster from `www.abb.com/robotics`, section *RobotStudio - Downloads - RobotWare Tools and Utilities*.
2. Install TuneMaster on a computer. Start the TuneMaster app and select **Log Signals**.
3. Connect to the robot controller.
4. Define the I/O stop signal to use for measurement, for example, `ES1` for emergency stop.
5. Define the signal number to use for measurement: **1298** for axis position (value given in radians).
6. Start logging in TuneMaster.
7. Start the test program on the controller.
8. When the axis has reached maximum speed, press the emergency stop button.
9. In TuneMaster, measure the stopping distance and time.
10. Repeat for all installed emergency stop buttons until the identified hazards due to stopping distance and time for axes have been verified.

### Example from TuneMaster

![TuneMaster Stopping Distance Measurement Example](images/00_front_matter/fig_05_tunemaster_example_xx1600000386.jpg)
*Figure: Example from TuneMaster (`xx1600000386`)*
