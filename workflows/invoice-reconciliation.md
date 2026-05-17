# Invoice Reconciliation (Workflow)

## What the workflow does end-to-end
A user uploads a supplier statement or invoice → the Steve agent identifies the issuing supplier via vector search → extracts every invoice row → reconciles each row against the synced Xero data **one tool call per row** (optionally in parallel via sub-agents) → produces an Excel reconciliation workbook with per-row Status (Exact Match / Non-Exact Match / No Match) and Difference column → returns a downloadable `.xlsx` to the chat UI and ends the conversation.

## Trigger
User uploads a statement file in a Steve chat thread and asks for reconciliation. The Node Steve server signs the request (Ed25519) and POSTs to the Python agent's `/agent` endpoint with the file id attached.

## Sequence of steps

| # | Step | Skill / tool / agent | Notes |
|---|------|---------------------|-------|
| 1 | Verify signed request | [`/agents/planner-executor.md`](../agents/planner-executor.md) | `verify_agent_body_signature` — anything not signed by the Node server is rejected (401). |
| 2 | Plan | [`/agents/planner-executor.md`](../agents/planner-executor.md) | One LLM call → planner picks `skill_id = "invoice-reconciliation"` and `path`. |
| 3 | Read file | [`/tools/get-file.md`](../tools/get-file.md) | HMAC-signed POST to Node's `/internal/agent-files/parse` — server returns extracted text (PDF/image/Excel/CSV). |
| 4 | Identify supplier | (no tool, LLM reasoning) | Determines who issued the document from parsed content. |
| 5 | Resolve to Xero contact | [`/tools/vector-search.md`](../tools/vector-search.md) | `get_contact_id_by_name` — embedding-based supplier match. On `ok: false` → ask user, never invent. |
| 6 | Extract invoice rows | (LLM, no tool) | Per the skill's Step 4 rules — no skipping, no merging, alphanumeric invoice numbers only. |
| 7 | Reconcile each row | `compare_invoices_with_db` (Node tool) | **One tool call per invoice.** When many rows: dispatch via [`/tools/parallel-agents.md`](../tools/parallel-agents.md) — each sub-agent handles a subset. |
| 8 | Build rows JSON | (LLM) | Per-row object with supplier / invoice_number / date / supplier_amount / system_amount / currency / difference / status. |
| 9 | Export Excel | [`/tools/excel-export.md`](../tools/excel-export.md) | `export_reconciliation_to_excel` — writes `.xlsx`, registers bundle on Node server via HMAC. |
| 10 | Final reply | `end_conversation` | Markdown summary + working link to the `/uploads/...` path. |

In narrative form: the agent doesn't trust the file blindly — it goes file → supplier-name → official-name → row-by-row comparison → Excel. Every step has an "if uncertain, ask the user" escape hatch (most importantly at the supplier-resolution step). The final workbook is the canonical artifact; the chat message links to it.

## Code
- Skill (the source of truth for the procedure): [`/skills/invoice-reconciliation.md`](../skills/invoice-reconciliation.md)
- Entry point: [`agent/app/routes/agent.py`](https://github.com/ohrbot613/steve-agent-2.0/blob/main/agent/app/routes/agent.py) — `POST /agent`
- Tools used: `get_file`, `get_contact_id_by_name`, `compare_invoices_with_db`, `export_reconciliation_to_excel`, `parallel_agents`, `end_conversation`.

## Reliability

- **Guardrails:** Ed25519 request signature; tool schema validation (LangChain); explicit "do not invent supplier" rule at the prompt layer; "one tool call per invoice" rule prevents batching errors.
- **Retries / fallbacks:** none built in. If `compare_invoices_with_db` returns `ok: false` for a row, that row is marked **No Match** in the Excel — workflow continues for other rows. Sub-agent failures inside `parallel_agents` are returned to the main agent as result strings; the main agent decides.
- **Where errors surface:** every tool returns explicit `ok: false` / `Error:` strings; the LLM reads them and either retries or surfaces the issue to the user.
- **Termination:** the loop is bounded by `MAX_TOOL_TURNS = 50` (and `PARALLEL_MAX_TURNS = 30` for sub-agents). The agent ends by calling `end_conversation`.

## Background / reasoning

- **The shape "upload → identify entity → extract rows → compare against system of record → export" is generic** — it's the reusable core inside this client-specific surface (Xero / supplier reconciliation). Lift the workflow out by swapping `compare_invoices_with_db` (Xero-specific) and the Excel column schema; the rest works for any reconciliation domain.
- **"One call per invoice" was a deliberate choice over batching** — see the engagement report and the skill's Background section. Batching obscures per-row failures and complicates `parallel_agents` dispatch.
- **The Excel workbook is the deliverable, not the chat message.** The chat message links to it. This reflects the actual user task: download the file, open it in Excel, review, then archive.

## Evaluation

- **Verified manually** end-to-end on real supplier statements.
- **Confidence: medium (~65%)** per the engagement report's reliability score for Steve Agent.
- **No automated tests.**
- **What it would take to know rigorously:** golden suite of (statement file → expected Excel) pairs, asserted automatically (row count, status column, difference column).

## Source

- Skill: [`/skills/invoice-reconciliation.md`](../skills/invoice-reconciliation.md)
- App: **Steve Agent 2.0**
- Reusability: **client-specific surface, reusable core inside** — see the skill file's Reusability paragraph.
