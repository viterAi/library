# Vector Search (`get_contact_id_by_name`)

## What it does
Resolves a supplier name (e.g. "Acme Corp") to a Xero contact id by calling the Node server's `/tools/findSupplierByVector` endpoint, which performs an embedding-based vector search against the team's Xero-synced vendor list. Returns the matched supplier's official name, Xero contact id, outstanding amount owed, unpaid invoice count, and ambiguity / close-match signals so the agent can decide whether to use the match or ask the user to disambiguate.

Despite the docstring's typo ("suppler offciel name"), this is the canonical vendor-resolution tool used by the invoice-reconciliation skill in Step 3.

## Where it's used / when it's called
- **App:** Steve Agent 2.0.
- **Callers:** primarily the invoice-reconciliation skill ([`/skills/invoice-reconciliation.md`](../skills/invoice-reconciliation.md)) at Step 3 — supplier identification. Other reconciliation flows that need to resolve a vendor name to a Xero contact id reuse the same tool.
- **Scope:** `"both"` — main agent and sub-agents may call it.

## Inputs
| Name | Type | Required | Notes |
|------|------|----------|-------|
| `supplier_name` | string | yes | The issuing supplier's name as extracted from the document. Should be a single name, not a list. The server does the embedding + similarity search. |

The team id is **not** an explicit input — it's read from `team_id_var` (per-request ContextVar) or falls back to `STEVE_TEAM_ID` env.

## Returns

JSON string. The shape varies by HTTP status:

**HTTP 200 with a unique-ish match:**
```json
{"ok": true, "contactId": "<xeroId>", "name": "<official name>", "closeMatch": true, "topScore": 0.87, "amountOwed": 1234.56, "unpaidInvoiceCount": 3, "countWithoutPair": 1, "amountOwedWithoutPair": 200.0, "http_status": 200}
```

**HTTP 200 with multiple candidates (`companies` array):**
```json
{"ok": true, "ambiguous": true, "closeMatch": true, "companies": [...], "http_status": 200}
```

**HTTP 206 (partial — best alternative):**
```json
{"ok": true, "contactId": "...", "name": "...", "closeMatch": false, "matches": [...], "http_status": 206}
```

**HTTP 404 (no match):**
```json
{"ok": false, "closeMatch": false, "error": "No supplier vector match for this team.", "http_status": 404}
```

**Failure modes:** request exceptions, invalid JSON, missing team scope, unexpected HTTP codes — all returned as `{"ok": false, "error": "...", ...}`.

## Code
- File: [`agent/app/tools/controllers/contacts.py`](https://github.com/ohrbot613/steve-agent-2.0/blob/main/agent/app/tools/controllers/contacts.py)
- Key function: `get_contact_id_by_name(supplier_name: str) -> str` (lines 24–175)
- Server endpoint: `POST {STEVE_SERVER_BASE_URL}/tools/findSupplierByVector` — body `{"teamId": ..., "query": ...}`.

## Background / reasoning

- **Vector search beats string matching for supplier names.** Suppliers appear on statements as "Acme Co.", "Acme Corp", "ACME LLC", "Acme & Sons" — exact / fuzzy string match misses many of these. Embedding-based similarity on the vendor list is the right primitive for this resolution.
- **Returning `closeMatch` + `topScore` is critical signal for the agent.** The agent shouldn't blindly accept any match — when `closeMatch: false`, the invoice-reconciliation skill's rules say to ask the user to disambiguate rather than invent a supplier. Exposing the score lets the agent (and the prompt) make a decision rather than collapse the answer to a boolean.
- **`ambiguous: true` with a `companies` array is a deliberate ambiguity signal.** Multiple plausible matches → return all of them, let the agent ask the user. Earlier versions silently picked the top match; that produced wrong reconciliations when the user's supplier was #2 in the list.
- **HTTP 206 = partial.** The server uses 206 specifically to say "no high-confidence match, but here are the next-best candidates." The tool surfaces this distinctly from 200 (confident) and 404 (no match at all) so the agent's logic can branch on confidence tier.
- **Returns JSON-as-string.** Like other Steve tools, the return value is `json.dumps(...)` — keeping all return values stringly-typed makes the tool result easy for the LLM to read and the executor's tool-call loop simpler (no special-casing structured returns).
- **`amountOwed` and friends are bonus context.** Beyond the basic id lookup, the server returns the vendor's current outstanding-amount and unpaid-invoice context. This makes the tool useful for "what's open with Acme?" queries without a second call.

## Evaluation

- **Verified manually** — supplier resolution has been run against real Xero-synced vendor lists.
- **Confidence: medium (~65%)** — vector search quality depends on the embedding model and the vendor list size; not stress-tested under typo-heavy or very-similar-name conditions.
- **No automated tests** for: (a) ambiguous-result handling, (b) HTTP 206 branch correctness, (c) topScore threshold tuning.
- **What it would take to know rigorously:** golden set of (statement supplier name, expected Xero contact id) pairs, with assertion that the tool resolves correctly above some accuracy threshold (e.g. ≥90% top-1).

## Source

- File: [`agent/app/tools/controllers/contacts.py`](https://github.com/ohrbot613/steve-agent-2.0/blob/main/agent/app/tools/controllers/contacts.py)
- Server endpoint: `findSupplierByVector` (on the Node Steve server)
- App: **Steve Agent 2.0**
- Reusability: **reusable core inside Xero-specific surface** — the "vector search for entity resolution with confidence tiers + ambiguity signals" pattern is generic. Swap the vendor source (Xero → any system) and the embedding backend, the tool contract stays. The reconciliation skill's "if `ok: false`, don't invent" rule lives or dies on this tool's confidence reporting.
- Dependencies: `requests`, LangChain tool decorator, `team_id_var` ContextVar, `STEVE_SERVER_BASE_URL`, `STEVE_TEAM_ID`.
