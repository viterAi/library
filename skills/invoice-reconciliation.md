# Invoice Reconciliation

## Context
Lives in **Steve Agent 2.0** at [`agent/app/skills/content/invoice-reconciliation.md`](https://github.com/ohrbot613/steve-agent-2.0/blob/main/agent/app/skills/content/invoice-reconciliation.md). Loaded by the Markdown skills system — the planner picks it up automatically because it sits in the `content/` directory. The planner/executor agent loop selects this skill when a user uploads a supplier statement or invoice and asks for reconciliation; the executor then walks the steps below tool-call by tool-call.

## Goal
Given an uploaded supplier statement or invoice, identify the issuing supplier, extract every invoice row, compare each row against the synced internal system (Xero) one-by-one, and produce a single downloadable Excel reconciliation workbook — then terminate the conversation.

## Desired output
- An Excel `.xlsx` file written to `/uploads/` with one row per invoice and columns: Supplier, Invoice Number, Date, Supplier Amount, System Amount, Currency, Difference, Status.
- Status per row: `Exact Match`, `Non-Exact Match`, or `No Match`.
- Filename pattern: `YYYY-MM-DD_SupplierName_reconciliation.xlsx`.
- Final user-facing message: a short Markdown summary + working link to the file.
- Conversation closed via the `end_conversation` tool (no further tool calls after that).

## Prompt

The full skill prompt is reproduced verbatim below. The canonical source is [`agent/app/skills/content/invoice-reconciliation.md`](https://github.com/ohrbot613/steve-agent-2.0/blob/main/agent/app/skills/content/invoice-reconciliation.md) — edit there, not here, if changing in production.

````markdown
---
name: invoice-reconciliation
description: Parses uploaded invoice or statement files, identifies the supplier, extracts invoice line items, compares each against the internal database via compare_invoices_with_db, and outputs a reconciliation Excel report using export_reconciliation_to_excel.
---

# Invoice Reconciliation Skill

## Overview

Process an uploaded invoice or statement: identify the **issuing supplier**, extract **every invoice line** from the file, reconcile each line against the internal system using the registered tools below, then produce one **Excel reconciliation workbook** and end with **`end_conversation`**.

**Registered tool names (use exactly):**

| Purpose | Tool |
|--------|------|
| Load file text | `get_file` |
| Resolve supplier in your system | `get_contact_id_by_name` |
| Compare one invoice row to DB | `compare_invoices_with_db` |
| Write the Excel report | `export_reconciliation_to_excel` |
| Run sub-jobs in parallel (optional) | `parallel_agents` |
| Final reply and stop | `end_conversation` |

---

## Step 1 — File present

- Confirm the user attached a file (PDF, image, Excel, CSV, etc.) or a resolvable `/uploads/…` reference.
- If there is no file, stop and ask them to upload before continuing.
- Read content with **`get_file`** using the stored basename or path the app provides.

---

## Step 2 — Identify the supplier

- From the parsed content, determine who **issued** the document (supplier/vendor), **not** the recipient.
- Extract the supplier name as clearly as possible (one primary name for lookup).

---

## Step 3 — Look up the supplier

- Call **`get_contact_id_by_name`** with a **single string**: `supplier_name` = the issuing supplier name (e.g. `"Acme Corp"`).
- Use the response to confirm the vendor and obtain the **official name** you will use in later steps (as returned by the tool when successful).
- If the tool returns **`ok: false`** or no usable match, stop and ask the user which company this invoice belongs to — do not invent a supplier.

---

## Step 4 — Extract invoice rows

Extract **every invoice** from the file. Do not skip rows, merge line items, or guess missing numbers.

For each invoice you will need, at minimum, the fields required by **`compare_invoices_with_db`**:

| Field | Notes |
|------|--------|
| **Invoice number** | Alphanumeric (e.g. `531842`, `IP977678`). Do **not** treat reference strings like `O-01583-NPF-007` as invoice numbers unless the document clearly labels them as the invoice number. |
| **Invoice date** | Use **ISO `YYYY-MM-DD`** for `invoice_date_iso`. |
| **Description** | Line description or best short label from the document (required by the tool). |
| **Amount** | Numeric; required. |
| **Currency** | e.g. USD, GBP (optional but include when known). |
| **Due date** | ISO date if present (optional). |

---

## Step 5 — Reconcile each invoice

For **each** extracted invoice row:

1. Call **`compare_invoices_with_db`** with:
   - **`official_company_name`** — the supplier name from Step 3 (official / matched name as appropriate).
   - **`invoice_number`**, **`invoice_date_iso`**, **`description`**, **`amount`**
   - Optionally **`currency`**, **`due_date_iso`**
2. One tool call **per invoice** (do not batch multiple invoices into one call).
3. For many invoices, you may use **`parallel_agents`** so each sub-agent handles a subset of rows with the same tools and instructions; merge results in order for Step 6.

### How to read `compare_invoices_with_db` (server: `compareInvoicesWithDb`)

When the tool returns **`ok: true`**, the JSON has two invoice objects. **They are not duplicates** — they answer different questions:

| Key | Meaning | Use for Excel |
|-----|---------|----------------|
| **`xeroMatch`** | The invoice row **matched in Xero / your synced system** (`fromXero: true` on that bill). This is the **system** side. | **System Amount** = `xeroMatch.amount`. Prefer system **date** from `xeroMatch.date` if you show a system column elsewhere. |
| **`invoiceFromStatement`** | The **in-app row saved from what you submitted** in the tool call (statement extract). Amounts and dates here come from **your request body**, not from Xero (`fromXero: false`). | **Supplier Amount** = `invoiceFromStatement.amount`. **Date** in the sheet usually comes from **your extracted line** (same as what you sent as `invoice_date_iso`). |

**Why the numbers can differ for the same `invoiceNumber`:**
The same invoice **number** can appear on both objects, but **`xeroMatch.amount`** (Xero bill) and **`invoiceFromStatement.amount`** (figure from the uploaded statement) are **independent**. If the supplier PDF says **2599** and Xero has **391.7**, that is a **Non-Exact Match**, not an error — the reconciliation is doing its job.

**Status rules (for the Excel `status` column):**

- **`Exact Match`** — `ok: true` and both amounts exist and are **equal** (after normalizing numbers): `xeroMatch.amount` === `invoiceFromStatement.amount` (allow tiny float tolerance, e.g. same to 2 decimals).
- **`Non-Exact Match`** — `ok: true` and `xeroMatch` is present but amounts **differ**, or dates differ materially but you still want to flag variance — still show both amounts clearly.
- **`No Match`** — tool returns **`ok: false`** (no close vector match / no vendor / etc.). No `xeroMatch` in a successful pair; put blank or omit **System Amount** as appropriate.

**Difference column:** `difference` = **System − Supplier** = `xeroMatch.amount` − `invoiceFromStatement.amount` (when both are present). Example: `391.7 - 2599 = -2207.3`.

**`persistAction`** (`created` / `updated`) only describes the in-app save; it does not change how you map amounts.

---

## Step 6 — Export Excel and end the chat

After **all** invoices in Step 5 are reconciled, do the following **in order**:

1. **Build one JSON array** of objects—one object per invoice row. Use **`snake_case`** or **`camelCase`** as in the table below.
   **Difference** = System amount − Supplier amount when both exist; omit or leave blank when there is no system match.

2. Call **`export_reconciliation_to_excel`** with:
   - **`rows_json`** — the JSON array as a **string**
   - **`supplier_name`** — issuing supplier (for the filename)
   - **`report_date_iso`** — statement or primary date as `YYYY-MM-DD` when known; otherwise today's date

3. On success, the tool returns **`uploadsPath`** (e.g. `/uploads/…xlsx`). Use that path in your final message.

4. Call **`end_conversation`** **once** with a concise Markdown summary and a **working link** to the file (use the returned **`uploadsPath`**).
   **Do not call any other tools after `end_conversation`.**

### Row fields (Excel columns)

| Column | JSON keys (examples) | Description |
|--------|----------------------|-------------|
| Supplier | `supplier` | Issuing company |
| Invoice Number | `invoice_number` / `invoiceNumber` | From the file |
| Date | `date` | Invoice date (as in the sheet) |
| Supplier Amount | `supplier_amount` / `supplierAmount` | **Always** the statement-side amount: `invoiceFromStatement.amount` when `ok: true`, else the amount you extracted |
| System Amount | `system_amount` / `systemAmount` | **Always** the matched system bill: `xeroMatch.amount` when `ok: true`; blank if no match |
| Currency | `currency` | e.g. USD, GBP |
| Difference | `difference` | System − Supplier; blank if no match |
| Status | `status` | See below |

### Status values

- **Exact Match** — Matched in the system and amounts align.
- **Non-Exact Match** — Matched but amounts differ.
- **No Match** — No corresponding invoice found in the system.

### Filename (handled by the tool)

```
YYYY-MM-DD_SupplierName_reconciliation.xlsx
```

Example: `2026-03-29_AcmeCorp_reconciliation.xlsx` — supplier segment is sanitized; a short unique suffix is added if the file already exists.
````

## Background / reasoning

Several design choices in the prompt encode lessons learned from real failures during development:

- **"Use exactly" tool names in a fixed table at the top.** Gemini (the underlying model via OpenRouter) sometimes paraphrases tool names if they aren't pinned visually. Putting the exact tool names in a table near the start of the prompt anchors them.
- **"One tool call per invoice — do not batch."** Multi-invoice batching was attempted earlier and made errors much harder to attribute back to a specific row. Single-row calls also map cleanly onto `parallel_agents`, which is the optimization path when row counts are large.
- **`xeroMatch` vs `invoiceFromStatement` disambiguation block.** Both objects can share an `invoiceNumber`, and earlier iterations of the agent treated them as duplicates and silently dropped one — which is exactly the case the user needs to see (the amount divergence is the whole point of reconciliation). The long explanation in the prompt is there to prevent that specific collapse.
- **"Do not invent a supplier" on `ok: false`.** Earlier versions hallucinated a vendor name when vector search returned no match, which then propagated through the whole reconciliation. Hard stop + ask-the-user was the fix.
- **Float tolerance (`same to 2 decimals`).** Exact equality on floating-point amounts kept producing false `Non-Exact Match` results when the source numbers were identical at the human-readable level but differed at the floating-point level.
- **`end_conversation` as a hard terminator.** The executor loop runs until the agent calls `end_conversation` (or hits the 50-turn cap). Without an explicit "do not call any other tools after" instruction, the agent sometimes continued producing chatter or re-running tools after the workbook was already exported.

## Evaluation

- **Verified manually** against real supplier statements end-to-end (upload → check the produced `.xlsx`).
- **No automated eval suite** exists. Confidence is **medium (~65%)**.
- **What it would take to know rigorously:** 10 sample statements with known-correct reconciliation outputs as a golden set, automated comparison of generated Excel against expected Excel (row-by-row, status column, difference column).

## Source

- Skill prompt: [`agent/app/skills/content/invoice-reconciliation.md`](https://github.com/ohrbot613/steve-agent-2.0/blob/main/agent/app/skills/content/invoice-reconciliation.md)
- Calling agent: [`agent/app/routes/agent.py`](https://github.com/ohrbot613/steve-agent-2.0/blob/main/agent/app/routes/agent.py) (planner-executor loop)
- Tools used: `get_file`, `get_contact_id_by_name`, `compare_invoices_with_db`, `export_reconciliation_to_excel`, `parallel_agents`, `end_conversation` — all under [`agent/app/tools/controllers/`](https://github.com/ohrbot613/steve-agent-2.0/tree/main/agent/app/tools/controllers)
- App: **Steve Agent 2.0**
- Reusability: **client-specific surface, reusable core inside** — the generic shape is "upload → identify entity → extract rows → compare against system of record → export". To lift out for another client: replace `compare_invoices_with_db` and `get_contact_id_by_name` with the new system-of-record's equivalents, swap the Xero-specific terminology, and adjust the Excel column schema to whatever the new domain needs. The step structure, the "do not invent" guardrail, the "one row per call" pattern, and the status taxonomy are all generic.
