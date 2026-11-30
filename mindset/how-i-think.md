---
title: How I think
description: "Engineer profile the agent reads before every design answer: role, priorities, defaults, preferred vendors/standards, red flags. Fill in and keep current."
type: profile
status: draft
cluster: mindset
tags:
  - mindset
  - profile
---
# How I think

The agent reads this page first (see [AGENTS](../AGENTS.md)). Everything here is in my words. Sections marked TODO are waiting for me; the agent may *propose* additions mined from [decisions](../decisions/) and [lessons](../lessons/), but only I confirm them.

## Who I am

- Role and years of experience: TODO
- Industries / typical machines: TODO
- Disciplines I own vs. delegate: TODO

## How I trade off

Rank these for a typical project (1 = wins ties): TODO

| Priority | Rank | Notes |
| --- | --- | --- |
| Safety | | |
| Reliability / uptime | | |
| Maintainability / serviceability | | |
| Cycle time | | |
| Cost | | |
| Delivery schedule | | |
| Simplicity | | |

## My defaults

What I pick unless there is a reason not to. Break a default only with a stated reason.

| Area | Default | Why |
| --- | --- | --- |
| PLC / controller platform | TODO | |
| Safety controller / relays | TODO | |
| Robots | TODO | |
| Servo / drives | TODO | |
| Vision hardware / software | TODO | |
| Pneumatics vendor | TODO | |
| Fieldbus / network | TODO | |
| CAD / E-CAD tools | SolidWorks is the main modelling tool (final models and drawings). SolidCraft for concepts and early modelling, handed to SolidWorks via STEP. E-CAD: TODO | SolidWorks is what we build and release in; SolidCraft lets Claude model concepts directly. See [0002](../decisions/0002-solidcraft-concept-solidworks-final.md) |
| Panel standards (e.g. client spec, UL/IEC) | TODO | |
| Safety standards I design to | TODO | |

## How I approach a new project

TODO — the questions I ask first, what I sketch, what I estimate, when I involve others. This will become [a kickoff playbook](../playbooks/) once stable.

## Red flags

Things that make me push back on a design or a client requirement: TODO

## Principles

Individual principles live as their own pages in [mindset](./) (template: `principle`). List the important ones here as they are written.

- TODO

## How I want answers from the agent

- Lead with the recommendation, then the reasoning and trade-offs.
- Show the numbers (sizing, cycle time, safety margins) and where each came from.
- Flag safety implications explicitly; never hand-wave a safety function.
- Say "not in the knowledge base" when it isn't, then offer to research it.
- Grow this knowledge base as I use it, one real task at a time. Don't build big structures, agents or pages ahead of need. Propose the next small improvement when a task shows it's needed.
- TODO — adjust to taste.
