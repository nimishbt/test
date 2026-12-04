---
author: SICK AG
date_fetched: 2026-12-04
description: SICK G6 photoelectric proximity sensor with background suppression, PNP, M8 4-pin; data sheet dated 2026-07-23
preservation: text-extracted
sha256: b0cfcf41c6fcaa9c9f3f11c8265093e3604647929ba48885277bace63bc47351
source_url: d8ff15c6-SICK_GTB6-P4211_DataSheet_MD.zip (uploaded by user; Markdown conversion of the SICK data sheet, product page https://www.sick.com/1052438)
tags:
  - source
  - immutable
  - layer-ingest
  - text
  - sick
  - sensor
  - photoelectric
title: SICK GTB6-P4211 (1052438) — photoelectric proximity sensor, G6 — data sheet
type: source
---
# SICK GTB6-P4211 — Photoelectric Proximity Sensor (G6 Family)

- **Manufacturer:** SICK AG (Waldkirch, Germany)
- **Product Family:** G6 — Photoelectric sensors
- **Type:** `GTB6-P4211`
- **Part No.:** `1052438`
- **Data Sheet Date:** 2026-07-23 13:01:11 *(Subject to change without notice)*
- **Product Page:** https://www.sick.com/1052438

![SICK GTB6-P4211 Photoelectric Sensor](images/fig_01_product_photo.png)
*Illustration may differ.*

---

## Ordering Information

| Type | Part No. |
| :--- | :--- |
| `GTB6-P4211` | `1052438` |

Further device versions and accessories at https://www.sick.com/G6.

---

## Detailed Technical Data

### Features

| Parameter | Value / Specification |
| :--- | :--- |
| **Functional principle** | Photoelectric proximity sensor |
| **Functional principle detail** | Background suppression |
| **Sensing range max.** | 5 mm ... 250 mm *(Note 1)* |
| **Sensing range** | 35 mm ... 140 mm |
| **Emitted beam — Light source** | PinPoint LED *(Note 2)* |
| **Emitted beam — Type of light** | Visible red light |
| **Emitted beam — Light spot size (distance)** | Ø 6 mm (100 mm) |
| **Key LED figures — Wave length** | 650 nm |
| **Adjustment** | Mechanical spindle, 5 turns |

1. *Object with 90% remission (based on standard white, DIN 5033).*
2. *Average service life: 100,000 h at $T_U = +25\,^{\circ}\text{C}$.*

---

### Safety-Related Parameters

| Parameter | Value |
| :--- | :--- |
| **$\text{MTTF}_D$** | 1,886 years |
| **$\text{DC}_{\text{avg}}$** | 0% |

---

### Electronics

| Parameter | Value / Specification |
| :--- | :--- |
| **Supply voltage $U_B$** | 10 V DC ... 30 V DC *(Note 1)* |
| **Ripple** | $\pm 10\%$ *(Note 2)* |
| **Current consumption** | 30 mA *(Note 3)* |
| **Protection class** | III |
| **Digital output — Type** | PNP |
| **Digital output — Switching mode** | Light/dark switching |
| **Digital output — Switching mode selector** | Selectable via light/dark selector |
| **Digital output — Signal voltage PNP HIGH/LOW** | $V_S - (\le 3\,\text{V})$ / approx. 0 V |
| **Digital output — Output current $I_{\max}$** | $\le 100\,\text{mA}$ *(Note 4)* |
| **Digital output — Response time** | $< 625\,\mu\text{s}$ *(Note 5)* |
| **Digital output — Switching frequency** | 1,000 Hz *(Note 6)* |
| **Circuit protection** | $A^{(7)}$, $B^{(8)}$, $D^{(9)}$ |

1. *Limit values when operated in short-circuit protected network: max. 8 A.*
2. *May not fall below or exceed $U_V$ tolerances.*
3. *Without load.*
4. *At $U_V > 24\,\text{V}$, $I_{A\max} = 50\,\text{mA}$.*
5. *Signal transit time with resistive load.*
6. *With light/dark ratio 1:1.*
7. *$A = V_S$ connections reverse-polarity protected.*
8. *$B =$ inputs and output reverse-polarity protected.*
9. *$D =$ outputs overcurrent and short-circuit protected.*

---

### Mechanics

| Parameter | Value / Specification |
| :--- | :--- |
| **Housing** | Rectangular |
| **Dimensions ($W \times H \times D$)** | $12\,\text{mm} \times 31.5\,\text{mm} \times 21\,\text{mm}$ |
| **Connection** | Male connector M8, 4-pin |
| **Material — Housing** | Plastic, ABS/PC |
| **Material — Front screen** | Plastic, PMMA |
| **Weight** | 20 g |

---

### Ambient Data

| Parameter | Value / Specification |
| :--- | :--- |
| **Enclosure rating** | IP67 |
| **Ambient operating temperature** | $-25\,^{\circ}\text{C} \dots +55\,^{\circ}\text{C}$ *(Note 1)* |
| **Ambient temperature, storage** | $-40\,^{\circ}\text{C} \dots +70\,^{\circ}\text{C}$ |
| **UL File No.** | `NRKH.E348498` & `NRKH7.E348498` |

1. *Temperature stability following adjustment $\pm 10\,^{\circ}\text{C}$.*

---

### Certificates

- EU declaration of conformity
- UK declaration of conformity
- ACMA declaration of conformity
- Moroccan declaration of conformity
- China RoHS
- China Compulsory Product Certification (CCC) exempt
- cULus certificate
- Photobiological safety (DIN EN 62471) certificate

---

## Dimensional Drawing

![Dimensional Drawing — GTB6-P4211](images/fig_02_dimensional_drawing.png)
*Dimensions in mm (inch).*

| Callout | Description |
| :---: | :--- |
| **1** | Optical axis, receiver |
| **2** | Optical axis, sender |
| **3** | Mounting holes M3 |
| **4** | LED indicator green: Supply voltage active |
| **5** | LED indicator yellow: Status of received light beam |
| **6** | Light/dark rotary switch: `L` = light switching, `D` = dark switching |

---

## Adjustments & Connection Type

![Adjustments and Connection Type](images/fig_03_adjustments_and_connection.png)

| Callout | Description |
| :---: | :--- |
| **4** | LED indicator green: Supply voltage active |
| **5** | LED indicator yellow: Status of received light beam |
| **7** | Sensitivity control: potentiometer |

---

## Connection Diagram (`CD-066`)

![Connection Diagram CD-066](images/fig_04_connection_diagram_cd066.png)

| Pin | Wire Color | Signal | Description |
| :---: | :---: | :---: | :--- |
| **1** | `BN` (Brown) | `+ (L+)` | Supply voltage ($+10\dots 30\,\text{V DC}$) |
| **2** | `WH` (White) | — | Not connected |
| **3** | `BU` (Blue) | `- (M)` | Ground / Reference ($0\,\text{V}$) |
| **4** | `BK` (Black) | `Q` | PNP switching output |

---

## Characteristic Curve (`GTB6`)

![Characteristic Curve GTB6](images/fig_05_characteristic_curve.png)

| Curve | Description |
| :---: | :--- |
| **1** | Object with 90% remission (based on standard white, DIN 5033) |
| **2** | Sensing range on gray, 18% remission factor |
| **3** | Sensing range on black, 6% remission factor |

---

## Light Spot Size (`GTB6`)

![Light Spot Size GTB6](images/fig_06_light_spot_size.png)
*All dimensions in mm (inch).*

| Distance | Light Spot Diameter |
| :--- | :--- |
| **50 mm (1.97 in)** | Ø 6.6 mm (0.26 in) |
| **150 mm (5.91 in)** | Ø 5.6 mm (0.22 in) |
| **250 mm (9.84 in)** | Ø 5.3 mm (0.21 in) |

---

## Sensing Range Diagram (`GTB6`)

![Sensing Range Diagram GTB6](images/fig_07_sensing_range_diagram.png)

| Curve | Target Remission | Recommended Sensing Range | Max. Sensing Range |
| :---: | :--- | :--- | :--- |
| **1** | White (90% remission, DIN 5033) | 35 mm ... 140 mm | 5 mm ... 250 mm |
| **2** | Gray (18% remission factor) | 35 mm ... 140 mm | 7 mm ... 200 mm |
| **3** | Black (6% remission factor) | 35 mm ... 140 mm | 10 mm ... 140 mm |

---

## About SICK AG

SICK is a leading global technology company for intelligent sensors and integrated solutions in industrial automation across logistics and manufacturing operations. Founded in 1946 and headquartered in Waldkirch near Freiburg, Germany, SICK operates a global network in around 40 countries (`SICK.COM`).
