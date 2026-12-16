---
author: Nimish Bhatt
cluster: projects
customer: Hindustan Unilever Ltd (HUL)
description: "HUL dense-packing pouch case packer (TJ-2 line, HC Liquids, Amli/Vapi): 3 ABB IRB 390-15 delta cells pick 1–6 L pouches into boxes on a 3-station line; grippers, conveyors, pneumatics, transfer mechanism."
disciplines:
  - mechanical
  - robotics
  - pneumatics
  - controls
  - electrical
  - safety
drive_folder: G:\.shortcut-targets-by-id\1h0BzXrjFqtU6oKT5K3iEIYASNFCPt8tG\Nimish Bhatt\Claude\pouch_gripper (grippers)
industry: home care liquids — secondary packaging
owner: me
project_code: CG000126
site: HUL Amli, near Vapi
started: on or before 2026-10-15 (design review date)
status: detailed-design
tags:
  - project
  - case-packer
  - delta-robot
  - abb
  - irb-390
  - gripper
  - pneumatics
  - pouch
title: CG000126 HUL pouch case packer — brief
type: project
project_name: HUL pouch case packer
---
# CG000126 HUL pouch case packer — brief

Project code CG000126 (also called HUL Ph2 case packer, TJ-2 line, HC Liquids). Collected on 2026-11-30 from my earlier Claude chats and Claude's memory. "(AI)" marks the assistant's calculations or suggestions that I haven't confirmed; "(?)" marks details the chat records left uncertain.

## Scope

- Robotic case packer for liquid-soap / detergent pouches. **3 ABB IRB 390-15/1300 delta robots**, ceiling-mounted, pick pouches lying flat off a belt conveyor and place them into a collation / receiving station that feeds boxes.
- **SKUs:** 1 L, 2 L, 3.2 L, 4 L, 5 L and 6 L pouches.
- **Line:** 3 filling stations at 25 boxes/min total (8.33/min per station, 7.2 s cycle).
  - Conveyor sections are 2.8 m long; the conveyors are 500 and 700 mm wide.
  - Boxes are 396 x 350 mm, with the 350 side leading.
  - 19 photo-eyes in the simulation.
- **Schedule:**
  - HUL design review on 15–16 Oct 2026 (MoM with 66 points).
  - FAT in December; the planning documents disagree on the date (1–15 Dec vs "December").
  - Delivery to HUL site near Vapi before **20 Dec 2026**.
- **Team:**
  - Nimish (design lead)
  - Apurva (overall lead, conveyors)
  - Parth, Priyansh (design, frames)
  - Deepak, Nirav (panel, safety wiring)
  - Bhavin, Harshal (programming, HMI)
  - Jignesh Prajapati (procurement)
  - Jignesh Parmar (coordination)
  - Sudesh (ABB robot delivery)
  - Najim bhai (mechanical fitment quality)

## Robot cell geometry

- **Heights:**
  - Robot mounting height 3150 mm (frame top 3130 + 20 mm plate).
  - Belt conveyor 1710 mm from the floor (was 1707).
  - Receiving station 374 mm below the belt.
- **Reach finding (AI):** drop height is set mainly by drop radius from the robot centre (tighter inside about 475 mm radius), not by gripper length; 1 L is the worst case.
- **Reach drawings:** CG000126-RCH-001 and -002 compare current vs moved robot positions, including frame obstructions.
- **Vertical reach (Dec 2026):** at belt 1707–1710 lifted 5L/6L pouches rub the belt; receiving box rim is at belt height, bottom 1331, fixed. Proposal (AI): raise robot +40 mm on spacers → ~35 mm under 6L, 1L drop ~66 mm. Pouch hanging lengths, drops and ABB mounting checks: [vertical reach note](./robot-reach-vertical.md).

## Grippers (EOAT)

- **Three grippers, swapped on a Gimatic QC90 quick changer:** PG-1L2L, PG-3L4L (3.2 L / 4 L) and PG-5L6L.
- **Heights** (robot flange to the lip closest to the flange, set 2026-12-09): 1L/2L 190 mm, 3.2L/4L 170 mm, 5L/6L 170 mm. Details in [pouch grippers](pouch-grippers.md).
- **Cups:** cup-to-cup lip gap is 10 mm on all grippers.
  - 1L2L: 2 x 80 mm single-fold.
  - 3L4L: 2 x 80 single-fold + 1 x 63 three-fold.
  - 5L6L: 4 x 63 single-fold + 1 x 80 three-fold.
- **Vacuum:** every cup has its own Piab VGS4005 SX42 Ø6 mm ejector, about 130 Nl/min at 4.3 bar, max vacuum about -52 kPa.
- **Blow-off:** fed into each ejector's vacuum port with Festo QSL-G1/8-6 fittings. Keep fittings common across grippers.
- **Construction:**
  - Tilting plate on an inverted U bracket, tab-and-slot, with flush corner gussets.
  - Lock holes give 3 fixed tilt angles per gripper. Base tilts from photo analysis were 8 / 13 / 12 deg; 5L6L positions are 9.5 / 12 / 14.5 deg.
  - 5L6L: position B hole sets removed in v17; one hole set per vacuum generator (no slots).
  - 5L6L tilting plate: cut-outs A±, B±, C replaced by one centre spine slot for tube routing (v21); all corners radiused except the tab notches.
  - Bulkhead exhaust pass-through, with flush plugs.
- **Flange screws:** must be M8x16 grade 12.9 per the ABB spec; 8.8 was found and corrected.
- **Clearance:** the gripper must not collide when dropping pouches into the collation unit. Check valves must sit inside the pouch envelope in the operating view, so they go on the opposite port.
- **Payload:** check mass, CG offset and inertia against the IRB 390 load diagram for every gripper. Robot data sheets with payload and motion guidance were made for the automation engineers.
- **Known model issues (AI):** blanking plugs double-occupy the ejector ports alongside the QSL fittings. Remove them or confirm.
- **Gripper line sizing (2026-11-28):**
  - Valve-to-QC90 lines changed from 16 mm to 12 mm (max 3 m): about 0.33 bar drop at 665 Nl/min.
  - Then robot side changed to QSLV6-G1/4-8 on vacuum valve port 2, with 5 equal 8 mm lines to the QC90 (1 plugged), about 0.07 bar over 3 m; QS-G1/4-8 for blow.
  - 10 mm lines were rejected (about 0.02 bar gain, bulkier).
- **Bought-out parts BOM:** Claude Sheet https://claude.ai/artifact/2Lsd3nXEPXgfF6QNVfD18P
- **Open in the BOM:** cup maker, M8 screw length mismatch, plug/QSL overlap, check-valve outlet fitting.
- **CAD files:** in `Claude\pouch_gripper`, e.g. gripper_1L_2L_v12.sc, 3L2/4L v8, gripper_5L_6L_v22.sc. Handover doc: CAD_handover_pouch_grippers.md.

## Pneumatic circuit (Nov 2026)

**Layout:** each of the 3 filling stations has 2 stoppers, 1 pusher, 1 box transfer and 1 pouch slider. The roller-conveyor infeed adds 1 stopper and 1 pusher to create gaps between boxes.

**Components** (as I specified them: keep as is, only check compatibility):

| Item | Part | Qty |
|---|---|---|
| Stopper | CRDSNU-25-50-PPV-A | 7 |
| Pusher | CRDSNU-B-25-125 | 4 |
| Box transfer | CRDSNU-50-50 | 3 |
| Pouch slider | CRDSNU-50-400-PPV-A | 3 |
| 5/2 valve (one per cylinder) | VUVS-L20-M52-G1/8-F7-1C1 | 17 |
| 3/2 valve (vacuum + blow per robot) | VUVS-L25-M32C-G1/4-F8 | 6 |
| Filter regulator | MSB6-1/2:C4:J152:B1-WP | 1 |
| Vacuum generator | Piab VGS4005 SX42 Ø6 | 1 per cup |

**Piping:**
- 16 mm main.
- 16 mm to the QC90 robot side, superseded by the 12 mm / 8 mm changes above.
- 6 mm on the gripper to each ejector.
- A valve manifold at each station and at the infeed, fed with 16 mm.
- 10 mm from every valve to its cylinder.

**Compatibility notes (AI):**
- All 5/2 valves are monostable, so cylinders go to their spring position on e-stop or air loss.
- Slider stroke is about 1 s, limited by the G1/8 valve.
- The 3/2 valve is near its limit on the 5-ejector gripper (about 665 Nl/min); all 3 robots take about 2000 Nl/min.
- G1/8 x 10 mm push-ins may clash on the VUVS-L20 pitch.
- Valve codes still need their reset letter and coil suffix.

**Corrosion (MoM points 8 and 11; AI suggestion):** stainless CRDSNU/CRDNG in direct splash zones, R3-coated aluminium elsewhere in the spill zone, standard parts outside it. Bellows required (MoM 8). Use SS304 in contact and drip zones and coated MS frames; ask HUL for the MSDS.

**Open:** QC90 air passage size and count check.

## Pouch transfer mechanism (RTM 2A_000226)

- **Servo axes:** Ax1 pusher, Ax2 up-down, Ax5 tilt (95 deg, -5 deg below horizontal to vertical).
- **Full details:** [Transfer mechanism note](transfer-mechanism.md) (axis BOM, Ax5 geometry, mounting options, accessories, bolt check, pouch-bed friction findings).
- **Latest Ax5:** ESBF-BS-100-650-40P + EAMM-U-145 + EMMT-AS-150-L + CMMT-AS-C25, crank R 421.5 mm, motor above the cylinder, DAMS swivel flange at the kit end with the rod eye fixed, 100 mm floor clearance. No counterweight needed. All checks pass except rod side load (232 % of Festo limit), which needs a weight support near the front cap.
- **Festo EMS** takes only a constant load per move step, so use it for ratings only. Forcing the crank load gives about 9.8 s cycle against 7.2 s required.
- **Open:** email to Festo application engineering drafted, not sent.

## Conveyors

- **Vendor:** Conveline Systems Pvt. Ltd., drawings R0116MA0008 and CS226MA0001. A vendor submission deck carries comments C-01 to C-06.
- **Belt speed per SKU:** calculated from pouch length and gap, keeping pouches/min constant while the gap increases.
- **Errors found** in Apurva's speed sheet: wrong UPM for 4 L, and a likely typo in the 2 L pouch length.

## Other deliverables

- DAP (design approval presentation) and Controls DAP, rebuilt from the EPLAN architecture; CAD images swapped while keeping all annotations.
- Frame drawing FR_001626_00 reviewed: 17 gaps found, including weld symbols and height references.
- URS (electrical and safety) review: conflicts flagged between the required PL and the selected hardware, CE marking status, and preferred makes.
- MoM of the 15–16 Oct review: 66 points, in TSV for Google Sheets. Roller material and structure finish are left for HUL to confirm.

## Open items

- QC90 air passage check.
- Festo email for transfer mechanism sizing.
- Ingest Festo / Piab datasheets into external-sources/.
- HUL confirmations: roller material, structure finish, MSDS.
- Gripper BOM open points (listed above).
- FAT date conflict.

## Related

- [IRB 390 stopping distances](../../external-sources/abb-robot-stopping-distances-3hac048645-001-revAF/19_IRB_390.md)
- [ABB IRB 390 FlexPacker component page](../../components/abb-irb-390-flexpacker.md) (spec 3HAC066568-001 Rev J, load diagram)
- [CAD workflow rules](../../playbooks/cad-workflow-rules.md)
