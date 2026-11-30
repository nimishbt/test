---
title: Start here
description: "Map of the automation-engineering knowledge base: architecture, daily workflows, and how to grow it into a second brain."
type: hub
cluster: hub
tags:
  - hub
  - start-here
---
# Start here

An LLM-maintained wiki for automation projects, built on the three-layer pattern (raw sources → wiki → rules) with an extra layer for *how I think*. Agents follow [Agent rules](./AGENTS.md).

## Architecture

| Layer | Folders | Who writes it |
| --- | --- | --- |
| 1. Raw sources (immutable) | [external-sources](./external-sources/) | Agent ingests; nobody edits |
| 2. Wiki — knowledge | [research](./research/) → [articles](./articles/) by discipline, [components](./components/) | Agent drafts, I approve promotion |
| 2. Wiki — experience | [projects](./projects/), [decisions](./decisions/), [lessons](./lessons/), [playbooks](./playbooks/) | Me + agent |
| 3. Judgment | [mindset](./mindset/) — start with [How I think](./mindset/how-i-think.md) | Me (agent proposes) |
| 4. Rules / schema | [AGENTS.md](./AGENTS.md), [log](./log.md) | Me |

Disciplines under [articles](./articles/): [electrical](./articles/electrical/), [mechanical](./articles/mechanical/), [controls](./articles/controls/), [robotics](./articles/robotics/), [vision](./articles/vision/), [pneumatics](./articles/pneumatics/), [safety](./articles/safety/), [systems](./articles/systems/).

## How to use it

**Day 1 — seed your judgment (highest value).** Fill in [How I think](./mindset/how-i-think.md). Then have the agent interview you: *"Interview me about how I choose between pneumatic and electric actuation, and write the principles."*

**Week 1 — backfill experience.** For 2–3 past projects: create a brief, then dump what you remember (emails, notes, punch lists) and ask *"extract lessons, decisions and components from this."* Old projects are the richest source of how you think.

**Every project:**

1. Kickoff → *"New project: <name>. Create the brief."* (template `project-brief`). Paste the client spec; the agent ingests it to `external-sources/` and fills requirements with citations.
2. Concept → *"Propose a concept using my defaults; list decisions needed."* Each choice becomes a `decisions/` record.
3. Safety → *"Start the risk assessment."* (template `risk-assessment`).
4. Build/FAT/SAT → dictate issues into the `commissioning-log`; the agent proposes `lessons/` from them.
5. Close → `retrospective`; the agent updates playbooks, components and proposes mindset changes.

**Anytime:**

- *"Ingest this datasheet / standard / manual"* → `external-sources/`.
- *"Research gripper options for 8 kg cartons"* → `research/` draft with cited sources.
- *"We decided X — consolidate"* → canonical `articles/` page.
- *"What would I do here?"* → the agent answers from mindset + decisions + lessons, citing them.
- *"Lint the wiki"* → orphans, stale playbooks, unconfirmed principles.

## Tips

- Drop PDFs of datasheets and standards you own into the KB via ingest so answers cite them, not the web.
- Keep client-confidential material in a separate project if you share this one.
- Decisions and lessons are the evidence for your mindset — write them even when they feel small.
