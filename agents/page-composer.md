# Page Composer (Vita)

## Purpose
The AI dashboard-generation core in Vita: takes a data source (rows + schema fields) and produces a multi-page interactive dashboard. Operates as a **two-stage pipeline**, not an agent loop — there are no tool calls, just structured LLM calls validated by Zod.

1. **Stage 1 — `planPages(source, rows)`**: AI proposes 1–4 page plans (id + title + description). Schema-validated.
2. **Stage 2 — `fillPageComponents(page, source, rows, catalogPrompt, maxAttempts)`**: AI fills each page with **abstract ViewSpec nodes** (renderer-agnostic semantic nodes like `metric_summary`, `ranked_list`, `breakdown`, `trend`, `timeline`). The **spec-mapper** then translates these to concrete catalog components (`kpi_row`, `data_table`, `chart_bar`, etc.). On failure, retries up to 20 times with structured feedback from the previous attempt.

When the user **steers** (asks to amend an existing page), the same `fillPageComponents` function runs in a different mode — it skips the abstract-node path and asks the AI to amend the existing catalog components directly.

## Skills and tools it draws on
- **No skills, no tools.** This is a procedural pipeline that calls OpenRouter directly (`callOpenRouter` helper inside the file).
- **Schemas it leans on:**
  - [`lib/types/spec.ts`](https://github.com/viterAi/vita/blob/main/lib/types/spec.ts) — `SpecNode` (abstract semantic nodes).
  - [`lib/layout/component-catalog.ts`](https://github.com/viterAi/vita/blob/main/lib/layout/component-catalog.ts) — `isCatalogComponent`, `sanitizeComponentProps`.
  - [`lib/view/spec-mapper.ts`](https://github.com/viterAi/vita/blob/main/lib/view/spec-mapper.ts) — `mapAllNodes` translates abstract nodes → catalog components.
- **Other agents:** invoked by [`steer-classifier.md`](./steer-classifier.md) when the user steers, and by Vita's initial-view-build flow (see Workflows: [`canvas-generation`](../workflows/canvas-generation.md)).

## How it decides what to do

**Hard-coded procedural pipeline. No LLM-driven control flow inside the composer itself.**

| Stage | What runs | Failure handling |
|-------|-----------|------------------|
| 1. Plan | `planPages` — single LLM call → Zod-validate against `aiPagePlanSchema` (`{pages: [{id, title, description}]}`). | Invalid → return `null`. Caller decides. |
| 2. Fill (initial) | `fillPageComponents` (no `steerInstruction`) — LLM call → Zod-validate against `abstractNodesSchema` (`{nodes: [{node_type, id, ...}]}`) → `mapAllNodes()` → drop unknown component_ids → `sanitizeComponentProps()` strips unsupported props. | If unknown component_ids remain after mapping, retry with `feedback` describing the violation. Up to `maxAttempts` (typically 20). |
| 2. Fill (steer) | `fillPageComponents` (with `steerInstruction`) — LLM amends existing catalog components directly. Same Zod + sanitize + retry loop. | Same. |

**Loop termination:**
- Success → return `{components, status: {state: "ready", attempts_used, ...}}`
- All attempts exhausted → return `{components: [], status: {state: "invalid", last_error, ...}}`

Code: [`vita/lib/ai/page-composer.ts`](https://github.com/viterAi/vita/blob/main/lib/ai/page-composer.ts) (449 lines).

## Where it's invoked from
- **Initial view build:** the source-view generation flow (after a source is connected and ingested). ⚠️ *Exact route path to verify — likely `app/api/sources/[sourceId]/generate/route.ts` or similar.*
- **Steer amendments:** [`vita/app/api/sources/[sourceId]/steer/route.ts`](https://github.com/viterAi/vita/blob/main/app/api/sources/%5BsourceId%5D/steer/route.ts) — calls `fillPageComponents` with `steerInstruction` set.
- **Trigger:** user connects a source, or user submits a steer message that classifies as `"spec"`.

## Prompt / definition

### Stage 1 — `planPages` prompt

```
You are designing a multi-page dashboard for the given source data.
Plan which pages to create. Return JSON only.
Shape: {"pages":[{"id":"...","title":"...","description":"What this page shows and why"}]}
Rules:
- id must be snake_case
- 1 to 4 pages only
- description should explain the business purpose of the page
- do NOT include components yet, just the plan
[GitHub-only:]
- This is a GitHub repo feed: plan pages around pushes, PRs, issues, and releases
- NEVER plan pages about ingest jobs, schema_version, agent_goal, or internal pipeline metadata

Source name: {name}
Source channel: {channel}
Schema fields: {fields}
Sample rows: {first 20 rows}
```

System message: *"You are a strict JSON generator. Output valid JSON only."*

### Stage 2 — `fillPageComponents` (initial) prompt

Asks for **abstract ViewSpec nodes**, not catalog components. Available node types:
- `metric_summary` — key numbers (maps to kpi_row / metric_card).
- `ranked_list` — sorted tabular (maps to data_table / attention_list / entity_cards).
- `breakdown` — total split across categories (chart_donut / chart_bar).
- `trend` — value over time (chart_line / activity_feed).
- `timeline` — tasks/milestones with start+end dates (chart_gantt).
- `text_summary` — narrative prose (text_block).
- `filter_controls` — filtering dimensions (filter_bar).
- `action_panel` — view-level action buttons (action_panel).

**Critical rules** (verbatim from prompt):
1. *"Every field reference (key, group_by, x_field, y_field, rank_by, title_field, end_field, start_field, status_field, row_key) MUST be an exact name from Schema fields. NEVER invent field names."*
2. *"For text_summary: write real prose synthesised from the sample rows — include specific names, numbers, and facts from the data. Do not leave content blank."*
3. *"Use only the node_types listed below. Do not invent new ones."*

Conditional rules:
- If `hasRows`: ranked_list / breakdown / trend / timeline are all appropriate when schema supports them.
- If no rows: prefer metric_summary / text_summary / filter_controls / action_panel.
- If `isGithub`: prefer ranked_list/timeline on event_type / title / actor / ref / occurred_at / summary / highlights. Use text_summary for narrative; do NOT build tables of internal pipeline metadata.

Includes `ABSTRACT_NODE_EXAMPLE` (a complete example JSON) so the model has a concrete target.

### Stage 2 — `fillPageComponents` (steer) prompt

When `steerInstruction` is provided, asks the AI to amend **existing catalog components** (skipping the abstract-node layer):

```
Amend this dashboard page based on a user instruction: "{title}"
Page description: {description}
User instruction: {steerInstruction}
Current components (amend these — keep what still makes sense, change or add what the instruction requires): {existingComponents}

Return JSON only.
Shape: {"components":[{"component_id":"...","props":{}}]}
CRITICAL: Every field reference (group_by, x_field, y_field, title_field, value_field, etc.) MUST be an exact name from Schema fields below. NEVER invent field names.

Rules:
- only use component_ids from catalog
- props must be fully populated with REAL values extracted from the source data below
- for text_block: always set both 'title' and 'body' from actual source content
- for kpi_row: always populate 'metrics' array with label+value pairs
- for attention_list: set 'label_field' and 'detail_field' to schema field names; set 'max_items' to ≤8
- ... [per-component rules continue]
- if hasRows: data_table, chart_*, kanban_board, entity_cards are all available
- if NO rows: DO NOT use those; use text_block, kpi_row, attention_list, activity_feed, action_panel, filter_bar, metric_card instead

Component catalog: {catalogPrompt}
Validation feedback from previous attempt: {feedback}

Source name: {name}
Has structured rows: {boolean}
Schema fields: {fields}
Sample rows: {first 20 rows}
```

## State and memory
- **Stateless per call.** No retained state between invocations of either `planPages` or `fillPageComponents`.
- **Retry state:** the per-attempt loop inside `fillPageComponents` accumulates `feedback` (structured JSON describing what went wrong last time) and passes it back in the next prompt. This is the only state between attempts.
- **Warnings** are accumulated within a single `fillPageComponents` call (e.g. "stripped unsupported props from kpi_row: foo, bar") and returned in `status.warnings`.

## Background / reasoning

- **Two-stage = plan / fill, not unified.** Planning page titles and filling components are different cognitive tasks. Splitting them lets each LLM call have a focused prompt and a small output JSON. A unified prompt would either be huge or lose detail.
- **Abstract ViewSpec nodes → catalog components (via spec-mapper).** This is the **novel piece** named in the engagement report: *"Abstract spec model (renderer-agnostic), AI page composer, component catalog... The abstract spec model is genuinely novel — semantic nodes mapped to catalog components, fully renderer-agnostic."* The AI never sees the concrete catalog — it produces semantic nodes (`ranked_list`, `breakdown`, etc.) and the spec-mapper handles translation. Two big wins:
  1. The AI prompt is **stable** even if the catalog changes — adding/removing concrete components doesn't require changing the AI prompt.
  2. The mapping logic centralizes how semantic intent translates to UI primitives — change the mapper, all dashboards update.
- **Steer skips the abstract layer.** *"When the user is steering, we keep the catalog format so the AI can reference and amend existing components by component_id. The steer loop will be overhauled in T-007."* This is a transitional state: amendments need precise component identity, which the abstract layer obscures. The TODO comment is honest about the future plan.
- **Up to 20 retries with structured feedback.** Why 20? The composer is a high-stakes synchronous step in the user flow — failure means a blank dashboard. The retry budget is set generously because each attempt is cheap (one LLM call) and the validation is fast (Zod parse). The engagement report cites this: *"Reliable multi-page generation — retry loop (up to 20 attempts) with Zod validation + quality scoring to catch bad generations early."*
- **Feedback is structured JSON, not prose.** `feedback = JSON.stringify([{ path: "nodes", rule: "invalid_json", expected: '...' }])` — machine-readable enough that the LLM can parse it and target the fix. Plain-English feedback was less reliable; structured shape gives the model a target.
- **`sanitizeComponentProps` strips unsupported props.** Even after the LLM produces valid component_ids, it sometimes adds props the catalog doesn't support (hallucinated fields, leftover props from steer drift). The catalog defines what each component accepts; everything else gets stripped, with a warning surfaced to the user. Better than rejecting the whole component.
- **Field-name discipline encoded as the #1 critical rule.** *"Every field reference MUST be an exact name from Schema fields. NEVER invent field names."* This is the #1 source of "looks valid but breaks at render time" failures: the LLM invents a plausible field name (`amount` instead of `amount_cents`, `client` instead of `client_name`) and the data table is empty. Putting it as Rule #1 in the prompt with the schema fields right there is the only fix that consistently works.
- **GitHub-specific carve-outs.** GitHub is the only source with a hardcoded special-case ("plan pages around pushes, PRs, issues, and releases") because its raw event stream includes pipeline-meta fields (`ingest_kind`, `schema_version`, `agent_goal`) that the AI keeps trying to put in tables. Hardcoded exclusion was the right call once it was clear this was a recurring failure pattern.
- **`temperature: 0.3`.** Low enough for consistency, high enough that retries actually try something new. With `0.0`, retries produce identical bad output.

## Evaluation

- **Verified manually + Zod-validated automatically** per generation.
- **Confidence: high (~80-90%)** per the engagement report's reliability score for Vita: *"~90%. Canvas generation uses retry logic with Zod validation to ensure quality."*
- **Auto-test in place:** Zod schema enforces well-formed output; catalog lookup enforces known component_ids; sanitize step enforces known props.
- **What's not tested:** (a) semantic correctness (does the AI pick the *right* `node_type` for the data, vs just a valid one?), (b) quality of generated text in `text_summary` content fields, (c) whether the spec-mapper's choice of concrete component is the best fit.
- **What it would take to know rigorously:** golden datasets of (rows, schema) → expected node types asserted automatically; quality scoring of generated dashboards against rubric (variety, data coverage, no empty tables).

## Source

- File: [`vita/lib/ai/page-composer.ts`](https://github.com/viterAi/vita/blob/main/lib/ai/page-composer.ts)
- Abstract spec types: [`lib/types/spec.ts`](https://github.com/viterAi/vita/blob/main/lib/types/spec.ts)
- Spec mapper: [`lib/view/spec-mapper.ts`](https://github.com/viterAi/vita/blob/main/lib/view/spec-mapper.ts)
- Component catalog: [`lib/layout/component-catalog.ts`](https://github.com/viterAi/vita/blob/main/lib/layout/component-catalog.ts)
- Steer route (caller): [`app/api/sources/[sourceId]/steer/route.ts`](https://github.com/viterAi/vita/blob/main/app/api/sources/%5BsourceId%5D/steer/route.ts)
- App: **Vita (genUI)**
- Reusability: **reusable** — the engagement report's reusability map flags this as `Low` lift-out cost. The abstract-spec-model pattern (AI produces semantic nodes, mapper translates to concrete components, validated by Zod with retry feedback) is the highest-leverage reusable piece from Vita. Lift out: copy the two stages, the abstract node schema, the spec-mapper, the catalog, and the retry loop; replace the schema-fields source and the catalog contents per project.
- Dependencies: `zod`, OpenRouter (Gemini default), `mapAllNodes` (spec-mapper), `isCatalogComponent` / `sanitizeComponentProps` (catalog helpers).
