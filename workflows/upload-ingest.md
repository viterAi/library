# Upload Ingest (Knowledge Agent)

## What the workflow does end-to-end
A user uploads a file (PDF, image, document) into Knowledge Agent → the server stores it in Supabase Storage under `{org_id}/raw/...` → an extraction pipeline runs (text extraction; vision/OCR for scanned content) → the extracted content lands in `L1/...` (the staging layer) → from there the multi-agent staging pipeline can incorporate it into the L3 curated layer over subsequent chat turns.

## Trigger
User uploads a file via the Knowledge Agent UI (drag-drop or file picker) into a chat thread.

## Sequence of steps

| # | Step | Component / agent | Notes |
|---|------|------------------|-------|
| 1 | Receive upload | FastAPI route | Authenticated user + per-org context; size-capped (8MB / 32MB depending on type). |
| 2 | Store original under `raw/` | Supabase Storage | `{org_id}/raw/<filename>` — the canonical source artifact. |
| 3 | Extract text | pypdf / text extractor | Tries text-mode extraction first (cheap). |
| 4 | Vision / OCR fallback | Gemini (via OpenRouter) | When text extraction is insufficient (scanned PDFs, image-heavy content), runs vision-based OCR. ⚠️ *Path: confirm exact module — likely under `src/`.* |
| 5 | Write extracted content to L1 | [`/tools/wiki-crud.md`](../tools/wiki-crud.md) | `write_wiki` into `L1/...` with auto-injected `<!-- l1_written_at_utc: ... -->` timestamp. |
| 6 | Later: L3 Writer curates | [`/agents/l3-writer.md`](../agents/l3-writer.md) | When the user's next chat turn relates to the uploaded content, the L3 Writer can promote L1 content into curated `l3/` pages. |

In narrative form: raw uploads land in `raw/` and stay there as evidence. The extraction pipeline produces a text version into `L1/`, which is the staging layer the agents can read and reason over. The actual curation (deduplication, merging into existing pages, wikilink maintenance) happens later when the L3 Writer runs in a chat turn that touches the new content.

## Code
- Upload handler: likely `src/web_app.py` (FastAPI route for uploads). ⚠️ *Exact line numbers to verify.*
- Text extraction: pypdf-based, with Gemini vision fallback.
- Wiki write: [`/tools/wiki-crud.md`](../tools/wiki-crud.md) — `write_wiki` to `L1/...`.
- Storage layout: `{org_id}/raw/` (originals) + `{org_id}/L1/` (extracted text) + `{org_id}/l3/` (curated, written by L3 Writer).

## Reliability

- **Guardrails:** auth required, size caps, per-org Storage prefix enforces multi-tenant isolation.
- **Retries / fallbacks:** text extraction → vision/OCR fallback when text is too sparse to be useful. ⚠️ *Confirm whether OCR fallback retries on failure or fails to the user.*
- **Where errors surface:** errors during upload return to the chat UI; errors during background extraction may be silent. The engagement report flags: *"upload errors silently ignored"* — this is a known reliability gap.
- **Known issues from engagement report:** *"per-user upload ownership"* is incomplete; *"in-memory upload store lost on restart"* — the upload progress state isn't fully durable.

## Background / reasoning

- **Two-layer separation: `raw/` keeps originals, `L1/` keeps extracted text.** Originals matter (signatures on PDFs, layout in scanned documents) but text is what the agents reason over. Keeping them separate means the agents have a clean text input without losing the ground-truth artifact.
- **Vision/OCR via Gemini was an addition.** Per the engagement report's Evaluation table: *"Upload pipeline — added vision/OCR extraction (Gemini) — Text extraction insufficient for scanned documents."* The fallback closes the gap for scanned content.
- **L1 timestamps via HTML comments.** `_ensure_l1_write_timestamp` in `wiki_v2_tools.py` injects `<!-- l1_written_at_utc: ... -->` on every L1 write. The audit trail is part of the L1 file itself.
- **Promotion to L3 is async, not part of the upload step.** Curation needs context (which other pages does this relate to? which existing knowledge should it merge into?). That context exists at chat time, not at upload time. So uploads land in L1 and wait for L3 Writer turns to promote them.

## Evaluation

- **Verified manually** — files have been uploaded and extracted in production.
- **Confidence: medium (~70%)** — text extraction is reliable; OCR is variable; silent error handling is a known gap.
- **No automated tests.**
- **What it would take to know rigorously:** a corpus of representative uploads (text PDFs, scanned PDFs, images, Word docs) with expected extracted content; assertion that extraction produces something usable for each; explicit failure surfacing.

## Source

- Wiki write tool: [`/tools/wiki-crud.md`](../tools/wiki-crud.md)
- L3 promotion: [`/agents/l3-writer.md`](../agents/l3-writer.md)
- App: **Knowledge Agent**
- Reusability: **reusable** — the pattern (raw uploads → extraction → staging layer → curation layer, with per-tenant Storage prefix) is generic. Swap the extraction backends and the curated layer's structure per project.
