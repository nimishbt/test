---
title: Work Log
description: Append-only audit trail of changes to this knowledge base.
---

# Work Log

Append-only audit trail. Add one dated entry per turn that creates, edits, or restructures content. The knowledge-base skill describes what to log and the entry shape.

## 2026-11-26: Scaffold automation-engineering knowledge base

- Seeded the `knowledge-base` starter pack (external-sources → research → articles, plus research/consolidate skills).
- Added domain layer: projects/, components/, decisions/, lessons/, playbooks/, mindset/ with templates (project-brief, risk-assessment, commissioning-log, retrospective, component, decision, lesson, playbook, principle).
- Added discipline folders under articles/: electrical, mechanical, controls, robotics, vision, pneumatics, safety, systems.
- Files touched: [Start here](./index.md), [Agent rules](./AGENTS.md), [CLAUDE](./CLAUDE.md), [How I think](./mindset/how-i-think.md)
- Open follow-ups: fill in How I think; backfill 2–3 past projects; write a kickoff playbook.

## 2026-11-28: CAD library and project data storage decided

- Recorded [0001 — CAD library and project data storage](./decisions/0001-cad-library-and-project-data-storage.md) (accepted): Google Drive for library and project data; STEP for 3D, DXF for 2D. Working conventions are listed as agent proposals, not yet confirmed.
- Added a "CAD files" section (Drive links, format, source/date) to the component template.
- Open follow-ups: confirm or adjust the conventions; create the Drive folder structure; ingest sources for STEP AP242, DXF and Drive version retention; set the CAD/E-CAD default in [How I think](./mindset/how-i-think.md).

## 2026-11-28: CAD workflow rules drafted

- Added [CAD workflow rules](./playbooks/cad-workflow-rules.md) (draft): Drive folder tree, add-a-library-part, project CAD and release checklists, safety notes. Linked from [decision 0001](./decisions/0001-cad-library-and-project-data-storage.md).
- Open follow-ups: confirm the rules; scope the CAD agent (tool, tasks, permissions).

## 2026-11-28: CAD tools set; incremental-growth rule

- Recorded [0002 — SolidCraft for concepts, SolidWorks for final models](./decisions/0002-solidcraft-concept-solidworks-final.md) (accepted).
- Added a "Concept to SolidWorks hand-off" checklist to [CAD workflow rules](./playbooks/cad-workflow-rules.md).
- Set the CAD default in [How I think](./mindset/how-i-think.md) and added the preference to grow the KB one task at a time.
- Added §5 "Grow it incrementally" to [Agent rules](./AGENTS.md); Bookkeeping is now §6.
- CAD agent deliberately not built yet: build it after the first real concept-to-SolidWorks job shows what it needs.

## 2026-11-28: Project "primary" added

- Created [primary — brief](./projects/2026-tbd-primary/brief.md) and [primary — IRB 360-6/1600 SolidCraft model](./projects/2026-tbd-primary/irb360-model.md) from my Google Drive records (project context file 2026-11-16, session note 2026-11-16, project code list 2026-11-10).
- Folder uses `tbd` for the client until it is known.
- Not done yet (proposed): ABB IRB 360 component page, SolidCraft delta-modelling lesson, ingest of ABB spec 3HAC079010-001 Rev F, Venturi as its own project.

## 2026-11-28: Project "primary" updated from the hub chat

- [primary — brief](./projects/2026-tbd-primary/brief.md): multi-SKU envelope (T130 = design SKU); product design implications (AI); 8-step free-first simulation plan, next step pick-zone sweep 300–900 pitas/min; SolidCraft concept → SolidWorks via per-sub-assembly modelling instructions; new open items (SKU list, robot variant, SolidWorks Simulation, SolidWorks standards); Drive folder path updated; author set.
- [IRB 360-6/1600 model](./projects/2026-tbd-primary/irb360-model.md): 2026-11-14 inspection findings and variant question added.

## 2026-11-28: primary rate unit set to picks/min

- [primary — brief](./projects/2026-tbd-primary/brief.md): throughput now defined in picks/min (1 pita per pick); stacks/min derived as picks/min ÷ 6.

## 2026-11-28: primary placeholder rate

- [primary — brief](./projects/2026-tbd-primary/brief.md): placeholder 1440 picks/min for the whole machine (240 stacks/min); confirm before use in architecture calculations.

## 2026-11-28: PDF screenshot rule

- Added to [Agent rules](./AGENTS.md) §4: for PDF information, ask me for a screenshot of the specific page/table/figure instead of downloading or reading the whole PDF. Screenshots go in `external-sources/` as `<maker>-<doc-number>-p<page>.png` with a clip page; full PDFs are opened only on my instruction.
- Updated the spec TODO in [IRB 360-6/1600 model](./projects/2026-tbd-primary/irb360-model.md) to follow it.

## 2026-11-28: ABB IRB 360 product spec ingested

- Sources ingested: [ABB 3HAC079010-001 Rev F, IRB 360 (OmniCore)](./external-sources/abb-irb360-omnicore-3hac079010-001-revF/index.md) — my Markdown conversion (8 section files incl. full spec, 20 figures), verbatim with source frontmatter added.
- Linked from [primary — brief](./projects/2026-tbd-primary/brief.md) and [IRB 360-6/1600 model](./projects/2026-tbd-primary/irb360-model.md); removed the model page's "needs source" TODO.
- Open follow-ups: re-check the model page's geometry table against the ingested spec; ABB IRB 360 component page.

## 2026-11-28: Component page ABB IRB 360 FlexPicker

- Created [ABB IRB 360 FlexPicker](./components/abb-irb-360-flexpicker.md) from spec 3HAC079010-001 Rev F: variants and working space, washdown/option compatibility, mass/environment, payload and inertia limits, motion/accuracy, cycle times, mounting loads, frame frequency (>17 Hz / >40 Hz), fastening, flange, cables, warranty, safety refs.
- Finding: WashDown/Stainless arms not available on 1/1600, 8/1130, 6/1600 — added as a risk to [primary — brief](./projects/2026-tbd-primary/brief.md).
- Open follow-ups: transcribe load-diagram L/Z limits (1/1130, 3/1130); ingest stopping distances 3HAC048645-001; confirm washdown availability with ABB.

## 2026-11-28: ABB stopping distances ingested

- Sources ingested: [ABB 3HAC048645-001 Rev AF, robot stopping distances per ISO 10218-1](./external-sources/abb-robot-stopping-distances-3hac048645-001-revAF/index.md) — all 28 text files; images only for front matter, IRB 360, 365, 390 (44 of 978).
- [ABB IRB 360 FlexPicker](./components/abb-irb-360-flexpicker.md): added Cat 0 table (all variants) and Cat 1 Wash Down values read from graphs (1/1130, 3/1130); removed the stopping-data TODO.
- [primary — brief](./projects/2026-tbd-primary/brief.md): safety risk updated with sourced stopping data.
- Open follow-ups: ISO 13855 / 13849 sources for safety distances and PL; OmniCore safety (speed supervision) option.

## 2026-11-28: Stopping-distance images for IRB 1200 added

- [3HAC048645-001 Rev AF](./external-sources/abb-robot-stopping-distances-3hac048645-001-revAF/index.md): added the 36 IRB 1200 graphs. Images now present for front matter, IRB 1200, IRB 360, IRB 365, IRB 390 (80 of 978). Other chapters carry a "not ingested yet" note; add their graphs when needed.

## 2026-11-28: Check valve added to gripper CAD

- Added blow-off check valve 0115314 on the QC90-B gripper side of all three grippers in SolidCraft; interference and clearance checked; saved as new versions (1L2L v12, 3L2/4L v6, 5L6L v12).
- Files touched: [research/hul-pouch-case-packer](./research/hul-pouch-case-packer.md)
- Open follow-ups: 0.5 mm clearance to U bracket (wrench access), blow-line fitting in valve outlet not yet modelled

## 2026-11-28: Check valve moved to opposite QC90 port

- Moved the blow-off check valve on all three grippers to the opposite QC90-B gripper-side port (-X, 175 deg) so it stays inside the pouch envelope in top view during place; re-checked clearances (0.5 mm to U bracket, 2.3 mm to QC90-A, no new interference); saved over 1L2L v12, 3L2/4L v6, 5L6L v12.
- Open follow-ups: HUL project page to be recreated under projects/ (pending user OK)

## 2026-11-28: Check valve seated on its shoulder face

- Re-mated the check valve on all three grippers using the valve's flat shoulder face (user-selected) against the QC90-B port face: valve moved 0.5 mm outward; only overlap left is the thread in the port (57 mm3); clearances unchanged. Saved 1L2L v12, 3L2/4L v6, 5L6L v12.

## 2026-11-28: Approval rule for playbooks, mindset, articles

- Added §6 "Protected folders: ask me first" to [Agent rules](./AGENTS.md): no create/edit/move/delete in playbooks/, mindset/ or articles/ without my explicit approval of the specific change. Bookkeeping is now §7; its playbook-update step and the §3 mindset line now say "propose".
- Earlier agent edits made today before this rule, pending my review: [CAD workflow rules](./playbooks/cad-workflow-rules.md) (new) and two edits to [How I think](./mindset/how-i-think.md) (CAD default, incremental-growth preference).

## 2026-11-28: Earlier protected-folder edits approved

- I approved keeping [CAD workflow rules](./playbooks/cad-workflow-rules.md) (stays `status: draft` until used on a real job, per Agent rules §5) and both edits to [How I think](./mindset/how-i-think.md).

## 2026-11-28: HUL gripper bought-out parts BOM

- Built a BOM of gripper and robot-side bought-out parts from the SolidCraft models (1L2L v12, 3L2/4L v6, 5L6L v12) as a Claude Sheet: https://claude.ai/artifact/2Lsd3nXEPXgfF6QNVfD18P
- Open follow-ups: cup maker, M8 screw length mismatch, plug/QSL overlap, check-valve outlet fitting

## 2026-11-28: HUL gripper line changed to 12 mm

- Valve-to-QC90 lines changed from 16 mm to 12 mm (max 3 m): about 0.33 bar drop at 665 Nl/min, about 5.2 bar left at the 5L/6L ejectors versus about 4.3 bar needed, and half the dead volume. Robot-side fitting list in the BOM Sheet updated (https://claude.ai/artifact/2Lsd3nXEPXgfF6QNVfD18P).

## 2026-11-28: HUL robot-side gripper lines changed to QSLV6 + 8 mm

- Vacuum valve port 2 gets QSLV6-G1/4-8 (5 equal 8 mm lines to QC90-A, 1 plugged; ~0.07 bar over 3 m); blow valve gets QS-G1/4-8 with one 8 mm line. Replaces the 12 mm line and Y-chain (which starved the last two ejectors by ~0.05-0.1 bar). 10 mm lines checked and rejected (~0.02 bar gain, bulkier). BOM Sheet robot-side tab updated.

## 2026-11-30: CAD rules from the CH9600 channel job

- Added to [CAD workflow rules](playbooks/cad-workflow-rules.md): sheet-metal nesting (check blanks fit standard sheets; at least 10 mm trim margin) and vendor drawing rules (associative-only content, labelled views, scaled to fill, flat-pattern sheet with bend table, cut-only laser DXF, vendor package contents).
- Key rule set by Nimish: nothing goes on a drawing that doesn't update from the 3D model, so drawings stay interchangeable with the manual CAD workflow.

## 2026-11-30: More drawing rules (CH2990)

- Added to [CAD workflow rules](playbooks/cad-workflow-rules.md): view labels go below the view; build views by projection from one base view (iso, detail, section from those); don't repeat title-block information in notes or labels.

## 2026-11-30: Placeholder files for empty folders

- Added a README.md placeholder to each folder that had no content (articles/ and its 8 discipline subfolders, lessons/, research/) so git keeps them and other devices sync without errors.

## 2026-11-30: CG000126 project added

- New [CG000126 brief](projects/2026-tbd-channel-2990/brief.md): CH2990 lipped channel (current), the 9600 spliced version it replaced, the beam and splice checks, the 10 mm plate comparison, nesting and material-use findings, files and open items.

## 2026-11-30: CG000126 = HUL pouch case packer; channel project renamed

- Correction: CG000126 is the HUL pouch case packer, not the channel job. Renamed the channel brief to [projects/2026-tbd-channel-2990](projects/2026-tbd-channel-2990/brief.md) and removed the project code from it.
- New [CG000126 HUL pouch case packer brief](projects/CG000126/brief.md), rebuilt from earlier chats and Claude memory (the old research/hul-pouch-case-packer page no longer exists): robot cell geometry, grippers, pneumatic circuit, line sizing, transfer mechanism sizing, conveyors, reviews and open items.

## 2026-11-30: Channel project page removed

- Deleted projects/2026-tbd-channel-2990 at Nimish's request. The rules it produced stay in [CAD workflow rules](playbooks/cad-workflow-rules.md), with the dead link removed.

## 2026-11-30: CG000126 transfer mechanism note

- New [transfer mechanism note](projects/CG000126/transfer-mechanism.md) under CG000126: final Festo axis BOM (Ax1/Ax2/Ax5, parallel kits on all three), latest Ax5 geometry (R 421.5, ESBF-BS-100-650-40P, motor above cylinder), DAMS-at-kit layout at 100 mm floor clearance with performance table, trunnion and rod-eye options studied, accessories, UCP210 flange bolt check, pouch-bed friction and 5WL/6WL texture findings, open items.
- [CG000126 brief](projects/CG000126/brief.md) transfer-mechanism section updated: replaced the uncertain R420 line with the latest Ax5 configuration and a link to the note.

## 2026-11-30: Ax5 geometry image and CG details

- Added a redrawn Ax5 geometry image (images/ax5-geometry-dams-100mm.svg) and a CG table (catalogue vs CAD mass, SolidWorks CG, side-load model CG) to the [transfer mechanism note](projects/CG000126/transfer-mechanism.md).

## 2026-11-30: Project folders named by project number

- New rule from Nimish: folders under projects/ are named by project number only; the project name goes in `project_name:` frontmatter. Updated [AGENTS](AGENTS.md) and [CAD workflow rules](playbooks/cad-workflow-rules.md).
- Moved the HUL brief to [projects/CG000126](projects/CG000126/brief.md) and added `project_name: HUL pouch case packer`.
- primary (projects/2026-tbd-primary) stays as is until it has a project number.

- 2026-12-03: Added [[projects/CG000126/pouch-grippers]] (draft) — gripper design state, payload checks, drawings, open items from Claude chat.

## 2026-12-03: Gripper error fixes and tilt checks

- [Pouch grippers note](projects/CG000126/pouch-grippers.md): added the thread-feature fixes (1L2L v11, 3L4L v4, 5L6L v8), interference results at all three lock tilts for each gripper, what can't be checked, 5L6L screw-engagement and holding figures, and updated open items (QSL-port plugs, M4×10 on 5L6L 80 ejector).

- 2026-12-03: Added [[external-sources/piab-bgi-suction-cups]] (BGI63/80, B1/B3 data). Pouch grippers: compressed-lip marker discs added -> PG-1L2L v13, PG-3L4L v7, PG-5L6L v13.

## 2026-12-04: IRB 390 product spec ingested

- Ingested ABB product specification IRB 390 FlexPacker (IRC5), 3HAC066568-001 Rev J, verbatim into [external-sources/abb-irb390-irc5-3hac066568-001-revJ](external-sources/abb-irb390-irc5-3hac066568-001-revJ/index.md): 7 section files, full spec and 27 figures (load diagrams 15/10 kg, dimensions, tool flanges, base fastening, working range). Same layout and frontmatter as the IRB 360 spec, tagged to CG000126.

## 2026-12-04: IRB 390 component page

- New [ABB IRB 390 FlexPacker](components/abb-irb-390-flexpacker.md) component page from the 3HAC066568-001 Rev J spec: variants, working range, load diagram 15/1300 read off fig_11, extra arm loads, TCP acceleration, ISO 9283, cycle times, foundation loads and fastening, options, Cat 0 stopping data. `used_in` CG000126.
- IRB 360 page: Alternatives now links to the IRB 390 page.

- [CG000126 brief](projects/CG000126/brief.md): added a link to the IRB 390 component page.

## 2026-12-04: Ingested Festo QS and distributors reference notes

- Saved the user-uploaded zip verbatim: 2 Markdown notes + 4 illustrations.
- Files touched: [external-sources/festo-qs-and-manifolds/index](./external-sources/festo-qs-and-manifolds/index.md), [festo_qs_series](./external-sources/festo-qs-and-manifolds/festo_qs_series.md), [festo_distributors_manifolds](./external-sources/festo-qs-and-manifolds/festo_distributors_manifolds.md)
- Sources ingested: [festo-qs-and-manifolds](./external-sources/festo-qs-and-manifolds/index.md)
- Open follow-ups: origin not stated, several values differ from the Festo Guide 2024/10 (QSLV6 sizes, FR-4 outlets, QSQ outlets)

## 2026-12-04: Ingested SMC One-touch Fittings catalogs

- Saved the user-uploaded zip verbatim (frontmatter added): 29 Markdown files + 261 page images, in 4 series folders: KS/KX rotary, KM manifolds, KQB2 metal, KQ2 one-touch.
- Files touched: [external-sources/smc-one-touch-fittings/README](./external-sources/smc-one-touch-fittings/README.md), [KQ2 overview](./external-sources/smc-one-touch-fittings/04_KQ2_One_Touch_Fittings/00_overview_and_index.md), [KQB2 README](./external-sources/smc-one-touch-fittings/03_KQB2_Metal_Fittings/README.md)
- Sources ingested: [smc-one-touch-fittings](./external-sources/smc-one-touch-fittings/README.md)
- Open follow-ups: SMC is an alternative vendor; CG000126 stays on Festo QS/NPQP, so no conflicts with existing decisions.

## 2026-12-04: CAD assembly and machine architecture rules

- Added an assembly and machine architecture checklist to [CAD workflow rules](./playbooks/cad-workflow-rules.md): functional assembly structure, datums and interfaces, poka yoke, part and bought-out item standardization, GMP/GDP traceability, assembly review and safety review boundaries.

## 2026-12-04: Basic structural frame checks added to CAD rules

- Added a starter structural frame assembly checklist to [CAD workflow rules](./playbooks/cad-workflow-rules.md): fabrication/function/appearance balance, design loads, strength/stiffness/stability, connection and anchorage checks, installation interfaces, and standard profiles/details.

## 2026-12-04: Unreviewed frame checklist draft removed

- Removed the structural frame assembly checklist from [CAD workflow rules](./playbooks/cad-workflow-rules.md) pending user review of the proposed wording.

## 2026-12-04: Structural frame checklist approved and added

- Added the user-reviewed starter rules for structural frame assembly to [CAD workflow rules](./playbooks/cad-workflow-rules.md): fabrication/function/appearance balance, load cases, member checks, connections, installation interfaces, and standard profiles.

## 2026-12-04: Assembly and frame rules condensed

- Replaced the detailed assembly and structural frame checklists in [CAD workflow rules](./playbooks/cad-workflow-rules.md) with the user-approved minimum versions.

## 2026-12-04: Ingested SICK GTB6-P4211 sensor data sheet

- Saved the user-uploaded zip verbatim (frontmatter added): 1 Markdown data sheet + 7 figures (product photo, dimensional drawing, adjustments, CD-066 wiring, characteristic curve, light spot size, sensing range).
- Files touched: [external-sources/sick-gtb6-p4211-1052438/index](./external-sources/sick-gtb6-p4211-1052438/index.md)
- Sources ingested: [sick-gtb6-p4211-1052438](./external-sources/sick-gtb6-p4211-1052438/index.md)
- Open follow-ups: which project uses it not stated; no components/ page yet.

## 2026-12-04: CG000126 grippers — 3L4L v8 and 5L6L v15

- Recorded the session's gripper changes, checks, payload results and open decisions in [pouch grippers](./projects/CG000126/pouch-grippers.md): 3L4L spacers removed + M4×10 screws + pouch mass fix; 5L6L 80 cup/ejector lowered 26.31 mm, plate step lowered, ejector turned 180°, flush front flanges, flat-pattern connector slot and R5 corners.
- Files touched: [projects/CG000126/pouch-grippers](./projects/CG000126/pouch-grippers.md)
- Open follow-ups: 3L4L 63 stack option A/B; port plugs; 5L6L M4×10; aluminium v16; data sheets and DXFs to regenerate.

## 2026-12-09: CG000126 grippers — heights 190/170/170, 5L6L v16 → v22

- [Pouch grippers](./projects/CG000126/pouch-grippers.md): new "Changes and checks, 9 Dec 2026" section — one hole set per ejector, plate shortened, height 170 mm, minimum flange heights with holes moved, flush flanges, centre spine slot replacing cut-outs A±/B±/C (widened to clear the rear QSL fittings), rounded corners (tab notches kept sharp), single R10.4 pivot-ear corner, three-angle interference checks. Model table and open items updated.
- [CG000126 brief](./projects/CG000126/brief.md): heights, 5L6L hole-set and cut-out lines, CAD file versions.
- Files touched: projects/CG000126/pouch-grippers.md, projects/CG000126/brief.md
- Open follow-ups: 3.2L/4L height change; 5L6L riser corners; 5L6L payload re-check, data sheet, tooldata and DXF.

## 2026-12-10: Standard title block RTM-TB-A3; CG000126 5L6L v23–v26 and new data sheets

- Added [Drawing title block](./playbooks/drawing-standard.md) (approved): one RoboTechMech title block for all drawings, with the RTM logo, a PROJECT cell holding the project code, no customer field, drawn by Nimish Bhatt. Also records: no SolidCraft drawing feature (sheets built from view DXFs), and the Z height H on every gripper data sheet.
- Linked it from [CAD workflow rules](./playbooks/cad-workflow-rules.md) (Drawings for vendors).
- [Pouch grippers](./projects/CG000126/pouch-grippers.md): new 10 Dec section (5L6L v23–v26: sharp welded corners, M5 QC90-B screws and Ø5.5 holes, vertical blow-off fittings, merged windows, symmetric gussets, payload v26), model table, drawings table and open items updated.
- Files touched: playbooks/drawing-title-block.md, playbooks/cad-workflow-rules.md, projects/CG000126/pouch-grippers.md
- Open follow-ups: part-drawing cell widths for row 4 of the title block; M5 changer screws and M8×16 12.9 flange screws on 1L2L/3L4L; 3L4L height to 170 mm; 5L6L flat DXF.

## 2026-12-10: Third-angle projection for all drawings

- [Drawing title block](./playbooks/drawing-standard.md): projection is always third angle (symbol and view arrangement, with the SolidCraft camera yaw/pitch for each view); [CAD workflow rules](./playbooks/cad-workflow-rules.md) updated to match.
- CG000126 data sheets rebuilt: end view replaced by a RIGHT view (from +X) right of the FRONT view, BOTTOM view below, third-angle symbol.
- Files touched: playbooks/drawing-title-block.md, playbooks/cad-workflow-rules.md

## 2026-12-10: Session rules merged and generalised (D1–D4, M1–M3, C1–C3)

- The 25 rules from the CG000126 gripper session were merged into 10 general rules (approved by Nimish).
- Renamed `playbooks/drawing-title-block` to [Drawing standard](./playbooks/drawing-standard.md) and rewrote it around D1 sheet standard, D2 views from the 3D model (SolidCraft camera set), D3 layout check and D4 honest content; the title-block layout is kept as reference.
- New [Machine design checks](./playbooks/machine-design-checks.md): M1 edges, holes and fasteners (welded corners sharp, vendor thread clearance holes, robot-maker fasteners); M2 fittings, routing and openings (≥ 3 mm or recorded, stiffness estimate before merging); M3 re-check at every position plus payload.
- [CAD workflow rules](./playbooks/cad-workflow-rules.md): new "CAD tool practice" section C1 target precisely, C2 repair and verify after edits, C3 versioning; Drawings for vendors now points to D1–D4 and M1–M3.
- Files touched: playbooks/drawing-standard.md, playbooks/machine-design-checks.md, playbooks/cad-workflow-rules.md

- 2026-12-10: Rules from the CG000126 gripper chat added (approved): [[playbooks/machine-design-checks]] M1–M3 additions + new M4 assembly path; [[playbooks/cad-workflow-rules]] C1–C3 additions; [[playbooks/drawing-standard]] D3/D4 additions; new draft [[playbooks/reach-analysis]]. Fixed QC90-B screw (M5×12) in [[projects/CG000126/pouch-grippers]]. Open: Z height free vs compressed lip.

## 2026-12-11: CG000126 transfer mechanism image link fixed

- [Transfer mechanism note](./projects/CG000126/transfer-mechanism.md): corrected the Ax5 geometry image path to the existing project-local SVG.

## 2026-12-16: CG000126 parallel kit assembly data added

- New source [[external-sources/festo-eamm-u-8178456/index]] (Festo EAMM-U assembly instructions 8178456, 2025-09h, with PDF).
- New draft [[projects/CG000126/parallel-kit-assembly]]: per-axis torques, belt tension, motor orientation (Ax5 top, Ax1/Ax2 side), proposed drive torque limits (AI), open items; links the Claude Doc guide and the A4 PDF.
- [[projects/CG000126/transfer-mechanism]]: architecture line now links the new note.
- Files touched: external-sources/festo-eamm-u-8178456/index.md, projects/CG000126/parallel-kit-assembly.md, projects/CG000126/transfer-mechanism.md

## 2026-12-16: CG000126 vertical reach (pouch sag, robot raise, drops)

- New draft [CG000126 vertical reach note](./projects/CG000126/robot-reach-vertical.md): IRB 390-15 working-range levels, pouch lying vs hanging lengths from photos, belt/box-rim clearance, +40 mm robot raise proposal (AI, not decided), real drop heights, ABB spacer/mounting checks, open items (incl. plate vs robot hole pattern mismatch in 1A_000426_00).
- [CG000126 brief](./projects/CG000126/brief.md): robot cell geometry links the note.
- [Reach analysis playbook](./playbooks/reach-analysis.md): new R2 rule set (hanging length, not lying, for lift and drop).
- Files touched: projects/CG000126/robot-reach-vertical.md, projects/CG000126/brief.md, playbooks/reach-analysis.md
- Open follow-ups: 1L/5L hanging photos, belt 1707 vs 1710, DXF 3L offset, mounting hole interface, gripper fit in box

## 2026-12-16: Sag test made a mandatory reach-analysis step

- [Reach analysis playbook](./playbooks/reach-analysis.md) R2: sag test of all SKUs (flange to lowest hanging point, real gripper) required before fixing robot mounting height, for all projects; flagged critical where pick/place heights are fixed. Rule approved by Nimish; shaped by [CG000126 vertical reach](./projects/CG000126/robot-reach-vertical.md).
- Files touched: playbooks/reach-analysis.md

## 2026-12-16: Sag test rule widened to all products

- [Reach analysis playbook](./playbooks/reach-analysis.md) R2 reworded per Nimish: the sag test applies to every product type, not only pouches or flexible products; use the lifted length, never resting or catalogue height.
- Files touched: playbooks/reach-analysis.md

## 2026-12-17: 2D diagram required before 3D CAD changes

- [CAD workflow rules](./playbooks/cad-workflow-rules.md) C3 updated per Nimish: always show a 2D diagram (cross-section or layout with dimensions) of the proposed change before building or modifying anything in 3D, then ask before pushing batch commands.
- Files touched: playbooks/cad-workflow-rules.md

## 2026-12-17: Folder structure rules added

- [CAD workflow rules](./playbooks/cad-workflow-rules.md): new section "Folder structure (Claude storage)" with the scheme Nimish adopted in Dec 2026 (00_Standards, 01_Library, 10_Projects/<code>_<name> with 01_CAD to 06_Docs, Released/Rev-X and Superseded, 20_Develop, 90_Archive), the G: root path, and the folder rules (save only to Claude storage, ask before creating folders, no nimishbt Drive connector). The old layout is kept below it, marked superseded, with an old-to-new name mapping. Client-input and outgoing folders are not yet placed in the new scheme (TODO).
- Files touched: playbooks/cad-workflow-rules.md

## 2026-12-17: Change traceability strategies (research)

- New research note [Change traceability strategies](./research/change-traceability-strategies.md) (status: draft): ideation on tracing design changes across electrical/pneumatic/control loops (tags, tag register, function loops, C&E matrix, generated map, GRAFCET) and interlinked moving assemblies (skeleton, interface register, motion envelopes, timing chart, driven numbers, automated recheck), plus change classes, margins, DSM, modular and standard interfaces. To move to playbooks once implemented.
- Files touched: research/change-traceability-strategies.md
