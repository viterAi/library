# data_table

## What it renders
Tabular layout for operational datasets with configurable columns. Each column has an `id`, a source `field` (must match a schema field name), a `label`, and a `kind` (`string` / `number` / `date`).

## Where it's used
- **App:** Vita (genUI).
- **Used by:** the [Page Composer](../agents/page-composer.md) when the `ranked_list` abstract node maps to a tabular layout, or when a steer instruction asks for a table.
- **Schema requirement:** source must have **structured rows** — the composer hard-blocks `data_table` when no rows exist (use `text_block`, `kpi_row`, `attention_list` etc. instead).

## Inputs / props

| Prop | Type | Notes |
|------|------|-------|
| `row_key` | string | Schema field name used as unique row id. Validated against source schema. |
| `columns` | array of `{id, field, label, kind}` | `field` must exist in the source schema. `kind` must be one of `string` / `number` / `date`. |

## Code
- Definition: [`vita/lib/layout/component-catalog.ts`](https://github.com/viterAi/vita/blob/main/lib/layout/component-catalog.ts) (entry for `data_table`)
- Validation: `validateSpecAgainstCatalog` checks `row_key` membership in source fields and `kind` membership in `["string", "number", "date"]`.
- Renderer: lives under `vita/app/components/` (the catalog defines the contract; the React component renders it).

## Sample

```json
{
  "component_id": "data_table",
  "row_key": "invoice_id",
  "columns": [
    {"id": "invoice_id", "field": "invoice_id", "label": "Invoice ID", "kind": "string"},
    {"id": "amount_cents", "field": "amount_cents", "label": "Amount", "kind": "number"}
  ]
}
```

## Visual / behavior summary
Standard sortable table. Renders the column headers and each row by reading the row's field at the given key, formatting per `kind`. Hard validation rejects column references to nonexistent schema fields.

## Background / reasoning
The catalog uses `field` (data source) and `id` (column identity) as separate props so multiple columns can derive from the same field with different formatters. Field-name validation against the schema is the same anti-hallucination rule called out everywhere in Vita — invented field names produce empty tables.

## Source
- App: **Vita**
- Reusability: **reusable** — generic table primitive with schema-validated column references.
