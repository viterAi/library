# genUI Ingest (Vita)

## What the workflow does end-to-end
Vita's event-ingest pipeline. External data sources (GitHub, Gmail, Outlook) emit events; Vita receives them either via **webhook** (GitHub push notifications) or **polling** (Gmail / Outlook fetched on a cron schedule); the events are **normalized** into Vita's L2 event format; rows land in Supabase with tenant scoping; downstream the [Page Composer](../agents/page-composer.md) reads these rows to generate dashboards.

## Trigger
- **GitHub:** push, pull_request, issue, release events → webhook POST.
- **Gmail / Outlook:** scheduled poll (see [`/workflows/mail-poll.md`](./mail-poll.md)).
- **Manual:** user re-runs ingest from the UI.

## Sequence of steps

| # | Step | Component | Notes |
|---|------|-----------|-------|
| 1 | Receive event | Webhook receiver / poll handler | For GitHub: Next.js API route accepts the POST. For mail: cron job pulls from Composio. |
| 2 | Verify signature (webhooks only) | [`/tools/github-webhook.md`](../tools/github-webhook.md) | `verifyGitHubSignature256` — HMAC-SHA256 with shared secret. Constant-time comparison. Rejects unsigned / invalid. |
| 3 | Parse + identify source | `parseGitHubRepositoryFullName` / Composio result handler | Extracts `repository.full_name` (GitHub) or thread/folder reference (mail). |
| 4 | Resolve to internal source id | `resolveSourceKey` ([`vita/lib/genui/l2-source.ts`](https://github.com/viterAi/vita/blob/main/lib/genui/l2-source.ts)) | Maps the external identifier to Vita's per-tenant source record. |
| 5 | Normalize to L2 row schema | `lib/genui/*` normalizer | One generic event row per external event — fields like `event_type`, `actor`, `occurred_at`, `summary`, `highlights`, `ref`. |
| 6 | Claim ingest job (worker) | Ingest worker | Worker claims up to **5 jobs** per cycle (per engagement report; no parallelism yet). |
| 7 | Write to Supabase | Supabase client | Per-tenant scoped via RLS — every row has `tenant_id` enforced. |
| 8 | Notify the canvas (optional) | Realtime / refetch | The dashboard refetches on next user action; no live push currently. |

In narrative form: the pipeline ingests external events, gives each a normalized shape, and lands them in tenant-scoped storage. The downstream page composer doesn't care where the rows came from — it sees a uniform schema regardless of source.

## Code
- GitHub webhook helpers: [`vita/lib/genui/github-webhook.ts`](https://github.com/viterAi/vita/blob/main/lib/genui/github-webhook.ts)
- Source resolution: [`vita/lib/genui/l2-source.ts`](https://github.com/viterAi/vita/blob/main/lib/genui/l2-source.ts) — `resolveSourceKey`, `fetchL2RowsForSource`, `l2RowsToSourceDataRows`.
- Source-key decoding: [`vita/lib/genui/source-key.ts`](https://github.com/viterAi/vita/blob/main/lib/genui/source-key.ts)
- Normalization modules: `vita/lib/genui/` (per-channel normalizers). ⚠️ *Verify per-source normalizer file names.*

## Reliability

- **Guardrails:** HMAC-SHA256 signature verification on GitHub webhooks (constant-time compare). Auth required on cron / poll routes (`CRON_SECRET`). RLS on all L2 tables.
- **Retries / fallbacks:** Ingest worker retries failed jobs (per engagement report). No circuit breaker.
- **Where errors surface:** webhook signature failures return non-2xx HTTP responses (visible in GitHub's webhook delivery log). Normalization errors land in server logs.
- **Engagement report flags:** *"webhook reliability"* is in the Debugging time category (5% of Vita's time) — most reliability issues are debugged here.

## Background / reasoning

- **Normalized event shape, not source-specific schemas.** A GitHub push and a Gmail message land in the same shape (`event_type`, `actor`, `occurred_at`, `summary`, `highlights`, `ref`). This is what lets the Page Composer treat any source uniformly. The engagement report calls this out: *"genUI ingest pipeline (webhook → normalize → L2)"* is a `Medium`-lift-out reusable pattern.
- **HMAC verification is mandatory.** A signed webhook is the only way to trust the sender. The implementation uses `timingSafeEqual` to avoid timing leaks.
- **Per-tenant scoping via RLS.** Every L2 row has a `tenant_id` field; Supabase RLS policies enforce that queries only see rows for the user's tenant. This is the multi-tenancy boundary.
- **Worker claims 5 jobs at a time, sequentially.** Per the engagement report: *"ingest worker claims 5 jobs (no parallelism)."* This is the known scalability gap — for high-volume sources, throughput is bounded.
- **No live push to clients.** The canvas refetches when the user navigates / steers. A live Supabase Realtime subscription is a TODO per the engagement report's list of unfinished items.

## Evaluation

- **Verified in production** — Vita ingests live GitHub events at https://vita-web-ten.vercel.app.
- **Confidence: high (~85%)** per the engagement report's reliability score for Vita ingest: *"~95% reliable."*
- **No automated tests** for the signature verification or per-channel normalizers.
- **What it would take to know rigorously:** unit tests on `verifyGitHubSignature256` with known triples; integration tests sending sample webhook deliveries through the full pipeline and asserting the resulting L2 rows.

## Source

- App: **Vita (genUI)**
- Components: [`/tools/github-webhook.md`](../tools/github-webhook.md)
- Downstream: [`/workflows/canvas-generation.md`](./canvas-generation.md)
- Reusability: **reusable** — generic event-normalization pattern. Useful for any multi-source dashboard / analytics product.
