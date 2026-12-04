---
title: "ABB 3HAC066568-001 Rev J — 1.3 Installation & 1.4 Calibration and References"
description: "Verbatim Markdown conversion of ABB product specification IRB 390 FlexPacker (IRC5), 3HAC066568-001 Rev J — file 03_installation_and_calibration.md."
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
