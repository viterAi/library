# Email Metadata (LLM Extractor)

## What it does
Reads a single email (already converted to a plaintext "From/Date/Subject/Body" bundle) and asks an LLM (via OpenRouter) to return a strict JSON object describing the email: 8 tags (broad → specific), priority bucket, people involved, topics, primary category, sender relationship, intent, commitments (whose, what, when), and flags (attachments, automation). The output is validated by a Pydantic schema (`EmailMetadataExtraction`) with normalizing field validators for `priority`, `tags`, and `commitments[*].party`. Implements a **one retry** repair flow if the model returns invalid JSON on the first attempt.

## Where it's used / when it's called
- **App:** Knowledge Agent.
- **Callers:** the ingest pipeline that pulls emails via Composio (Gmail / Outlook) and writes structured metadata into L1 / L2 of the wiki. Likely invoked during the multi-agent staging pipeline (L3 Writer curation reads this metadata).
- **Caller framing:** Phase-1 metadata extraction, schema aligned with `onboarding.md §3.2`.

## Inputs
| Name | Type | Required | Notes |
|------|------|----------|-------|
| `email_id` | string (kwarg) | yes | Echoed back in the output as-is. |
| `source` | string (kwarg) | yes | Echoed back in the output as-is — identifies the integration / mailbox the email came from. |
| `email_text` | string (kwarg) | yes | Plaintext bundle: `From: ...\nDate: ...\nSubject: ...\nHas-attachments: ...\n\n<body>`. Capped at 120,000 chars before sending. Use `graph_message_to_plaintext()` to build this from a Microsoft Graph message dict. |
| `model` | string (kwarg) | no | Override the default OpenRouter model. Defaults to module-level `MODEL`. |

## Returns
A validated `EmailMetadataExtraction` Pydantic model. Fields:
- `email_id: str` (echoed)
- `source: str` (echoed)
- `subject: str`
- `tags: list[str]` — **exactly 8**, lowercase kebab-case (padded with `"misc"` or trimmed to 8 by validator).
- `priority: "urgent" | "high" | "medium" | "low"` (normalized; defaults to `"medium"` if unrecognized).
- `people: list[PersonOut]` — `{name, email}` per person; both can be empty strings.
- `topics: list[str]` — 2–6 noun phrases.
- `primary_category: str` — snake_case (e.g. `client_request`, `automated_notification`).
- `relationship_hint: str` — snake_case (e.g. `executive`, `vendor`, `automated_sender`).
- `intent: str` — snake_case (e.g. `action_required`, `scheduling`).
- `commitments: list[CommitmentOut]` — `{party: "user"|"external"|"other", text, due: ISO8601 | null}`.
- `flags: {has_attachment: bool, likely_automated: bool}`.

`extraction_to_api_dict(ex)` rounds the result into a plain dict for API serialization.

On unrecoverable failure (invalid JSON twice in a row, or Pydantic validation failure): raises `ValueError`.

## Code
- File: [`src/email_metadata_llm.py`](https://github.com/viterAi/Knowledge-Agent/blob/main/src/email_metadata_llm.py) (230 lines)
- Entry point: `extract_email_metadata_with_llm(*, email_id, source, email_text, model=None) -> EmailMetadataExtraction` (lines 176–226)
- Pre-flight: `graph_message_to_plaintext(msg)` — builds the canonical input bundle from a Microsoft Graph message dict.
- System prompt: `EXTRACTION_SYSTEM` (lines 133–136) — *"You return only minified JSON. Never include markdown fences or commentary."*
- User prompt builder: `_build_user_prompt(...)` (lines 139–166) — 10-rule prompt with strict field-by-field guidance.
- JSON repair flow: lines 202–218 — first call → parse → on `JSONDecodeError`, append the bad output + "Fix and return only the JSON object" message → second call → parse → raise if still bad.

## Background / reasoning

- **One retry, no more.** If the model fails to produce valid JSON twice, that's a signal something is wrong with the input (e.g. the email text contains pathological content) and silent looping won't help. The hard cap prevents runaway cost.
- **Pydantic validators normalize what the model gets wrong.** `tags` is the most aggressive: it pads with `"misc"` if the model returned fewer than 8 and trims if more, kebab-cases each, lowercases. `priority` collapses to `"medium"` if unrecognized. `commitments[*].party` collapses to `"other"` if unrecognized. The model is allowed to mess up; the validator catches it without re-prompting.
- **`extra="ignore"` on the model configs.** If the LLM adds extra fields ("confidence_score": 0.9, etc.), Pydantic silently drops them instead of failing validation. Resilient by design.
- **120,000-char cap on input.** Big enough for almost any real email including threads; small enough to bound token cost. Truncation marker is explicit (`[truncated]`) so the model knows it didn't see the whole thing.
- **`temperature=0.2`.** Low but not zero. Pure-zero temperature with Gemini-class models sometimes gets stuck in degenerate output; a small temperature keeps the model unstuck without hurting determinism much.
- **`max_tokens=2048`.** Plenty for the JSON output (typical extraction is ~600–900 tokens), but bounded so a runaway response doesn't eat budget.
- **`source` and `email_id` are *injected* into the prompt as required values.** The prompt says: *"Use these exact values for email_id and source (do not change them)"* — and they're echoed back in the JSON. This makes the output joinable with the source record without an extra mapping step.
- **8-tag count, lowercase kebab-case.** A fixed shape makes downstream indexing predictable. "Misc"-padding instead of nullables avoids type-checker noise.
- **Strip-code-fence helper.** Even with "return only minified JSON" in the system prompt, models occasionally wrap output in ` ```json ... ``` `. `_strip_code_fence` handles both fenced and unfenced cases — defensive normalization before parsing.

## Evaluation

- **Verified manually** — emails ingested through the pipeline have produced reasonable metadata.
- **No automated eval** for tag quality, priority correctness, or commitment-extraction accuracy. Confidence: **medium (~65%)**.
- **What it would take to know rigorously:** a labeled set of ~100 emails with expected `priority`, `primary_category`, `relationship_hint`, and at least the count of `commitments` — score against expectations. Schema validity alone is a weak signal because the Pydantic layer rescues most malformed outputs.

## Source

- File: [`src/email_metadata_llm.py`](https://github.com/viterAi/Knowledge-Agent/blob/main/src/email_metadata_llm.py)
- OpenRouter client + default model: [`src/config.py`](https://github.com/viterAi/Knowledge-Agent/blob/main/src/config.py)
- Reference schema: `onboarding.md` §3.2 / §3.4 (in the Knowledge Agent repo).
- App: **Knowledge Agent**
- Reusability: **reusable** — directly portable. The skill is "LLM-extract structured metadata from text with strict schema + one repair retry + Pydantic normalization." Useful for any structured-extraction task. Swap the system prompt and the Pydantic model for a different domain (CRM notes, support tickets, meeting transcripts) and the rest works as-is.
- Dependencies: OpenRouter client (OpenAI-compatible SDK), Pydantic v2.
