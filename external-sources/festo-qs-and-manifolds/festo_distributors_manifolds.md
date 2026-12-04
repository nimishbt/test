---
author: Unknown (not a Festo document)
cluster: hul-pouch-case-packer
date_fetched: 2026-12-04
description: Reference notes on Festo QSLV/QSQ/QST3/QSYTF multiple distributors, FR manifolds, GF rotary distributors and KM multi-tube connectors
media_type: text/markdown
preservation: text-extracted
sha256: ec59011c2cec2b9aec10d586d6b6baf017ab5fab951595a6a9998415c8832453
source_url: e5f2ea72-festo_qs_and_manifolds_markdown.zip / festo_distributors_manifolds.md (uploaded by user; original origin not stated)
tags:
  - source
  - immutable
  - layer-ingest
  - text
  - festo
  - fittings
title: Festo Multiple Distributors & Manifold Fittings Reference
type: source
---
# Festo Multiple Distributors & Manifold Fittings Reference

![Multiple Distributors and Manifolds](images/manifolds_overview.png)

## 1. Push-In Multiple Distributors (Riser & Inline Splitters)

Festo push-in multiple distributors split a single compressed air supply port into multiple branch outlets without requiring separate manifold blocks. All threaded stud variants rotate **360°** around the hollow banjo bolt for conflict-free tubing alignment.

| Series | Geometry | Supply Connection (Inlet) | Branch Outlets | Operating Pressure | Key Application |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **QSLV2** | 2-tier L-riser | R1/8 to R1/2, G1/8 to G1/2 | 2x push-in (4–12 mm) | -0.95 to 14 bar | Dual-branch port splitting |
| **QSLV3** | 3-tier L-riser | R1/8 to R1/2, G1/8 to G1/2 | 3x push-in (4–12 mm) | -0.95 to 14 bar | Compact 3-actuator supply |
| **QSLV4** | 4-tier L-riser | R1/8 to R1/2, G1/8 to G1/2 | 4x push-in (4–12 mm) | -0.95 to 14 bar | High-density vertical riser |
| **QSLV6** | 6-tier L-riser | R1/4 to R1/2, G1/4 to G1/2 | 6x push-in (4–10 mm) | -0.95 to 14 bar | Maximum port multiplication |
| **QSQ** | Straight 4-way | M5, R1/8, R1/4, G1/8, G1/4, or Push-in | 4x inline push-in (4–6 mm) | -0.95 to 14 bar | Flat bulkhead/frame routing |
| **QST3** | 3-way T-riser | R1/8 to R3/8, G1/8 to G3/8 | 3x opposing push-in | -0.95 to 14 bar | Bi-directional line splitting |
| **QSYTF** | Twin Y-distributor | R1/8 to R1/2, G1/8 to G1/2 | 2x Y-branches (4 outlets) | -0.95 to 14 bar | Parallel dual-pair supply |

### Ordering Syntax Examples
* **`QSLV3-1/8-6`**: 3-outlet L-shaped multiple distributor, R1/8 male inlet, three 6 mm push-in outlets.
* **`QSLV4-G1/4-8`**: 4-outlet L-shaped multiple distributor, G1/4 male inlet with sealing ring, four 8 mm push-in outlets.
* **`QSQ-1/4-4`**: 4-outlet straight multiple distributor, R1/4 inlet, four 4 mm push-in outlets.
* **`QSQ-6-4`**: Tube-to-tube inline distributor, 6 mm push-in supply reduced to four 4 mm push-in outlets.

---

## 2. Threaded Aluminum Distribution Manifolds (FR Series)

When rigid threaded ports, larger flow cross-sections, or frame-mounted distribution strips are required, Festo provides the **FR** anodized aluminum manifold block family.

### FR Series Specifications
* **Material:** Wrought aluminum alloy, anodized (CRC 2 moderate corrosion resistance).
* **Operating Pressure:** -0.95 to 16 bar (-0.095 to 1.6 MPa).
* **Ambient Temperature:** -10 °C to +60 °C (up to +80 °C depending on seals).
* **Mounting:** Through-holes for direct M4/M5/M6 screw mounting onto machine frames or DIN-rail adapters.

### Standard FR Configurations
* **FR-4 / FR-8 / FR-9 (Single-Sided Rail):**
  * End supply ports (`G1/4`, `G3/8`, or `G1/2`) with 4, 8, or 9 linear outlet ports (`M5`, `G1/8`, or `G1/4`) along one face.
* **FR-2x... (Double-Sided Block):**
  * Opposing outlet ports on both sides of the manifold bar for central machine spine distribution.
* **FRZ (Z-Form / Star Distributor):**
  * Compact cross/star block with 1 central supply port (`G1/8` to `G1/2`) and 3 to 5 radial threaded outlets.

---

## 3. Rotary Unions & Multi-Tube Bulkhead Interfaces

![Rotary Distributors and Multi-Tube Cartridges](images/rotary_and_cartridges.png)

### GF Series Rotary Distributors
Designed to transfer compressed air or vacuum from stationary machine frames into continuously rotating indexing tables, rotary grippers, or winders.
* **Channels:** 1, 2, or 4 independent pneumatic passages.
* **Port Sizes:** `M5`, `G1/8`, `G1/4`, `G3/8`, `G1/2`.
* **Max Rotational Speed:** Up to 3,000 rpm (size-dependent).
* **Operating Pressure:** -0.95 to 10 bar.

### KM Series Multi-Tube Connectors
* Consolidates **2 to 22 individual pneumatic tubes** (3 mm, 4 mm, or 6 mm OD) into a single keyed, quick-disconnect plug and socket assembly.
* Eliminates cross-connection errors during tool changes, cabinet door disconnects, or modular machine transport.

### QSP / QSPK Cartridge Manifold Inserts
* Drop-in push-in cartridges (`QSP10`, `QSP14`, `QSPK`) pressed directly into custom machined manifold plates or Festo valve terminals (**VTSA**, **VTUS**, **MPA-S**).
* Available in straight, 90° elbow (`QSPLK`), and double-outlet configurations.
