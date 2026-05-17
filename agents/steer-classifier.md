# Steer Classifier (Vita)

## Purpose
The conversational interface to Vita's dashboard. When the user types a message into the **steer dock**, this route classifies it into one of four routes and acts accordingly:

1. **`spec`** — Add / remove / change / reorganise dashboard content → regenerate affected pages via the [Page Composer](./page-composer.md).
2. **`tom`** — Persistent personal preference ("I always want...", "I prefer...") → record it (currently a stub; just notes `tom_noted: true`).
3. **`query`** — Question about the data ("what's the total?", "how many overdue?") → three-step answer flow with confidence escalation.
4. **`navigate`** — Switch to a different page tab or source → emit a `navigate` SSE event.

Streams progress back to the client as Server-Sent Events (`type: planning`, `page_start`, `page_attempt`, `page_done`, `query_answer`, `navigate`, `done`, `error`).

## Skills and tools it draws on
- **No skills.**
- **Tools / helpers:**
  - **OpenRouter** via local `callOpenRouter` helper.
  - **Page Composer** (`fillPageComponents`) for the `spec` route.
  - **MCP data server** (`fetchData`) for the `query` route fallback.
  - **Supabase** (`getSupabaseServerClient`) for auth + source resolution.
  - **L2 source resolution:** `resolveSourceKey`, `fetchL2RowsForSource`, `l2RowsToSourceDataRows`, `buildSourceTree`.
- **Other agents this hands off to:** [`page-composer`](./page-composer.md) for spec amendments; the answer-attempt loop is internal.

## How it decides what to do

Pipeline with one classifier call + four parallel handlers:

```
POST /api/sources/{sourceId}/steer  (auth-gated)
  ↓
classifyMessage  (one LLM call → JSON route)
  ↓
  ├─ "navigate" → emit `navigate` SSE → done.
  ├─ "query"    → answerQuery (three-step confidence-escalation)
  ├─ "tom"      → emit `done` with tom_noted=true (no persistence yet)
  └─ "spec"     → for each page in scope, call fillPageComponents(steerInstruction=...)
                  emit page_attempt / page_done / page_failed per page
                  emit `done` with combined ai_pages + ai_page_statuses
```

**Loop termination:** every route emits a `done` event and closes the SSE stream.

Code: [`vita/app/api/sources/[sourceId]/steer/route.ts`](https://github.com/viterAi/vita/blob/main/app/api/sources/%5BsourceId%5D/steer/route.ts) (435 lines). The Next.js POST handler builds a `ReadableStream`, emits SSE events through `controller.enqueue`, and runs the classifier + route handlers in sequence.

### Query answer escalation

`answerQuery` runs up to **three attempt rounds**, each adding more context, looking for confidence: high:

1. **Step 1 — Source directory + current source rows** (first 30 rows). If `confidence === "high"`, return.
2. **Step 2 — Add computed page component props** (KPIs, lists, aggregates already on the page). If `confidence === "high"`, return.
3. **Step 3 — Call MCP data server** (`fetchData`) for external data, append result, run a third attempt. Return whatever this produces.
4. **Fallback:** prefer step-2 medium over step-1 low.

Each attempt parses `{answer, confidence: "high"|"medium"|"low", reasoning}` from the LLM. If JSON parsing fails, treat the raw content as a medium-confidence answer.

## Where it's invoked from
- **Endpoint:** `POST /api/sources/{sourceId}/steer`.
- **Trigger:** user submits a message in the Vita steer dock.
- **Auth:** Supabase user session via `getSupabaseServerClient()`; unauthenticated → 401.
- **Source scoping:** `sourceId` is decoded via `decodeSourceIdPathSegment`, resolved against the user's visible sources (`resolveSourceKey`). Returns 404 if not found / not visible.

## Prompt / definition

### Classifier prompt (one call)

```
You are a routing classifier for a dashboard assistant.
Classify the user message into exactly one route:

  "spec"     — user wants to add, remove, change, or reorganise dashboard content.
               Return: {"route":"spec","instruction":"<what to do>","affected_page_ids":["<id>",...]}
               affected_page_ids = all page ids if change is global.

  "tom"      — user expresses a persistent personal preference (e.g. "I always want...", "I prefer...").
               Return: {"route":"tom","instruction":"<preference to remember>"}

  "query"    — user is asking a question about data (e.g. "what is the total?", "how many overdue?").
               Return: {"route":"query","instruction":"<the question to answer>"}

  "navigate" — user wants to switch to a different page tab or source.
               Pages are listed with a "position" number — use it to resolve ordinal references like "page 2" or "third tab".
               Return: {"route":"navigate","target":"page"|"source","id":"<exact id from lists below>"}
               IMPORTANT: "page" means a tab within the current source. "source" means switching to a different source.
               If the user says "page 3" or "go to tab 2", that is ALWAYS target:"page", never target:"source".

Return JSON only. No prose.

User message: {message}
Current page tabs (with position numbers): [{position, id, title}, ...]
Available sources: [{id, name, key}, ...]
```

System: *"You are a strict JSON classifier. Output valid JSON only."*

### Answer-attempt prompt (used inside `answerQuery`)

```
You are a data analyst answering a question about a dashboard source.
Answer concisely (1-3 sentences). Use real numbers from the data where possible.
Also rate your confidence: high (data directly answers the question), medium (partial data), low (data insufficient).
Return JSON only.
Shape: {"answer":"<plain English answer>","confidence":"high"|"medium"|"low","reasoning":"<one sentence why>"}

Source: {sourceName}
{dataContext}

Question: {question}
```

## State and memory
- **Stateless per request.** Each POST classifies and routes independently.
- **`tom` route is currently a stub** — *"tom_noted: true"* gets emitted but no preference is actually persisted. ⚠️ *Engagement-report context: this is one of the named "what's still incomplete" items for Vita — the steer dock + tom preference layer isn't fully wired.*
- **`spec` regeneration is stateful through `fillPageComponents`** — but that state is internal to the composer, not retained here.

## Background / reasoning

- **Four routes, not unified.** A unified "do the right thing with this message" prompt would be slower (more tokens), less inspectable (no clean branch for monitoring), and harder to test. Splitting into a tiny classifier + four typed handlers is the simpler architecture.
- **`tom` route exists separately from `spec`.** Persistent preferences ("always show in dollars, never euros") are a different concern from one-off spec changes ("add a chart for revenue"). Even though `tom` isn't fully implemented yet, naming it as a separate route makes the gap visible — easier to fill in later than to extract it from a unified spec route.
- **Position numbers for navigate.** *"Pages are listed with a 'position' number — use it to resolve ordinal references like 'page 2' or 'third tab'."* This was a recurring failure: users would say "page 2" and the LLM would pick by id alphabetically or some other heuristic. Adding `position: i + 1` to the page summary closes that.
- **The "tab vs source" disambiguation rule.** *"If the user says 'page 3' or 'go to tab 2', that is ALWAYS target:'page', never target:'source'."* Capitalized because the model kept confusing these. Pages live inside a source; switching pages is intra-source; switching sources is inter-source. The rule is hard.
- **Three-step query escalation.** Earlier versions sent **everything** to the LLM on every query — full source rows + page context + MCP data — which was slow and often produced low-confidence answers because the haystack was too big. The escalation flow keeps Step 1 cheap and only adds context when needed. *"If confidence is high after Step 1, return"* lets simple questions ("how many rows?") answer fast.
- **Confidence rating in the answer JSON.** The LLM rates its own confidence; the loop uses that signal to escalate. Self-reported confidence is imperfect (models can be confidently wrong) but it's a useful binary on cases where the model openly admits "the data is insufficient." Better than no signal.
- **MCP data server fallback** — `fetchData({question})` is an external service that can pull data the source rows don't contain (e.g. aggregated metrics, cross-source joins). Used only when the AI's own confidence on local data is low. Avoids hitting MCP for trivial queries.
- **SSE for streaming progress.** A dashboard regen for a 4-page view can take 30+ seconds (20 attempts × 4 pages worst case). Without streaming, the user sees a hung spinner. With `page_attempt` / `page_done` events, the UI can render per-page progress.
- **`MAX_PAGE_FILL_ATTEMPTS = 20`.** Same as the composer's internal default — kept explicit at the route level so the route can be tuned without changing the composer module.
- **`affectAll = (affectedIds.size === 0)`.** If the classifier didn't list specific pages, the change affects all pages. This handles cases like "make all pages denser" where the user didn't name pages.

## Evaluation

- **Verified manually** — the classifier and the spec/navigate/query routes are exercised in production sessions.
- **Confidence: medium (~65%)** per the engagement report's eval section: *"Steer classifier — Medium (65%) — manual; what it would take: accuracy test on 100 labeled messages."*
- **No automated tests** for: (a) classifier accuracy, (b) navigate target disambiguation under ambiguity, (c) query confidence-escalation correctness, (d) SSE event ordering.
- **Known gap:** `tom` route is a stub. No preferences are persisted. Engagement report flags steer dock as not fully wired.
- **What it would take to know rigorously:** 100 labeled (message, expected_route, expected_args) cases; assert ≥90% accuracy on classification. Plus end-to-end tests of the SSE flow for each route.

## Source

- File: [`vita/app/api/sources/[sourceId]/steer/route.ts`](https://github.com/viterAi/vita/blob/main/app/api/sources/%5BsourceId%5D/steer/route.ts)
- Page Composer (downstream for spec route): [`/agents/page-composer.md`](./page-composer.md)
- MCP data server helper: [`vita/lib/ai/fetch-data.ts`](https://github.com/viterAi/vita/blob/main/lib/ai/fetch-data.ts)
- Catalog prompt helper: [`vita/lib/layout/component-catalog.ts`](https://github.com/viterAi/vita/blob/main/lib/layout/component-catalog.ts) → `getCatalogPromptBlock`
- App: **Vita (genUI)**
- Reusability: **reusable** — the pattern (small classifier into typed routes, each route streams SSE progress) is generic for any AI-assistant-with-multiple-intent application. The `query` route's confidence-escalation pattern is also a nice reusable primitive for question-answering systems. The Vita-specific parts are the `spec` route's page-composer integration and the L2 source plumbing.
- Dependencies: OpenRouter (Gemini), Supabase client, `fillPageComponents`, `fetchData`, L2 source helpers.
