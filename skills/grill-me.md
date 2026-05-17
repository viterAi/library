# Grill Me (Plan / Decision Stress-Tester)

## Context
Lives in **Knowledge Agent** at [`skills/grill-me.md`](https://github.com/viterAi/Knowledge-Agent/blob/main/skills/grill-me.md). A general-purpose skill — **not** tied to UI-JSONL or any particular domain. Invoked when the user says "grill me," asks for assumptions to be surfaced, or shares a plan/decision and wants it stress-tested before committing. Domain-agnostic by design: works for trips, projects, emails, purchases, launches, conversations, or software changes.

## Goal
Run exactly **four rounds** of one focused question each, in a fixed order (Outcome & Scope → Constraints & Fit → Design & Failure Modes → Other), with a **recommended answer** attached to every question so the user can accept, reject, or modify rather than starting from a blank cursor. End with a concrete summary: decisions made, open risks, recommended next action.

## Desired output

Per round, the assistant emits:

```markdown
Decision assumed so far: <one sentence, if useful>

Question: <one focused question>

Recommended answer: <specific recommended answer>

Why: <one short reason>
```

After round 4: a summary of decisions made, open risks, and a single concrete next action (a booking, a message, a milestone, a file to touch).

## Prompt

````markdown
---
name: grill-me
description: >-
  Stress-tests any plan or decision with four rounds (3 themed + 1 "other"), one
  question per turn, each with a recommended answer. Use for trips, projects,
  emails, products, or engineering work—whenever the user wants assumptions
  surfaced or says "grill me".
---

# Grill me

## What this is for

Use this for **any** plan where stakes and tradeoffs matter: a **trip**, **project**, **email**, **purchase**, **launch**, **conversation**, or **software change**. The goal is a shared, explicit picture—not only documentation or wiki work.

## Operating mode

- **One main question per assistant turn** (no question batches).
- After each user answer, briefly state the **decision now assumed**, then continue.
- **Use evidence before asking** when it is available: for engineering work, read **`src/`**, **`prompts/`**, **`skills/`**, config, and `README.md` instead of asking the user to repeat what the repo already says. For other domains, use whatever the user provided (notes, links, dates, constraints); do not invent people, numbers, or commitments.

## Question sequence (exactly four rounds)

Ask **only these four**, in order. Skip a branch only if the user or evidence already resolved it; if skipped, take the next unresolved item under the **same** round's theme.

| Round | Theme |
|-------|--------|
| **1** | **Outcome & scope** — What "done" means, who it is for, and what is **in** vs **out** (or explicitly deferred). |
| **2** | **Constraints & fit** — Time, money, people, tools, policy, energy, dependencies—whatever actually bounds the plan. *In this repo:* also env, auth, Supabase, Composio, `AGENT_READ_ONLY`, models, and safety. |
| **3** | **Design & failure modes** — The concrete approach, edge cases, what could go wrong, and how you would notice or recover. |
| **4** | **Other** — One catch-all: *What else matters that we have not covered—risks, stakeholders, or hidden dependencies?* |

## In this repository (optional layer)

When the plan touches the **Knowledge Agent** app, fold in: per-org **Supabase** wiki (`wiki/...`), **OpenRouter**, optional **Composio** tools, **FastAPI** (`main.py`, `src/web_app.py`), prompts in **`prompts/*.md`**, tools under **`src/tools/`**, and playbooks in **`skills/*.md`**. Prefer **merge** the domain table above with this layer—do not treat "grill me" as code-only by default.

## Question format

For each round:

```markdown
Decision assumed so far: <one sentence, if useful>

Question: <one focused question>

Recommended answer: <specific recommended answer>

Why: <one short reason>
```

## Stopping condition

After **round 4**, summarize **decisions made**, **open risks**, and **recommended next action** (concrete: e.g. first booking, message, milestone, or file to touch). Do not add a fifth round unless the user explicitly asks to continue.
````

## Background / reasoning

- **Recommended answer attached to every question.** A bare question puts the cognitive load entirely on the user. A recommended answer gives them something to react to — accept, reject, or counter — which is faster and surfaces disagreement more sharply.
- **One question per turn, not batches.** Batched questions get partial answers; partial answers cascade into half-resolved decisions. Sequential one-at-a-time forces the user to engage with each before moving on.
- **Exactly four rounds, fixed order.** The boundary is intentional: it makes the skill predictable, prevents the assistant from drifting into open-ended exploration, and produces a useful artifact every time. Round 4 ("Other") catches what the structure missed without requiring more rounds.
- **"Use evidence before asking."** When the plan is engineering work, the assistant should grep the repo before asking the user to restate what the code already says. This is a respect-the-user-'s-time principle that mirrors broader project-wide guidance.
- **"Do not invent people, numbers, or commitments."** General anti-hallucination — particularly important when the questions involve names, dates, or amounts the user hasn't supplied.

## Evaluation

- **Verified through use** — the skill has been run on real plans (engineering and non-engineering) and produces the intended four-round structure.
- **No automated tests.** Confidence: **high (~80%)** because the structure is fully constrained by the prompt and the failure mode (skipping rounds, batching questions, recommending nothing) is easy to spot.
- **What it would take to know rigorously:** scripted runs against canned plans, asserting (a) four-round structure, (b) recommended-answer present every round, (c) summary block at end.

## Source

- Skill: [`skills/grill-me.md`](https://github.com/viterAi/Knowledge-Agent/blob/main/skills/grill-me.md)
- App: **Knowledge Agent** (but skill is domain-agnostic)
- Reusability: **reusable** — directly portable. The "optional repo layer" near the end of the prompt is the only Knowledge-Agent-specific section; everything else (the four rounds, the question format, the recommended-answer requirement) is generic. Lift it out by dropping that section or swapping it for the new project's relevant resources.
