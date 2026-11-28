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
- Project number and folder (`projects/<YYYY>-<client>-<name>/`)
- Client CAD or drawing standard, if any

## Drive structure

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

## Safety

- Guard, fence and light-curtain positions in CAD are not proof of safety distances. Check them against the standards (ISO 13855 / ISO 13857) (TODO: needs source) and record them in the project risk assessment.
- A model of a safety device doesn't confirm its rating. Take PL/SIL/category values from the ingested datasheet.

## Outputs

- Library files in Drive, plus a linked `components/` page
- Released, traceable project drawings and models

## Shaped by

- [0001 — CAD library and project data storage](../decisions/0001-cad-library-and-project-data-storage.md)
- [0002 — SolidCraft for concepts, SolidWorks for final models](../decisions/0002-solidcraft-concept-solidworks-final.md)
