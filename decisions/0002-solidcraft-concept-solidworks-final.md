---
title: "0002 — SolidCraft for concepts, SolidWorks for final models"
description: "Concepts and early models are built in SolidCraft (Claude can drive it), handed to SolidWorks via STEP, and finished and released in SolidWorks."
type: decision
status: accepted
disciplines: [mechanical]
projects: []
supersedes: []
date: 2026-11-28
author: me
cluster: decisions
tags: [decision, cad, solidworks, solidcraft]
---

## Context

SolidWorks is our main modelling tool. Claude can build and change parametric models directly in SolidCraft through its MCP connection, which makes concept work fast. The two tools don't share a native format, so models must move from one to the other.

## Options

| Option | Pros | Cons | Cost / effort | Risk |
| --- | --- | --- | --- | --- |
| A. Concept in SolidCraft, STEP to SolidWorks, finish in SolidWorks | Fast concepts with Claude; release stays in the main tool | Feature tree and parameters don't transfer; key features may need rebuilding | Low | Rework if a concept is carried too far in SolidCraft |
| B. Everything in SolidWorks | One tool, full history | Claude can't model directly | — | Slower concepts |

## Decision

Option A. SolidCraft is for concepts and early modelling only. Anything released (drawings, DXF for cut parts, final STEP) comes from SolidWorks.

## Why (the reasoning that generalizes)

Use the fast tool to explore and the main tool to release. Keep the hand-off neutral (STEP) and hand over the design intent (parameters) alongside the geometry.

## Consequences

- SolidCraft's STEP export carries geometry only. Parameters go across as a separate list. Source: SolidCraft's export tool documentation as seen by the agent on 2026-11-28 (TODO: needs source — ingest SolidCraft export docs).
- SolidCraft exports STEP, IGES, STL, 3MF and others, but **not DXF**, so 2D/DXF output comes from SolidWorks (same source).
- SolidCraft offers two STEP writers: its own (default, keeps solid names) and `cadmpeg` (AP242 with components and colours but no solid names) (same source).
- The hand-off procedure is in [CAD workflow rules](../playbooks/cad-workflow-rules.md#concept-to-solidworks-hand-off).

## Sources

- My decision, stated in chat on 2026-11-28.
- SolidCraft export tool documentation (TODO: needs source — ingest).
