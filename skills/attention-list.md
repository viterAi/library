# Attention List (UI-JSONL)

## Context
Lives in **Knowledge Agent** at [`skills/axioms/ui-jsonl/attention-list.md`](https://github.com/viterAi/Knowledge-Agent/blob/main/skills/axioms/ui-jsonl/attention-list.md). The agent calls `read_skill("ui-jsonl/attention-list")` (or `read_skill("axioms/ui-jsonl/attention-list")`) **in the same turn** before its **first** `attention`-typed JSONL block in a thread, or whenever it's unsure of `variant` / `tier`. Triggered when the user asks "what needs attention," "what should I do first," "queue," "inbox triage," "overdue," or "pending replies," and the answer is multiple named items each with a status/amount/action on the right side.

## Goal
Produce a triaged needs-attention list rendered by Scrinium as an `attention` block — with the right `tier` per row (`yellow` / `blue` / `orange` / `green`) and the right `variant` (`bar` / `dot` / `inset` / `left-tint` / `flag`) for the density and visual emphasis the situation calls for. The skill is also responsible for steering the agent away from emitting a plain markdown table when an attention list is the right primitive.

## Desired output
A `<<<BEGIN_UI_JSONL>>>` … `<<<END_UI_JSONL>>>` block (after one short lead sentence) containing:
- Header: `{"schema":1}`
- One line: `[{"type":"attention","variant":"…","title":"…","items":[{"label":"…","sub":"…","right":"…","tier":"…"}, …]}]`

Tiers carry urgency / semantic meaning (not decoration). Variant picked deliberately for the row count and visual weight needed.

## Prompt

````markdown
---
title: Attention list JSONL
description: Triaged needs-attention rows — type attention, variants bar/dot/inset/left-tint/flag.
---

# Attention list (`type: "attention"`)

**Schema:** **`UI.md` §5b** only — do not invent fields.

---

## When you must prefer **`attention`** over prose

Emit **`attention`** JSONL (after one short lead sentence) when **any** of these apply:

- User asks **what needs attention**, **what to do first**, **queue**, **inbox triage**, **overdue**, **pending replies**.
- You present **multiple named items** each with a **status / amount / action** on the right (not a single KPI strip).
- You would otherwise output a **markdown table** of comparable rows — **use `attention` instead** so Scrinium renders tiers and layout.

Use **`pipeline`** instead when the answer is **mostly numbers without row subtitles** (rates, totals, forecast tiles).

---

## Required discipline

1. **`read_skill("ui-jsonl/attention-list")`** or **`read_skill("axioms/ui-jsonl/attention-list")`** in the **same turn** before your **first** **`attention`** block in a thread (or when unsure of **`variant`** / **`tier`**).
2. Wrap with **`<<<BEGIN_UI_JSONL>>>`** … **`<<<END_UI_JSONL>>>`**, header **`{"schema":1}`**, then one line with **`[{"type":"attention",...}]`** (see **`UI.md`** §3).
3. Set **`tier`** per row: **`yellow`** | **`blue`** | **`orange`** | **`green`** — match urgency / semantics (not decorative noise).
4. Pick **`variant`** deliberately: **`bar`** default; **`dot`** for dense lists; **`left-tint`** for soft emphasis; **`flag`** when badge glyphs help.

---

## Minimal example shape

One array line, full width:

```text
[{"type":"attention","variant":"bar","title":"Needs attention","items":[{"label":"…","sub":"…","right":"…","tier":"yellow"}]}]
```

Never paste this skill text into the user message — only valid JSON inside delimiters.
````

## Background / reasoning

- **"Use attention instead of a markdown table."** The dominant failure was the agent producing a markdown table whenever it had row-shaped data. Tables don't render with tiers, don't show urgency, and don't fit Scrinium's design language. Naming the alternative explicitly in the skill and listing the triggering intents catches this.
- **Same-turn skill load before first `attention` block.** Without it, the agent emits a guess at the schema based on system-prompt memory, often missing `tier` or using invented fields.
- **Tier as semantic, not decorative.** "Match urgency / semantics (not decorative noise)" was added because earlier versions cycled through tiers visually (every other row yellow, etc.) — which made the colors meaningless. Explicit instruction grounds the colors in real status.
- **`attention` vs `pipeline` boundary.** Both are structured-UI row primitives. The split rule — "mostly numbers without row subtitles → pipeline; named items with status/amount on the right → attention" — disambiguates a genuinely confusable choice.

## Evaluation

- **Verified manually** — attention blocks have rendered correctly in Scrinium during agent runs.
- **No automated tests** for schema adherence or for the routing decision (attention vs pipeline vs markdown). Confidence: **medium (~65%)**.
- **What it would take to know rigorously:** a labeled set of user prompts tagged with the "correct" primitive (attention/pipeline/prose) and assertion that the agent picks the right one ≥90% of the time.

## Source

- Skill: [`skills/axioms/ui-jsonl/attention-list.md`](https://github.com/viterAi/Knowledge-Agent/blob/main/skills/axioms/ui-jsonl/attention-list.md)
- Wire format: [`UI.md`](https://github.com/viterAi/Knowledge-Agent/blob/main/UI.md) §5b
- Parent skill: [`skills/axioms/ui-jsonl/SKILL.md`](https://github.com/viterAi/Knowledge-Agent/blob/main/skills/axioms/ui-jsonl/SKILL.md)
- App: **Knowledge Agent**
- Reusability: **reusable** — the `attention` row primitive (label + sub + right + tier) is a generic triage-list pattern. Useful in any agent that surfaces "what needs your attention" lists.
