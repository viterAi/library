# KPI Pipeline (Data & Statistics)

## Context
Lives in **Knowledge Agent** at [`skills/axioms/data-stats/SKILL.md`](https://github.com/viterAi/Knowledge-Agent/blob/main/skills/axioms/data-stats/SKILL.md). The Wiki v2 system prompt directs the agent to `read_skill("data-stats")` or `read_skill("data-stats/kpi-jsonl")` **in the same turn** before emitting a `"pipeline"` JSONL block — so the rendering client (Scrinium) gets interactive KPI strips/sparklines instead of plain markdown tables. Triggered when the user asks for numbers, dashboards, trends, summaries, or "how to show metrics."

The skill is an **index** that points at two sub-playbooks:
- `data-stats/kpi-jsonl` — the wire format for KPI strips, variants, sparklines.
- `data-stats/stats-and-evidence` — statistical honesty: rounding, margin of error, evidence hygiene.

## Goal
Get the agent to (a) load the right sub-playbook based on user intent (presentation vs. honesty vs. both), and (b) emit valid `pipeline` JSONL blocks instead of falling back to markdown tables.

## Desired output
- Correct routing: presentation requests load `kpi-jsonl`; "is this significant?" / "don't hallucinate" requests load `stats-and-evidence`; mixed requests load both.
- When numbers ship, they come from real evidence (tools, wiki, user input) — never fabricated.
- KPI strips use only allowlisted `type` values (defined in `UI.md` §5/5a) — no invented types.
- Narrative metadata goes into proper fields (`sub`, `trend`, `explain_prompt`) — not stuffed into `value` strings.

## Prompt

````markdown
---
name: data-stats
title: Data & statistics
description: KPI pipeline JSONL, sparklines, statistical honesty, rounding, and evidence hygiene.
---

# Data & statistics

Use this skill when the user asks for **numbers**, **dashboards**, **trends**, **summaries of data**, or **how to show metrics** in chat UI.

The **Wiki v2** system prompt (**`prompts/system_wiki_v2.md`**) instructs the agent to **`read_skill("data-stats")`** or **`read_skill("data-stats/kpi-jsonl")`** in the **same turn** before emitting **`type":"pipeline"`** JSONL — so Scrinium gets interactive KPI strips instead of markdown-only tables.

Repo ships **sub-playbooks** under **`skills/axioms/data-stats/`**:

| Topic | Path for `read_skill` |
|-------|------------------------|
| **`pipeline` JSONL** (KPI strip, variants, sparklines) | `data-stats/kpi-jsonl` |
| **Evidence, rounding, stats literacy** | `data-stats/stats-and-evidence` |

Call **`read_skill`** with **`path`: `data-stats`** to see the auto-generated **sub-skills** index. **`list_skills`** only lists top-level ids — load this folder to discover internals.

Authoritative wire format: **`UI.md`** §5a **`pipeline`**. Wiki agent rules: **`prompts/system_wiki_v2.md`** (structured UI section).

---

## When to load what

| Situation | Load |
|-----------|------|
| User wants **tiles**, **pipeline**, **KPI row**, **forecast strip**, **sparkline** in Scrinium | `data-stats/kpi-jsonl` |
| User asks **is this significant**, **margin of error**, **don't hallucinate numbers**, **cite sources** | `data-stats/stats-and-evidence` |
| Both **presentation** and **honesty** matter | Read **both** sub-files |

---

## Quick pointers

- Field names and JSON shape: **`UI.md` §5a** — not repeated here.
- **Which layout (`variant`)** and sparkline habits: **`data-stats/kpi-jsonl`** (this folder).
- **Never** invent precise figures or "from the data" claims without evidence — see **`stats-and-evidence`**.

---

## Anti-patterns

- Do **not** use invented **`type`** values — only allowlisted types in **`UI.md`** (includes **`pipeline`**).
- Do **not** stuff narrative KPI meaning only into **`value`** strings when **`sub`**, **`trend`**, or **`explain_prompt`** carry it more clearly.
- Do **not** claim statistical confidence you cannot support (see **`stats-and-evidence`**).
````

## Background / reasoning

- **The skill is an index, not a wire format.** The authoritative JSON schema lives in `UI.md` §5a and is intentionally not duplicated here — duplication invites drift. The skill's job is to route the agent to the right sub-playbook based on intent.
- **"Numbers without evidence" is the headline anti-pattern.** This is the most common failure mode when an LLM is asked for KPIs: it invents plausible-looking figures. Splitting honesty (`stats-and-evidence`) from presentation (`kpi-jsonl`) makes the agent load explicit guardrails when the request smells like a confidence claim.
- **Same-turn load requirement.** "Read the skill in the same turn before emitting pipeline JSONL" closes a real failure path: the agent had memorized the rough shape of pipeline JSON from system-prompt context, started emitting it without re-loading the skill, and produced malformed blocks. Same-turn load forces a fresh check.
- **"Don't stuff narrative into `value`."** Early outputs would write `"value":"Up 12% from last quarter"` because the model wanted to convey context. That broke layout (the value cell is sized for short text). Pushing context into `sub` / `trend` / `explain_prompt` matches the UI's design assumptions.

## Evaluation

- **Verified manually** — KPI strips have been rendered in Scrinium during chat sessions.
- **No automated tests** for routing correctness (does the agent load the right sub-file for a given intent?) or for fabrication checking. Confidence: **medium (~60%)**.
- **What it would take to know rigorously:** a fixture of "ask the agent for X numbers, where X is unsupported by evidence" cases — assertion: the agent declines or asks for evidence, never invents.

## Source

- Skill: [`skills/axioms/data-stats/SKILL.md`](https://github.com/viterAi/Knowledge-Agent/blob/main/skills/axioms/data-stats/SKILL.md)
- Sub-playbooks: `skills/axioms/data-stats/kpi-jsonl`, `skills/axioms/data-stats/stats-and-evidence`
- Wire format: [`UI.md`](https://github.com/viterAi/Knowledge-Agent/blob/main/UI.md) §5a
- System prompt that loads it: [`prompts/system_wiki_v2.md`](https://github.com/viterAi/Knowledge-Agent/blob/main/prompts/system_wiki_v2.md)
- App: **Knowledge Agent**
- Reusability: **reusable** — the index pattern (skill = router, sub-skills = playbooks, wire format = separate canonical doc) generalizes to any structured-UI domain. Specific KPI vocabulary is generic too.
