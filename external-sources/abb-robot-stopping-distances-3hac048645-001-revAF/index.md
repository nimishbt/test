---
title: "ABB robot stopping distances ISO 10218-1, 3HAC048645-001 Rev AF"
description: "Verbatim Markdown conversion of ABB Product specification - Robot stopping distances according to ISO 10218-1, 3HAC048645-001 Rev AF — file README.md."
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
# ABB Robot Stopping Distances According to ISO 10218-1

![Cover — ABB Robot Stopping Distances](images/00_front_matter/fig_00_cover.png)

- **Document ID:** `3HAC048645-001` | **Revision:** AF
- **Pages:** 484 | **Markdown Files:** 28 (README + 3 Front Matter + 24 Robot/Positioner Families)
- **Extracted Images:** 978 (organized by chapter inside `images/`, all linked inline in the Markdown files)

---

## Table of Contents

| File | Sections & Variants | Embedded Images |
| :--- | :--- | :--- |
| [00_overview.md](00_overview.md) | Overview, Metadata, References, Revision History (A–AF), ABB Contacts | — |
| [01_about_the_data.md](01_about_the_data.md) | Section 1: About the Data, Stop Categories 0 & 1, Extension Zones, Reading the Data | 4 diagrams |
| [02_measuring_stopping_distance_and_time.md](02_measuring_stopping_distance_and_time.md) | Section 2: Measuring Stopping Distance & Time with TuneMaster | 1 screenshot |
| [03_IRB_1200.md](03_IRB_1200.md) | **3 IRB 1200** (2 variants: 3.1 IRB 1200 0.7 m 7 kg, 3.2 IRB 1200 0.9 m 5 kg) | 36 graphs |
| [04_IRB_1510.md](04_IRB_1510.md) | **4 IRB 1510** (1 variants: 4.1 IRB 1510ID 1.5 m 4 kg) | 18 graphs |
| [05_IRB_1520.md](05_IRB_1520.md) | **5 IRB 1520** (1 variants: 5.1 IRB 1520ID 1.5 m 4 kg) | 18 graphs |
| [06_IRB_1600.md](06_IRB_1600.md) | **6 IRB 1600** (5 variants: 6.1 IRB 1600 1.2 m 6 kg, 6.2 IRB 1600 1.2 m 10 kg, 6.3 IRB 1600 1.45 m 6 kg, 6.4 IRB 1600 1.45 m 10 kg, 6.5 IRB 1600ID 1.5 m 4 kg) | 90 graphs |
| [07_IRB_1660.md](07_IRB_1660.md) | **7 IRB 1660** (2 variants: 7.1 IRB 1660ID 1.55 m 4 kg, 7.2 IRB 1660ID 1.55 m 6 kg) | 36 graphs |
| [08_IRB_2600.md](08_IRB_2600.md) | **8 IRB 2600** (5 variants: 8.1 IRB 2600 1.65 m 12 kg, 8.2 IRB 2600 1.65 m 20 kg, 8.3 IRB 2600 1.85 m 12 kg, 8.4 IRB 2600ID 1.85 m 15 kg, 8.5 IRB 2600ID 2.00 m 8 kg) | 90 graphs |
| [09_IRB_4400.md](09_IRB_4400.md) | **9 IRB 4400** (3 variants: 9.1 IRB 4400 1.95 m 45 kg, 9.2 IRB 4400 1.95 m 60 kg, 9.3 IRB 4400 2.6 m 10 kg) | 54 graphs |
| [10_IRB_4600.md](10_IRB_4600.md) | **10 IRB 4600** (4 variants: 10.1 IRB 4600 2.05 m 45 kg, 10.2 IRB 4600 2.05 m 60 kg, 10.3 IRB 4600 2.50 m 20 kg, 10.4 IRB 4600 2.55 m 40 kg) | 72 graphs |
| [11_IRB_6620.md](11_IRB_6620.md) | **11 IRB 6620** (1 variants: 11.1 IRB 6620 2.20 m 150 kg) | 18 graphs |
| [12_IRB_6790.md](12_IRB_6790.md) | **12 IRB 6790** (2 variants: 12.1 IRB 6790 2.65 m 235 kg, 12.2 IRB 6790 2.80 m 205 kg) | 36 graphs |
| [13_IRB_8700.md](13_IRB_8700.md) | **13 IRB 8700** (4 variants: 13.1 IRB 8700 3.50 m 800 kg, 13.2 IRB 8700 4.20 m 550 kg, 13.3 IRB 8700LeanID 3.50 m 630 kg, 13.4 IRB 8700LeanID 4.20 m 475 kg) | 72 graphs |
| [14_IRB_460.md](14_IRB_460.md) | **14 IRB 460** (1 variants: 14.1 IRB 460 2.4 m 110 kg) | 18 graphs |
| [15_IRB_660.md](15_IRB_660.md) | **15 IRB 660** (2 variants: 15.1 IRB 660 3.15 m 180 kg, 15.2 IRB 660 3.15 m 250 kg) | 36 graphs |
| [16_IRB_760.md](16_IRB_760.md) | **16 IRB 760** (2 variants: 16.1 IRB 760 3.2 m 445 kg, 16.2 IRB 760 3.2 m 450 kg) | 36 graphs |
| [17_IRB_360.md](17_IRB_360.md) | **17 IRB 360** (6 variants: 17.1 IRB 360 0.8 m 1 kg, 17.2 IRB 360 1.13 m 1 kg, 17.3 IRB 360 1.13 m 3 kg, 17.4 IRB 360 1.13 m 8 kg, 17.5 IRB 360 1.6 m 1 kg, 17.6 IRB 360 1.6 m 6 kg) | 28 graphs |
| [18_IRB_365.md](18_IRB_365.md) | **18 IRB 365** (3 variants: 18.1 IRB 365 0.8 m 1.5 kg, 18.2 IRB 365 1.1 m 1.5 kg, 18.3 IRB 365 1.3 m 1.5 kg) | 6 graphs |
| [19_IRB_390.md](19_IRB_390.md) | **19 IRB 390** (2 variants: 19.1 IRB 390 1.3 m 10 kg, 19.2 IRB 390 1.3 m 15 kg) | 4 graphs |
| [20_IRBP_A.md](20_IRBP_A.md) | **20 IRBP A** (5 variants: 20.1 A250_D1000, 20.2 A500_D1000, 20.3 A500_D1450, 20.4 A750_D1000, 20.5 A750_D1450) | 40 graphs |
| [21_IRBP_B.md](21_IRBP_B.md) | **21 IRBP B** (3 variants: 21.1 B250_D1000, 21.2 B500_D1450, 21.3 B750_D1450) | 36 graphs |
| [22_IRBP_C.md](22_IRBP_C.md) | **22 IRBP C** (2 variants: 22.1 C500, 22.2 C1000) | 8 graphs |
| [23_IRBP_D.md](23_IRBP_D.md) | **23 IRBP D** (6 variants: 23.1 D300_L1250_D1000, 23.2 D300_L1600_D1000, 23.3 D600_L1600_D1000, 23.4 D600_L1600_D1200, 23.5 D600_L2000_D1000, 23.6 D600_L2000_D1200) | 72 graphs |
| [24_IRBP_K.md](24_IRBP_K.md) | **24 IRBP K** (6 variants: 24.1 K1000_D1200, 24.2 K1000_D1400, 24.3 K300_D1000, 24.4 K300_D1200, 24.5 K600_D1200, 24.6 K600_D1400) | 48 graphs |
| [25_IRBP_L.md](25_IRBP_L.md) | **25 IRBP L** (5 variants: 25.1 L1000, 25.2 L2000, 25.3 L300, 25.4 L5000, 25.5 L600) | 20 graphs |
| [26_IRBP_R.md](26_IRBP_R.md) | **26 IRBP R** (10 variants: 26.1 R1000_L1600_D1000, 26.2 R1000_L1600_D1200, 26.3 R1000_L2000_D1000, 26.4 R1000_L2000_D1200, 26.5 R300_L1250_D1000, 26.6 R300_L1600_D1000, 26.7 R600_L1600_D1000, 26.8 R600_L1600_D1200, 26.9 R600_L2000_D1000, 26.10 R600_L2000_D1200) | 80 graphs |
