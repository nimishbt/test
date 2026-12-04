---
author: Unknown (not a Festo document)
cluster: hul-pouch-case-packer
date_fetched: 2026-12-04
description: "Reference notes on the Festo QS and QSM push-in fitting series: specs, variants, part-number syntax, tubing"
media_type: text/markdown
preservation: text-extracted
sha256: 693c406d5e3f83a2cb48f071eb2853bcac3d56820da3df2fc204f3a965b471a6
source_url: e5f2ea72-festo_qs_and_manifolds_markdown.zip / festo_qs_series.md (uploaded by user; original origin not stated)
tags:
  - source
  - immutable
  - layer-ingest
  - text
  - festo
  - fittings
title: Festo QS & QSM Push-In Fittings Series Reference
type: source
---
# Festo QS & QSM Push-In Fittings Series Reference

![QS Series Cross Section](images/qs_cross_section.png)

## 1. Series Overview & Operating Specifications

The **Festo QS (Quick Star)** and **QSM (Quick Star Mini)** series are standard push-pull pneumatic fittings engineered for rapid, tool-free tubing assembly across factory automation, machine building, and robotics.

| Parameter | QS Standard Series | QSM Mini Series |
| :--- | :--- | :--- |
| **Operating Pressure (Full Temp)** | -0.95 to 6 bar (-0.095 to 0.6 MPa) | -0.95 to 6 bar (-0.095 to 0.6 MPa) |
| **Temperature-Dependent Pressure** | -0.95 to 14 bar (-0.095 to 1.4 MPa) | -0.95 to 14 bar (-0.095 to 1.4 MPa) |
| **Ambient Temperature Range** | -10 °C to +80 °C | -10 °C to +80 °C |
| **Operating Media** | Compressed air (ISO 8573-1:2010 [7:-:-]), vacuum, water (max. 6 bar at 50 °C) | Compressed air (ISO 8573-1:2010 [7:-:-]), vacuum |
| **Tubing Outer Diameters (Metric)** | 4, 6, 8, 10, 12, 16, 22 mm | 2, 3, 4, 6 mm |
| **Tubing Outer Diameters (Inch - QB/QS)** | 1/8", 5/32", 3/16", 1/4", 5/16", 3/8", 1/2" | 1/8", 5/32", 3/16", 1/4" |
| **Available Thread Standards** | M5, R1/8 to R1/2, G1/8 to G3/4, UNF, NPT | M3, M5, M7, R1/8, G1/8, UNF |
| **Housing & Releasing Ring** | Nickel-plated brass / PBT (Blue POM ring) | Nickel-plated brass / PBT (Blue POM ring) |
| **Sealing & Clamping Elements** | NBR O-ring / High-alloy stainless steel claw | NBR O-ring / High-alloy stainless steel claw |
| **Corrosion Resistance (CRC)** | CRC 1 (Low corrosion stress) | CRC 1 (Low corrosion stress) |

---

## 2. Complete Variant Geometry Matrix

![QS Geometry Variants](images/qs_variants.png)

### Straight Fittings
* **QS / QSM:** Male thread with external hex (BSPT `R` pre-coated with PTFE; BSPP `G` and Metric `M` with captive sealing ring) to push-in tubing.
* **QS-...-I / QSM-...-I:** Male thread with **internal hexagon socket** (Allen key) for tight manifold clearances where an open-end wrench cannot swing.
* **QSF / QSMF:** Female thread to push-in tubing connector.
* **QS-... (Union):** Tube-to-tube straight connector (equal and reducing sizes, e.g., `QS-8-6`).
* **QSS / QSSF:** Bulkhead push-in connectors for panel mounting.

### Elbow & L-Fittings
* **QSL / QSML:** 90° L-fitting, male thread to push-in, **360° orientable** after tightening.
* **QSL-...-H / QSML-...-H:** Long-stem L-fitting for clearing adjacent fittings on dense valve blocks.
* **QSLF:** Female thread 90° elbow push-in fitting.
* **QSW:** 45° angled push-in fitting for smooth tube routing without kinking.

### Tee, Y, and Cross Branch Fittings
* **QST / QSMT:** T-fitting (tube-to-tube-to-tube, equal and reducing).
* **QSTL / QSMTL:** Male stud T-fitting (center thread, two opposing push-in ports), 360° rotatable.
* **QSTF:** Male stud T-fitting with lateral thread (one inline push-in + one 90° push-in).
* **QSY / QSMY:** Y-connector (tube-to-tube Y-branch, equal and reducing).
* **QSYL:** Male stud Y-fitting, 360° orientable.
* **QSX:** 4-way cross push-in union.

### Functional & Specialty QS Variants
* **QSK / QSKL:** Self-sealing push-in fittings with integrated shut-off valve (automatically blocks air loss when tubing is disconnected).
* **QSR / QSRL:** Ball-bearing rotary push-in fittings for oscillating or continuous rotary motion up to 500 rpm.
* **QS-V0:** Flame-retardant variant rated to **UL 94 V-0** for welding cells and rail applications.
* **QSP / QSPK / QSPLK:** Cartridge push-in inserts pressed directly into machined aluminum manifolds or polymer blocks.

---

## 3. Part Numbering Syntax Guide

Festo QS part designations follow a deterministic naming convention:

```text
[Series/Shape] - [Connection 1 (Thread or Tube)] - [Connection 2 (Tube OD)] - [Suffix]
```

* **Example 1: `QS-1/4-8`**
  * `QS`: Quick Star straight male stud fitting
  * `1/4`: R1/4 taper male thread (PTFE pre-coated)
  * `8`: 8 mm outer diameter tubing
* **Example 2: `QSL-G1/8-6`**
  * `QSL`: Quick Star 90° swivel elbow
  * `G1/8`: G1/8 parallel thread with sealing ring
  * `6`: 6 mm outer diameter tubing
* **Example 3: `QSM-M5-4-I`**
  * `QSM`: Quick Star Mini straight fitting
  * `M5`: M5 metric male thread
  * `4`: 4 mm outer diameter tubing
  * `-I`: Internal hex socket drive
* **Example 4: `QST-10-8`**
  * `QST`: Equal/reducing T-connector
  * `10`: 10 mm main run tubing OD
  * `8`: 8 mm branch tubing OD

---

## 4. Recommended Festo Tubing Pairings
* **PUN-H:** Hydrolysis-resistant polyurethane tubing (standard choice for all QS/QSM series).
* **PAN:** Polyamide (nylon) tubing for higher pressure and elevated temperature circuits up to +80 °C.
* **PFAN:** Perfluoroalkoxy (PFA) tubing for chemical resistance and high-temperature environments.
