# Canvas Generation (Vita Dashboard Build)

## What the workflow does end-to-end
Vita's initial-view generation flow: a user connects a source (or opens it for the first time after data has been ingested) → the system fetches the source's L2 rows → the [Page Composer](../agents/page-composer.md) runs its **two-stage pipeline** (plan pages → fill pages with abstract spec nodes → spec-mapper translates to catalog components → Zod validates → up to 20 retries per page on failure) → the resulting dashboard renders on the canvas via the React component catalog.

## Trigger
- New source connected by user.
- User opens an existing source whose view hasn't been generated yet.
- User clicks "regenerate dashboard" from the source UI.

## Sequence of steps

| # | Step | Component | Notes |
|---|------|-----------|-------|
| 1 | Fetch L2 rows for source | `fetchL2RowsForSource` ([`vita/lib/genui/l2-source.ts`](https://github.com/viterAi/vita/blob/main/lib/genui/l2-source.ts)) | Tenant-scoped, RLS-enforced. |
| 2 | Convert to `SourceDataRow[]` | `l2RowsToSourceDataRows` | Normalized shape consumed by composer. |
| 3 | Plan pages | [`/agents/page-composer.md`](../agents/page-composer.md) — `planPages` | One LLM call → Zod-validated `{pages: [{id, title, description}]}` (1-4 pages). |
| 4 | For each page: generate components | `fillPageComponents` (initial mode) | LLM produces abstract ViewSpec nodes; spec-mapper translates to catalog components. Up to `MAX_PAGE_FILL_ATTEMPTS = 20` retries per page on validation failure. |
| 5 | Validate against catalog | `isCatalogComponent` + `sanitizeComponentProps` | Drops unknown component_ids (triggers retry); strips unsupported props (surfaces as warning). |
| 6 | Persist view | View versioning system | Each generated view is stored with a version id in `views` / `view_versions` tables. |
| 7 | Render | `AiComponentRenderer` (Vita's React renderer) | Catalog id → React component → renders inside the Surface canvas. |

In narrative form: Vita's dashboards are AI-generated, not hand-built. The page-composer is the brain; the catalog + renderer is the body. The retry loop with structured Zod feedback is what makes it reliable enough to use as the default path (not a "click to retry" experimental feature).

## Code
- Composer (the core): [`vita/lib/ai/page-composer.ts`](https://github.com/viterAi/vita/blob/main/lib/ai/page-composer.ts) — see [`/agents/page-composer.md`](../agents/page-composer.md).
- Abstract spec types: [`vita/lib/types/spec.ts`](https://github.com/viterAi/vita/blob/main/lib/types/spec.ts)
- Spec mapper: [`vita/lib/view/spec-mapper.ts`](https://github.com/viterAi/vita/blob/main/lib/view/spec-mapper.ts) — `mapAllNodes`.
- Component catalog: [`vita/lib/layout/component-catalog.ts`](https://github.com/viterAi/vita/blob/main/lib/layout/component-catalog.ts)
- Renderer: `vita/app/components/AiComponentRenderer.tsx` (or similar — ⚠️ *exact path to verify*).
- Generation route: under `vita/app/api/sources/[sourceId]/` — ⚠️ *exact path to verify; possibly `generate/route.ts` or similar.*

## Reliability

- **Guardrails:**
  - **Zod validation** on both page-plan output and component output. Invalid → retry.
  - **Catalog allowlist** — unknown component_ids dropped, retry triggered.
  - **Prop sanitization** — unsupported props stripped, warning surfaced.
  - **Schema-field validation** — composer prompt repeatedly enforces "field names must come from schema, never invented."
- **Retries / fallbacks:** up to 20 attempts per page with structured feedback. After 20 fails: page is marked `state: "invalid"` and a fallback `empty_state` component renders.
- **Quality scoring:** the composer's warnings list aggregates "stripped unsupported props" — visible to the user as quality hints.
- **Confidence per engagement report:** *"~90%. Canvas generation uses retry logic with Zod validation to ensure quality. Once views saved, stable."* This is Vita's strongest reliability surface.

## Background / reasoning

- **Two-stage = plan / fill, not unified.** Page planning and page filling are different jobs; splitting them keeps each prompt focused.
- **Abstract spec nodes → catalog components is the novel core.** Per the engagement report: *"The abstract spec model is genuinely novel — semantic nodes mapped to catalog components, fully renderer-agnostic."* The AI sees semantic intent (`metric_summary`, `ranked_list`); the spec-mapper picks the right concrete component. Decoupling the AI prompt from the catalog means catalog changes don't require prompt changes.
- **20-retry budget with structured feedback.** Aggressive retry budget chosen because each LLM call is cheap relative to "show the user an empty dashboard."
- **View versioning** lets the user revert. Every generation pass is a new version in `view_versions`; the live `views` row points at the active version. Users can restore prior versions. This is Vita's "view versioning with restore" feature per the engagement report.
- **No live regeneration.** Generation is synchronous within one request; updates flow through the steer workflow ([`/workflows/steer-flow.md`](./steer-flow.md)) rather than auto-regenerating on new data.

## Evaluation

- **Verified in production** — Vita generates dashboards live at https://vita-web-ten.vercel.app.
- **Confidence: ~90%** per engagement report.
- **Automated: Zod validation built into the pipeline.** Semantic correctness (right node type for the data) is not automatically scored.
- **What it would take to know rigorously:** golden datasets of (L2 rows → expected dashboard structure) pairs; quality scoring on generated dashboards (variety, data coverage, no empty tables).

## Source

- App: **Vita (genUI)**
- Agent: [`/agents/page-composer.md`](../agents/page-composer.md)
- Steer counterpart: [`/workflows/steer-flow.md`](./steer-flow.md)
- Reusability: **reusable** — the entire pattern (abstract-nodes-to-catalog-components with Zod retries) is portable. Lift out: the composer module, the catalog, the spec-mapper, the abstract node types. Swap the source-rows fetch and the renderer per project.
