# Mail Poll (Vita)

## What the workflow does end-to-end
Vita's scheduled email-ingest pipeline: a Vercel cron job triggers periodically → calls Composio to fetch new messages from the user's connected Gmail / Outlook account → normalizes each message into Vita's L2 event format → writes rows into Supabase under the user's tenant scope → makes the messages available to the Page Composer for dashboard generation.

## Trigger
**Vercel cron** — scheduled invocation at a configured interval. Authenticated via the `CRON_SECRET` env var so only Vercel's cron infrastructure can hit the endpoint.

## Sequence of steps

| # | Step | Component | Notes |
|---|------|-----------|-------|
| 1 | Cron fires | Vercel | Hits the mail-poll route at the scheduled interval. |
| 2 | Verify `CRON_SECRET` | Auth middleware | Rejects unauthenticated requests (401). |
| 3 | Enumerate connected mail sources | Composio + Supabase | Find all users / tenants with a Gmail or Outlook connection. |
| 4 | For each source, fetch new messages | Composio SDK | `GMAIL_FETCH_EMAILS` / `OUTLOOK_LIST_MESSAGES` — paginated, since-last-poll. |
| 5 | Normalize each message | `lib/genui/*` mail normalizer | Map to L2 event shape: `event_type`, `actor` (sender), `occurred_at`, `summary` (subject), `highlights` (snippet), `ref` (message id), etc. |
| 6 | Tenant-scoped insert | Supabase client | RLS-enforced; every row gets `tenant_id`. |
| 7 | Update last-poll cursor | Supabase | Per-source state so the next run picks up where this one left off. |

In narrative form: the poll is **sequential per source** (per the engagement report: *"mail poll sequential"* — known scalability gap). For each user with a mail connection, fetch what's new since last time, normalize, insert. The Page Composer reads these L2 rows when generating mail-based dashboards.

## Code
- Cron route: under `vita/app/api/cron/` — ⚠️ *exact filename to verify; likely `mail-poll/route.ts` or similar.*
- Composio integration: `@composio/core` SDK — the TypeScript Composio client.
- L2 schema: `vita/lib/genui/` modules.
- Source resolution: [`vita/lib/genui/l2-source.ts`](https://github.com/viterAi/vita/blob/main/lib/genui/l2-source.ts)

## Reliability

- **Guardrails:** `CRON_SECRET` for auth; RLS on writes; per-source state tracking (no duplicate ingest).
- **Retries / fallbacks:** ingest worker retries failed jobs (per engagement report). No live failure surfacing to the user — failures appear in server logs.
- **Known issues:**
  - **Sequential per source** — high-tenant-count deployments would be slow; concurrent polling not yet implemented.
  - **Composio rate limits** — Gmail's API rate-limits per-account; the poll respects pagination but doesn't have a circuit breaker for sustained rate-limit hits.
- **Where errors surface:** server logs; no user-facing alerting.

## Background / reasoning

- **Polling vs webhooks.** Gmail / Outlook don't have first-class push webhooks the way GitHub does (Microsoft Graph subscriptions exist but require renewal management and don't fit Vercel's serverless model cleanly). Polling is the pragmatic choice.
- **Per-source `last-poll` cursor.** Without it, every poll would re-ingest the full mailbox. With it, the poll is bounded to "what's new since last run."
- **Sequential per source is a deliberate v1 simplification.** Per the engagement report's scalability section: *"Breaks at scale: ... mail poll sequential."* Concurrency would require careful Composio rate-limit accounting per account. Not yet built; flagged as scalability work.
- **Normalization happens at ingest, not at read time.** Each mail message becomes one L2 row at insert; the Page Composer never has to interpret raw Gmail JSON. This is the same pattern as GitHub ingest — uniform shape downstream.

## Evaluation

- **Verified in production** — mail polling has been running live for connected accounts.
- **Confidence: medium-high (~75%)** — works for normal-volume mailboxes; not stress-tested at scale.
- **No automated tests** for: (a) cursor advancement correctness, (b) RLS isolation under concurrent polls, (c) Composio rate-limit handling.
- **What it would take to know rigorously:** integration tests with mocked Composio responses covering pagination, rate limits, partial failures. Load test with many tenants polling simultaneously.

## Source

- App: **Vita (genUI)**
- Companion workflow: [`/workflows/genui-ingest.md`](./genui-ingest.md) (the broader ingest pattern this fits into)
- Composio integration: see [`/tools/composio-bridge.md`](../tools/composio-bridge.md) for the Python equivalent in Knowledge Agent; Vita uses `@composio/core` in TypeScript.
- Reusability: **reusable** — the "scheduled poll → normalize → tenant-scoped insert" pattern is generic for any third-party integration without first-class push. Lift it out by swapping the Composio tool calls + the normalizer.
