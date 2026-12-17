---
title: CAD workflow rules
description: "How CAD data is fetched, named, filed, modelled, reviewed and released, for both the Drive component library and project folders. Tool-agnostic until the CAD default is set."
type: playbook
phase: detailed-design
disciplines: [mechanical, electrical, systems]
status: draft
last_verified: 2026-11-28
owner: me
cluster: playbooks
tags: [playbook, cad, data-management, google-drive]
---

# CAD workflow rules

> **Draft.** These rules come from [decision 0001](../decisions/0001-cad-library-and-project-data-storage.md). The agent wrote the details and they are not yet confirmed. Tools: SolidCraft for concepts, SolidWorks for final models and release ([decision 0002](../decisions/0002-solidcraft-concept-solidworks-final.md)). E-CAD is still TODO in [How I think](../mindset/how-i-think.md); rules that depend on it are marked *(tool TBD)*. These rules are refined as they get used (see AGENTS §5).

## When to use

- Adding a purchased part to the component library
- Starting the CAD work on a new project
- Releasing or revising a drawing or model
- Sending CAD to, or receiving it from, a client or supplier

## Inputs

- Manufacturer part number (full order code, not the family)
- Project number and folder (`projects/<project-number>/`)
- Client CAD or drawing standard, if any

## Assembly and machine architecture

1. Define machine function, interfaces, constraints, and coordinate system.
2. Structure the top-level assembly by function; use clear datums and interfaces.
3. Check assembly, access, adjustment, maintenance, and collision clearance.
4. Use poka yoke and standardize parts and bought-out items where requirements allow.
5. Keep models and release records traceable; flag safety questions for review.

## Structural frame assembly

1. Balance function, fabrication, appearance, and maintenance.
2. Record supported equipment, loads, and assumptions.
3. Check load path, member strength, stiffness, stability, joints, and anchoring.
4. Confirm leveling, installation datums, and alignment with machine modules.
5. Prefer standard profiles and make fabrication details clear.

## Folder structure (Claude storage)

Adopted by Nimish, Dec 2026. Replaces the earlier `CAD-Library/` + `Projects/<YYYY>-<client>-<name>/` layout (kept below for reference until the checklists are reworded).

**Root ("Claude storage"):** `G:\.shortcut-targets-by-id\1h0BzXrjFqtU6oKT5K3iEIYASNFCPt8tG\Nimish Bhatt\Claude` on Nimish's PC, synced to Google Drive (previously `G:\My Drive\Claude`).

```text
Claude/
  00_Standards/                  title blocks, templates, company standards
  01_Library/                    vendor CAD
    <category>/<maker>/          e.g. pneumatics/festo/
      <maker>_<partnumber>_<rev>.step / .dxf / .pdf
      <maker>_<partnumber>_<rev>_simplified.step   (heavy models only)
  10_Projects/
    <code>_<name>/               e.g. CG000126_HUL-pouch-case-packer/
      01_CAD/                    working models, sub-folders by assembly (e.g. grippers/)
      02_Drawings/
      03_Calcs/
      04_Vendor/
      05_Images/
      06_Docs/
      Released/Rev-X/            frozen release sets
      Superseded/
  20_Develop/                    R&D, e.g. Venturi
  90_Archive/
```

### Folder rules

- [ ] Save every file to Claude storage on G: (Drive-synced). Never save work in local or temp folders (e.g. SolidCraft recovery/temp). Ask for folder access when it is needed.
- [ ] Before creating files, ask Nimish to create the folder and name it. Don't create Drive folders without his say-so.
- [ ] Project folders are named `<project code>_<short-name>`, using the project code from the title block (e.g. CG000126).
- [ ] Don't use the connected Google Drive account (nimishbt gmail) unless Nimish says so; work through the G: folder.

### Old folder names used in the checklists below

| Old | New |
| --- | --- |
| `CAD-Library/` | `01_Library/` |
| `02-WIP/` (incl. `02-WIP/concept/`) | `01_CAD/` |
| `03-Released/Rev-X/` | `Released/Rev-X/` |
| `04-Superseded/` | `Superseded/` |
| `01-Input/` (client data as received) | TODO: not yet placed in the new scheme |
| `05-Outgoing/` (what was sent, to whom, when) | TODO: not yet placed in the new scheme |

## Old Drive structure (superseded Dec 2026)

```text
CAD-Library/
  <category>/<maker>/            e.g. pneumatics/festo/
    <maker>_<partnumber>_<rev>.step
    <maker>_<partnumber>_<rev>.dxf
    <maker>_<partnumber>_<rev>.pdf
    <maker>_<partnumber>_<rev>_simplified.step   (heavy models only)
Projects/
  <YYYY>-<client>-<name>/
    01-Input/        client specs and models as received (never edited)
    02-WIP/          working native CAD
    03-Released/Rev-A/   PDF + STEP (+ DXF for cut parts), frozen
    04-Superseded/
    05-Outgoing/     what was sent, to whom and when
```

Categories follow the `category:` list in the [component template](../components/).

## Checklist: add a library part

- [ ] Search the library and `components/` first. Don't duplicate.
- [ ] Download from the maker or its official portal, using the exact order code.
- [ ] STEP: AP242 if offered, else AP214. DXF: 1:1, mm. PDF datasheet or drawing.
- [ ] Open the STEP and check units, size against the datasheet (2–3 key dimensions) and the origin/orientation.
- [ ] Rename to `<maker>_<partnumber>_<rev>`. Note the source URL and download date.
- [ ] Heavy model (robot, valve terminal, drive): also save a simplified envelope.
- [ ] Create or update the `components/` page and fill in the CAD files table with Drive links.
- [ ] Electrical part: add the E-CAD package too *(tool TBD)*.

## Checklist: project CAD

- [ ] Create the project folder tree above at kickoff.
- [ ] Client data goes to `01-Input/` untouched. Work on copies.
- [ ] Use library parts by reference. Don't change library files inside a project.
- [ ] Work on native assemblies locally (mirrored), not streamed from Drive.
- [ ] Fixed coordinate system: machine origin and Z up, agreed at kickoff and noted in the project brief.
- [ ] Part numbering and file naming per project *(scheme TBD)*.

## Concept to SolidWorks hand-off

From [decision 0002](../decisions/0002-solidcraft-concept-solidworks-final.md). Agent-proposed and not yet used on a real job.

- [ ] In SolidCraft: name every feature and drive key sizes from named parameters (stroke, pitch, plate thickness, hole pattern).
- [ ] Keep concepts at concept level: envelopes, interfaces, key holes. Don't add detail you'll redo in SolidWorks.
- [ ] Save the native SolidCraft file to `02-WIP/concept/`.
- [ ] Export STEP to `02-WIP/concept/`: `<project>_<part>_concept_v<N>.step`. Use the `cadmpeg` writer (AP242, keeps components and colours) for assemblies, and the default writer when solid names matter.
- [ ] Next to it, write `<project>_<part>_concept_v<N>_params.md`: parameter names, values and units, plus design-intent notes (what is fixed, what will change, which faces mate to what).
- [ ] In SolidWorks: import the STEP and check units and bounding box against the parameter list.
- [ ] Decide per part:
  - **Reference only:** use the imported body as a layout or envelope and model the real part fresh.
  - **Rebuild:** remodel with proper features using the parameter list (best for parts that will change).
  - **Keep as imported:** fine for fixed simple parts. Feature recognition (FeatureWorks) may help if your licence has it (general knowledge, unverified).
- [ ] From here on SolidWorks is the master. Don't edit the concept in SolidCraft again; if the concept changes, start a new version.
- [ ] Drawings, DXF for cut parts and released STEP come from SolidWorks only.

## Checklist: release and revise

- [ ] Check before release: title block complete, revision letter, scale, units, tolerances, material and finish, no broken references.
- [ ] Export PDF + STEP (+ DXF for laser/waterjet/punched parts) to `03-Released/Rev-X/`.
- [ ] Mark the released files "Keep forever" in Drive.
- [ ] Move the previous revision to `04-Superseded/`.
- [ ] Record the change (what, why, who asked) in the project notes.
- [ ] Anything sent out is copied to `05-Outgoing/` with date and recipient.

## Sheet metal: blank size and nesting

From a sheet-metal channel job (2026-11-30). Approved by Nimish.

- [ ] Before you fix flange sizes, check that the developed blank nests on a standard sheet (1500 × 3000 or 1250 × 2500). Count how many blanks fit across the sheet. Trimming a flange a little can halve the sheet count: on CH9600, cutting the lip from 25 to 23 mm put two blanks on one 1500-wide sheet.
- [ ] Keep at least 10 mm of trim margin per sheet across the nest. Less than that (2.15 mm on CH9600 before the change) only works with a common-line cut and perfectly square sheet edges.

## Drawings for vendors

All drawings follow the [Drawing standard](drawing-standard.md) (D1–D4): title block RTM-TB-A3 with the RTM logo and the project code, no customer field, third-angle projection, views exported from the 3D model rather than made with SolidCraft's drawing feature (2026-12-10). Design checks before drawing: [Machine design checks](machine-design-checks.md) (M1–M3).

Approved by Nimish (2026-11-30).

- [ ] **Everything on a drawing must update from the 3D model.** Manual edits and model changes happen all the time, and everyone assumes the drawing follows the model. Leave out any dimension, leader, table or note that won't update with the CAD. That includes dimensions drawn on a sheet sketch and bend tables or hole positions typed in as fixed text. If the CAD tool can't make an item associative, leave it off the drawing and carry it in the DXF or the model instead.
- [ ] Label every view with its name and scale, for example "FRONT VIEW (SCALE 1:7)". Every label goes **below** its view, never above. Use the CAD tool's own view labels (they update with the view) and move them below; type a label only where the tool gives the view none.
- [ ] Build views by projection: place one base view, then project the other orthographic views from it and make isometric, detail and section views from those. Projected views stay aligned and related, which gives the drawing context.
- [ ] Don't repeat information: anything the title block already shows (material, mass, scale, drawn-by, date, revision) stays out of the notes and view labels.
- [ ] Scale and place views to fill the sheet. Keep dimensions and notes clear of the views, the title block and each other. Render the sheet and check it before delivery.
- [ ] Give each sheet-metal part its own flat-pattern sheet: bend lines, a label on each bend (number, angle, direction, radius, centreline position) and a bend table with the bend sequence and flange heights. All of it must be associative, per the first rule above.
- [ ] The laser shop gets a separate DXF with cut geometry only: no text, bend lines or sheet border, all parts nested on standard sheets.
- [ ] The vendor package is a drawing PDF, a DXF per part, nested-sheet DXFs and the cut-only laser DXF.

## CAD tool practice

Approved by Nimish (2026-12-10). Learned in SolidCraft; applies to most CAD tools.

### C1 – Target precisely

- [ ] Name the document or tab explicitly whenever more than one is open. The "active" tab is not always the one you think.
- [ ] Before working on a model, check for newer versions in the folder and for changes made in other chats.
- [ ] Move parts in world coordinates, about a defined axis and origin (local-space moves went wrong).
- [ ] A component placed more than once moves once per placement. Move the placements (occurrences), not the shared part.

### C2 – After edits, repair and verify

- [ ] Re-pick features that lose their references after an edit (SolidCraft threads lose their faces after every plate or flat-cut edit). Record the pick points so the re-pick is repeatable.
- [ ] When exact tangency fails in a cut, let the arc overshoot its tangency slightly.
- [ ] Run clearance checks against a named list of parts (SolidCraft `inspect.clearance` with `against`); `bodies` alone only checks those bodies against each other.
- [ ] Cuts through a sheet-metal bend go in the flat pattern (between unfold and refold), so they also appear in the laser flat.
- [ ] A model rebuilds with zero feature errors before it is saved as a release version.
- [ ] Expected interferences are screws in threads, fittings in ports and parts nested inside vendor models. Investigate anything else.

### C3 – Versioning

- [ ] Save each change as a new version (`_v23`, `_v24` …) and never overwrite.
- [ ] Always show a 2D diagram (cross-section or layout with dimensions) of the proposed change before building or modifying anything in 3D, then ask before pushing batch commands.
- [ ] Every output file carries its revision in its name (data sheets, RAPID .mod files, DXFs); never overwrite an older one.
- [ ] Re-export a part's flat DXF after any change to its outline or slots.
- [ ] Save only to the project folder in Claude storage on G:, never to local or temp folders.

## Safety

- Guard, fence and light-curtain positions in CAD are not proof of safety distances. Check them against the standards (ISO 13855 / ISO 13857) (TODO: needs source) and record them in the project risk assessment.
- A model of a safety device doesn't confirm its rating. Take PL/SIL/category values from the ingested datasheet.

## Outputs

- Library files in Drive, plus a linked `components/` page
- Released, traceable project drawings and models

## Shaped by

- [0001 — CAD library and project data storage](../decisions/0001-cad-library-and-project-data-storage.md)
- [0002 — SolidCraft for concepts, SolidWorks for final models](../decisions/0002-solidcraft-concept-solidworks-final.md)
