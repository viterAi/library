# Steer Flow (Vita Conversational Amendments)

## What the workflow does end-to-end
The user types a message into Vita's steer dock → the [Steer Classifier](../agents/steer-classifier.md) routes it to one of four handlers (`spec` / `tom` / `query` / `navigate`) → the right handler runs (regenerate pages / record preference / answer the question / emit a navigation event) → progress streams back to the client via SSE → the canvas updates.

This is what makes Vita "conversational" — the dashboard is shaped by chat rather than drag-and-drop.

## Trigger
User submits a message in the Vita steer dock (the bottom panel of the three-layer shell: Murmur / Surface / Dock).

## Sequence of steps

| # | Step | Component | Notes |
|---|------|-----------|-------|
| 1 | Auth + source resolve | `getSupabaseServerClient`, `resolveSourceKey` | 401 if no user; 404 if source not visible. |
| 2 | Fetch source rows + tree | `fetchL2RowsForSource`, `buildSourceTree` | Tenant-scoped. |
| 3 | Classify message | [`/agents/steer-classifier.md`](../agents/steer-classifier.md) | One LLM call → JSON route: `spec` / `tom` / `query` / `navigate`. |
| 4a | If `navigate` → emit event | SSE | `data: {type: "navigate", target: "page"|"source", id: ...}`. Canvas switches tabs/sources. |
| 4b | If `query` → 3-step answer | `answerQuery` | Step 1 (source rows) → Step 2 (+ page component props) → Step 3 (+ MCP data server). Each step checks confidence; returns when `high`. |
| 4c | If `tom` → note preference | (stub) | Currently emits `tom_noted: true` — no persistence yet. Known gap. |
| 4d | If `spec` → regenerate pages | [`/agents/page-composer.md`](../agents/page-composer.md) — `fillPageComponents` in steer mode | Per affected page id (`affected_page_ids` from classifier, or all pages if empty): SSE-emits `page_start` → `page_attempt` (per retry) → `page_done` or `page_failed`. |
| 5 | Final `done` event | SSE | Combined `ai_pages`, `ai_page_statuses`, `ai_warnings`, overall `ai_status`. Client applies the new view. |

In narrative form: the user says "add a chart of revenue by month" → classifier routes to `spec` with `instruction: "add a chart of revenue by month"` → the composer regenerates the relevant page → the canvas updates with the new chart. The user says "go to page 2" → classifier routes to `navigate` → the tab switches. The user says "what's the total?" → classifier routes to `query` → an answer comes back in the dock without changing the dashboard.

## Code
- Route handler: [`vita/app/api/sources/[sourceId]/steer/route.ts`](https://github.com/viterAi/vita/blob/main/app/api/sources/%5BsourceId%5D/steer/route.ts)
- Classifier + answerer (in the same file).
- Page composer (steer mode): [`vita/lib/ai/page-composer.ts`](https://github.com/viterAi/vita/blob/main/lib/ai/page-composer.ts) — `fillPageComponents` with `steerInstruction` set.
- MCP data server fallback: [`vita/lib/ai/fetch-data.ts`](https://github.com/viterAi/vita/blob/main/lib/ai/fetch-data.ts)

## Reliability

- **Guardrails:** auth required; source visibility check; Zod validation on classifier output and composer output; up to 20 retries per affected page.
- **Retries / fallbacks:**
  - Classifier returns null → SSE emits `{type: "error", error: "Could not classify your message. Try rephrasing."}`.
  - Query confidence escalation has three explicit fallback tiers.
  - Page regen failures show `page_failed` SSE events; the rest of the pages can still succeed independently.
- **SSE for progress:** `planning` → `page_start` → `page_attempt` (per retry, with `last_error`) → `page_done` (or `page_failed`). Frontend renders per-page progress.
- **Known gap:** `tom` route doesn't persist preferences (stub).

## Background / reasoning

- **Four routes, not unified.** Splitting "amend" / "preference" / "ask" / "navigate" into separate routes is the design — each handler can be optimized independently, and the classifier prompt is small.
- **Query has three escalation tiers** because asking "what's the total?" shouldn't need to hit an external MCP server if the source rows alone can answer.
- **`tom` is a placeholder for the user-preference layer** that the engagement report flags as not-yet-built. Naming it makes the gap visible.
- **SSE per-page events** are critical UX: a 4-page regeneration with 20 retries each can take 30+ seconds; without progress events the user sees a hung spinner. With them, they see per-page progress live.
- **Position-number navigation rule** (in the classifier prompt) — *"If the user says 'page 3', that is ALWAYS target:'page', never target:'source'."* — fixes a recurring confusion.

## Evaluation

- **Verified manually** — the four routes have been exercised live.
- **Confidence: medium (~65%)** per engagement report's steer classifier eval.
- **No automated tests** for classifier accuracy or per-route correctness.
- **What it would take to know rigorously:** labeled set of (message, expected_route, expected_args) cases; assert ≥90% classifier accuracy. End-to-end SSE flow tests per route.

## Source

- App: **Vita (genUI)**
- Agent: [`/agents/steer-classifier.md`](../agents/steer-classifier.md)
- Companion workflow: [`/workflows/canvas-generation.md`](./canvas-generation.md)
- Reusability: **reusable** — the classifier-into-typed-routes pattern is generic for any conversational interface to a structured product. The SSE per-step streaming is reusable for any multi-step backend that needs progress visibility.
