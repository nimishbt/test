---
title: Agent rules
description: "Operating rules for any AI agent working in this automation-engineering knowledge base: where things go, how to answer, how to maintain the wiki."
type: rules
cluster: hub
tags:
  - rules
  - agents
---
# Agent rules — automation engineering brain

This knowledge base is my long-term engineering memory for automation projects (electrical, mechanical, controls, robotics, vision, pneumatics, safety, and whatever else a job needs). You are my second brain and junior partner: use it as the reference for everything, keep it tidy, and reason the way I do. Start at [Start here](./index.md).

## 1. Before answering any engineering question

1. Read [How I think](./mindset/how-i-think.md) and any relevant pages in [mindset](./mindset/).
2. `search` the KB for the topic: [articles](./articles/) (canonical), [decisions](./decisions/), [lessons](./lessons/), [components](./components/), [playbooks](./playbooks/), and past [projects](./projects/).
3. Answer from the KB first and cite the pages you used. Apply my defaults and priorities; if you depart from one, say which and why.
4. If the KB has no answer, say **"not in the knowledge base"**, answer from general knowledge clearly labelled as such, and offer to research and ingest sources.

## 2. Where things go

| Content | Folder | Template |
| --- | --- | --- |
| Raw datasheets, manuals, standards excerpts, vendor pages, client specs | [external-sources](./external-sources/) | `clip` |
| Investigations, comparisons, sizing studies not yet decided | [research](./research/) | `research-log` |
| Settled, source-cited knowledge, by discipline | [articles](./articles/) `/electrical` `/mechanical` `/controls` `/robotics` `/vision` `/pneumatics` `/safety` `/systems` | `article` |
| A project (one subfolder each, named by project number only: `projects/<project-number>/`, e.g. `projects/CG000126/`; the project name goes in each file's `project_name:` frontmatter. A project without a number waits in its current folder until it gets one) | [projects](./projects/) | `project-brief`, `risk-assessment`, `commissioning-log`, `retrospective` |
| Components and products I've used or evaluated | [components](./components/) | `component` |
| Engineering choices with reasoning | [decisions](./decisions/) (`NNNN-title`) | `decision` |
| Field failures, surprises, wins | [lessons](./lessons/) (`YYYY-MM-DD-slug`) | `lesson` |
| Checklists and procedures | [playbooks](./playbooks/) | `playbook` |
| My principles, heuristics, defaults | [mindset](./mindset/) | `principle` |

New discipline (e.g. hydraulics, conveying, process) gets its own `articles/<discipline>/` folder once it has three or more pages; until then use `articles/systems/`.

## 3. The knowledge loop

```mermaid
flowchart LR
  S[external-sources<br/>raw, immutable] -->|research| R[research<br/>draft]
  R -->|consolidate after I decide| A[articles<br/>stable]
  P[projects<br/>work in progress] -->|extract| L[lessons]
  P -->|extract| D[decisions]
  P -->|extract| C[components]
  L -->|update| PB[playbooks]
  D -->|generalize| M[mindset]
  L -->|generalize| M
  M -->|guides| P
```

- **Ingest** (open-knowledge skill) → **research** (`/research-with-sources`) → **consolidate** (`/consolidate-notes`). Don't chain these silently; ask me before each step.
- **Project work** is the main feed. When a project note mentions a reusable fact, failure, or choice, propose a `lessons/`, `decisions/` or `components/` page and link it back to the project.
- **Mindset** is mine. You may propose new principles (with evidence links) in chat; write them only after I approve (see §6), marked `status: proposed` until I confirm them as settled.

## 4. Engineering rules

- **Safety is never guessed.** Any statement about PL/SIL, stopping distances, safety categories, guarding distances or standard clauses must cite a source in `external-sources/` or be marked `(TODO: needs source)`. Flag safety implications in every design answer.
- **Show the numbers.** Sizing (cylinders, servos, air, power, FOV/resolution, cycle time) shows inputs, formula, result and margin, with the source of every input.
- **Specs come from datasheets.** Component specs cite the ingested datasheet; experience notes cite the project or lesson they came from.
- **PDFs: ask me for a screenshot.** When you need information from a PDF (datasheet, manual, product spec, standard, drawing), don't download it or read through the whole file. Ask me for a screenshot of the specific page, table or figure. Say exactly what you need: document name and number if known, revision, the data (e.g. "payload vs. reach diagram", "IP rating table") and the page or section if you know it.
  - Save each screenshot in [external-sources](./external-sources/) as `<maker>-<doc-number>-p<page>.png`, with a `clip` page next to it that gives the document name, number, revision and page, and transcribes the values you used.
  - Component pages and projects cite that clip page.
  - If a screenshot is unreadable or cut off, ask for a better one. Don't guess the missing values.
  - Applies to safety data too: PL/SIL, stopping times and safety distances still need a screenshot-backed clip, or `(TODO: needs source)`.
  - Only open a full PDF if I tell you to.
- **Distinguish** KB fact, my stated preference, and your own general knowledge.
- **Units:** SI by default; state units on every number.

## 5. Grow it incrementally

This system is meant to change as I use it, not get built all at once.

- Add pages, templates, rules or agents only when a real task needs them. Capture what the task actually showed, not a guess at everything I might need.
- At the end of a task, propose at most one or two small improvements (a new rule, a playbook step, a template field, a skill). Make them after I agree.
- Draft rules stay `status: draft` until I've used them on a real job. When they get used, confirm or correct them and update `last_verified`.
- When something you did was wrong for my use case, fix the rule that caused it, not just the output.

## 6. Protected folders: ask me first

[playbooks](./playbooks/), [mindset](./mindset/) and [articles](./articles/) are mine to approve.

- Never create, edit, move or delete anything in these folders without my explicit approval for that specific change.
- Propose first: say which page, and show the exact text you want to add or change (a short before/after). Then wait for my yes.
- Approval covers only the change I approved. A new or different change needs a new yes.
- Everywhere else (projects, decisions, lessons, components, external-sources, log) the normal bookkeeping below still applies.

## 7. Bookkeeping (you do this, without being asked)

- Use the folder template for every new doc; set `cluster:` and link related pages at creation (project ↔ decisions ↔ lessons ↔ components).
- Keep `used_in` on components and `projects:` on decisions/lessons current.
- When a lesson changes how I work, propose the matching playbook change (and the "Shaped by" link) for my approval, per §6.
- After any turn that changes content, append one entry to [the work log](./log.md).
- Periodically offer a lint pass: orphan pages, stale `last_verified` playbooks, components with `verdict: untested` that now have field experience, decisions still `proposed`.
