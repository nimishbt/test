---
title: "0001 — CAD library and project data storage"
description: "Google Drive holds both the 2D/3D component library and project data; the library uses STEP (3D) and DXF (2D)."
type: decision
status: accepted
disciplines: [mechanical, electrical, systems]
projects: []
supersedes: []
date: 2026-11-28
author: me
cluster: decisions
tags: [decision, cad, data-management, google-drive]
---

## Context

I need a reusable library of 2D/3D component models for automation projects, plus somewhere to keep project data (drawings, models, deliverables). This knowledge base is a git-backed markdown repo, so large binary CAD files don't belong in it. My CAD/E-CAD tool default is not yet set in [How I think](../mindset/how-i-think.md).

## Options

| Option | Pros | Cons | Cost / effort | Risk |
| --- | --- | --- | --- | --- |
| A. Google Drive for library and project data | Already in use, easy to share with clients/suppliers, accessible anywhere, has version history | No PDM: no check-in/out, release states or where-used; native CAD assemblies with cross-file references can break or slow down in streaming mode | Low | Revision confusion without a folder convention |
| B. CAD files inside this KB (git) | Lives next to the knowledge | Large binaries bloat git history quickly | Low at first, grows | Repo becomes slow and heavy |
| C. A dedicated PDM/vault (CAD-vendor) | Proper revision and release control | Licence cost, admin overhead, tied to one CAD tool | Medium–high | Lock-in |

Pros and cons are general knowledge (agent), not yet backed by sources in this KB.

## Decision

- **Option A.** Google Drive holds both the **component library** and **project data**, as separate top-level areas.
- Library formats: **STEP** for 3D and **DXF** for 2D.
- This KB holds the *knowledge* about components (specs, field experience, verdicts) and links to the Drive files. It does not hold the CAD binaries.

### Working conventions (proposed by the agent, not yet confirmed)

- Ask for STEP **AP242** where offered (keeps colours and assembly structure). Fall back to AP214.
- DXF: draw 1:1 in mm, save in one fixed version (e.g. R2013 ASCII), and give the units in the filename or notes.
- Keep a **PDF** next to each DXF/drawing so people have a readable reference copy.
- File naming: `<maker>_<partnumber>_<rev>.<ext>`. Record the source URL and download date.
- Heavy models (robots, valve terminals) get both full and simplified versions.
- Electrical parts: add the E-CAD vendor package (e.g. EPLAN EDZ) next to the STEP once the E-CAD tool is chosen.
- Project folders: `WIP/`, `Released/Rev-X/` (PDF + STEP), `Superseded/`. Mark released revisions "Keep forever" in Drive.

## Why (the reasoning that generalizes)

Keep knowledge in text and large binaries in file storage, and link the two. Use neutral formats (STEP, DXF, PDF) for anything that must outlive a CAD tool or go to a supplier or client.

## Consequences

- The day-to-day procedure lives in [CAD workflow rules](../playbooks/cad-workflow-rules.md).

- Component pages link to their Drive CAD files in a "CAD files" section (added to the [component](../components/) template).
- Revision control is by folder convention and discipline only. Revisit this decision (option C) if team size or client requirements need formal PDM.
- Native CAD work files with many references should be worked on locally (mirrored), not streamed.
- Drive version history keeps old versions only for a limited time unless marked "Keep forever" (TODO: needs source — confirm current Google Drive retention rules).

## Sources

- My decision, stated in chat on 2026-11-28.
- Format pros and cons: agent general knowledge (TODO: needs source — ingest an ISO 10303-242 overview and a DXF reference).
