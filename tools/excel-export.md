# Excel Export (`export_reconciliation_to_excel`)

## What it does
Writes an invoice reconciliation report to a `.xlsx` file under the shared uploads directory, then registers the bundle on the Node server so the user can download it from the chat UI. Accepts rows in flexible JSON (snake_case **or** camelCase), normalizes them into a fixed 8-column layout, writes the workbook with `openpyxl`, generates a `YYYY-MM-DD_<Supplier>_reconciliation.xlsx` filename (sanitized + collision-suffixed), and returns the upload path plus a `bundleSaved` flag.

## Where it's used / when it's called
- **App:** Steve Agent 2.0.
- **Caller:** invoice-reconciliation skill ([`/skills/invoice-reconciliation.md`](../skills/invoice-reconciliation.md)) at Step 6 — once all rows are reconciled, build the JSON array and call this tool.
- **Scope:** `"agent"` only — sub-agents do not export Excel directly; they return reconciled rows up to the parent.

## Inputs
| Name | Type | Required | Notes |
|------|------|----------|-------|
| `rows_json` | string | yes | JSON array of row objects (passed as a **string**, parsed inside the tool). Keys may be snake_case or camelCase. Also accepts `{"rows": [...]}` wrapper shape. |
| `supplier_name` | string | no | Used for the filename. If empty, falls back to the `supplier` field of the first row. Sanitized to alphanumerics + space/underscore/hyphen, truncated to 120 chars. |
| `report_date_iso` | string | no | `YYYY-MM-DD`. If empty or invalid, defaults to today's date. |

Per-row fields (any of these key names accepted):
- `supplier` / `Supplier`
- `invoice_number` / `invoiceNumber` / `Invoice Number`
- `date` / `Date` / `invoice_date` / `invoiceDate`
- `supplier_amount` / `supplierAmount` / `Supplier Amount`
- `system_amount` / `systemAmount` / `System Amount`
- `currency` / `Currency`
- `difference` / `Difference`
- `status` / `Status`

## Returns

JSON string:

```json
{"ok": true, "filename": "2026-03-29_AcmeCorp_reconciliation.xlsx", "uploadsPath": "/uploads/2026-03-29_AcmeCorp_reconciliation.xlsx", "bundleSaved": true}
```

Failure shapes:
- `{"ok": false, "error": "rows_json is required..."}`
- `{"ok": false, "error": "rows_json is not valid JSON: ..."}`
- `{"ok": false, "error": "rows_json must be a JSON array of row objects."}`
- `{"ok": false, "error": "At least one row is required."}`
- `{"ok": false, "error": "Cannot create uploads directory: ..."}`
- `{"ok": false, "error": "Failed to write file: ..."}`

## Code
- File: [`agent/app/tools/controllers/export_excel.py`](https://github.com/ohrbot613/steve-agent-2.0/blob/main/agent/app/tools/controllers/export_excel.py)
- Key function: `export_reconciliation_to_excel(rows_json, supplier_name="", report_date_iso="") -> str` (lines 170–253).
- Excel columns (fixed order): `Supplier | Invoice Number | Date | Supplier Amount | System Amount | Currency | Difference | Status`.

```python
_EXCEL_HEADERS = [
    "Supplier", "Invoice Number", "Date", "Supplier Amount", "System Amount",
    "Currency", "Difference", "Status",
]
```

Helpers worth knowing:
- `_normalize_row(row)` — accepts either casing convention, coerces amounts to float or blank.
- `_num_or_blank(v)` — handles NaN/Inf safely (returns `""` rather than `NaN` in the cell).
- `_sanitize_supplier_segment(name)` — strips to safe filename chars, truncates to 120.
- `_default_filename(supplier_segment, report_date_iso)` — `YYYY-MM-DD_<Supplier>_reconciliation.xlsx`.
- `_register_bundle_on_server(base_name)` — HMAC-signed POST to `/internal/reconciliation-bundle/register` linking the workbook to `teamId` + `threadId` + `userId` + `statementRefs`. Best-effort: if it fails the file is still written but `bundleSaved: false`.

## Background / reasoning

- **snake_case OR camelCase keys accepted.** The skill prompt explicitly allows both styles in the JSON it tells the model to build, because Gemini emits inconsistent casing depending on the surrounding context. Accepting both eliminates a class of "tool returned error because key was named wrong" turn-loop waste.
- **`{"rows": [...]}` wrapper also accepted.** Same reason: the model sometimes wraps the array under a `rows` key. Cheap, defensive.
- **NaN/Inf → blank, not error.** `_num_or_blank` checks `not (v == v)` (the NaN test) and infinity before coercing to float. Earlier versions wrote `NaN` into cells which made the workbook unreadable. Returning blank fits the "No Match" reconciliation case naturally.
- **Filename collision handling.** If the target path already exists, the tool appends a short hex suffix (`_a1b2c3d4`) rather than overwriting. This prevents losing a prior workbook from the same supplier on the same day — useful when the user re-runs reconciliation after fixing extraction errors.
- **HMAC-signed bundle registration.** The Python tool writes the file to a shared volume, then tells the Node server "here's a new workbook for thread X" via a signed POST. This is what makes the file downloadable from the chat UI's session — without registration, the file exists on disk but isn't linked to any conversation.
- **`bundleSaved: false` is non-fatal.** Even if the bundle-registration call fails (network blip, secret misconfigured), the workbook itself is on disk. Returning `bundleSaved: false` lets the agent surface the situation to the user ("file exported but not linked — re-upload manually") instead of failing the whole turn.
- **Hard-coded `TEMPPORY_FILES_DIR`.** The typo in the directory name is intentional — it's the literal name of the on-disk folder shared between Node and Python services. Renaming it would break the existing deployment's path mapping.

## Evaluation

- **Verified manually** — workbooks are produced and downloadable via the chat UI for real statements.
- **Confidence: high (~85%)** — the function is small, error paths are explicit, the key-name flexibility plus blank-handling cover the most common upstream failures.
- **No automated tests** for: (a) collision-suffix correctness, (b) bundle-register failure path, (c) NaN/Inf coercion, (d) very large statements (1000+ rows — does openpyxl handle that in-memory?).
- **What it would take to know rigorously:** unit tests against synthetic row inputs covering each edge case + an integration test against a stub bundle-register server.

## Source

- File: [`agent/app/tools/controllers/export_excel.py`](https://github.com/ohrbot613/steve-agent-2.0/blob/main/agent/app/tools/controllers/export_excel.py)
- Signing helper: [`agent/app/agent_internal_sign.py`](https://github.com/ohrbot613/steve-agent-2.0/blob/main/agent/app/agent_internal_sign.py) (`sign_reconciliation_bundle_headers`)
- Server endpoint: `POST /internal/reconciliation-bundle/register`
- App: **Steve Agent 2.0**
- Reusability: **reusable core inside reconciliation-specific surface** — the column schema is invoice-reconciliation-specific, but the shape (accept flexible JSON, normalize, write `.xlsx`, collision-suffix filename, optional server-side bundle registration) is generic. Lift it out by swapping the `_EXCEL_HEADERS` and `_normalize_row` mapping.
- Dependencies: `openpyxl`, `requests`, LangChain tool decorator, `team_id_var` / `thread_id_var` / `user_id_var` / `statement_refs_var` ContextVars, `STEVE_AGENT_INTERNAL_SECRET`.
