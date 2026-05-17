# UI-JSONL (Scrinium JSONL Patterns)

## Context
Lives in **Knowledge Agent** at [`skills/axioms/ui-jsonl/SKILL.md`](https://github.com/viterAi/Knowledge-Agent/blob/main/skills/axioms/ui-jsonl/SKILL.md). This is the **top-level index** for the structured-UI ("UI-JSONL") family of skills — `read_skill("ui-jsonl")` returns a routing map that tells the agent which more specific skill to load next based on the user's intent. Loaded before the agent emits any structured UI block it doesn't use often.

## Goal
Route the agent to the correct sub-skill so it emits the right `type` of structured UI block — `pipeline` for KPIs, `attention` for triage lists, `input`/`textarea`/`button` for editable forms — rather than producing a markdown-only response when the rendering client (Scrinium) supports richer primitives.

## Desired output
A loaded sub-skill (one of: `data-stats`, `data-stats/kpi-jsonl`, `ui-jsonl/attention-list`, `emails`) appropriate to the user's intent, followed by a correctly-shaped JSONL block in the agent's next turn.

## Prompt

````markdown
---
name: ui-jsonl
title: Scrinium JSONL patterns
description: When to emit pipeline vs attention vs forms — load before structured UI you rarely use.
---

# Scrinium JSONL patterns

**Wire schemas live only in `UI.md`** (§5 palette, §5a **`pipeline`**, §5b **`attention`**). This folder is **when-to-use** guidance so replies include JSONL instead of markdown-only tables.

---

## Quick routing

| User intent | Prefer `type` | Load |
|-------------|---------------|------|
| KPIs, counts, FX rows, sparklines | **`pipeline`** | **`data-stats`** / **`data-stats/kpi-jsonl`** |
| Triaged queue, "what needs attention", deals with urgency lanes | **`attention`** | **`ui-jsonl/attention-list`** (this folder) |
| Editable drafts, email, forms | **`input`** / **`textarea`** / **`button`** | **`emails`** if mail-shaped |

---

## Sub-playbooks

| Path for `read_skill` | Topic |
|----------------------|--------|
| **`ui-jsonl/attention-list`** | **`attention`** block — **`items`**, **`tier`**, **`variant`** |

Top-level **`read_skill("ui-jsonl")`** resolves to **`axioms/ui-jsonl`** (same as **`emails`** / **`data-stats`** aliases).
````

## Background / reasoning

- **"Wire schemas live only in `UI.md`."** Schema duplication across multiple skill files caused drift — fields would be added in `UI.md` but not propagated. The discipline is: skills describe *when and why* to use a primitive; `UI.md` is the single source of truth for *shape*.
- **Index/routing pattern.** Rather than one giant UI-JSONL skill, the substrate is a routing skill that points at smaller, focused sub-skills. This keeps each loaded skill compact (tokens matter) and lets the agent load only what it needs.
- **"Markdown-only tables" as the failure mode named explicitly.** When the agent falls back to markdown tables, Scrinium can't apply tiers, sparklines, inline buttons, or interactive elements. Naming the failure makes it easier for the agent to recognize when it's about to fall into it.

## Evaluation

- **Verified manually** — the agent has correctly routed to sub-skills during real chat sessions.
- **No automated routing tests.** Confidence: **medium (~65%)**.
- **What it would take to know rigorously:** a labeled set of intents → expected sub-skill loads, asserted via tool-call inspection.

## Source

- Skill: [`skills/axioms/ui-jsonl/SKILL.md`](https://github.com/viterAi/Knowledge-Agent/blob/main/skills/axioms/ui-jsonl/SKILL.md)
- Wire format: [`UI.md`](https://github.com/viterAi/Knowledge-Agent/blob/main/UI.md)
- Sub-skills: [`attention-list.md`](./attention-list.md), [`kpi-pipeline.md`](./kpi-pipeline.md), [`email-drafting.md`](./email-drafting.md)
- App: **Knowledge Agent**
- Reusability: **reusable** — the routing-skill pattern (top-level index → focused sub-skills, with shape canonicalized in a separate file) is generic to any agent that supports structured UI output.
