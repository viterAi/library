# kpi_row

## What it renders
Horizontal row of metrics ("KPI strip") — a series of `label + value` pairs side by side. Used when the user wants to see several headline numbers at a glance.

## Where it's used
- **App:** Vita (genUI).
- **Used by:** Page Composer when `metric_summary` abstract node maps to it (multi-metric case). Also Knowledge Agent emits the equivalent shape via UI-JSONL `type: "pipeline"` (see `/skills/kpi-pipeline.md`).

## Inputs / props

| Prop | Type | Notes |
|------|------|-------|
| `metrics` | array of `{label, value}` | `value` can be a schema field name (renderer aggregates) or a literal string. |

## Code
- Definition: [`vita/lib/layout/component-catalog.ts`](https://github.com/viterAi/vita/blob/main/lib/layout/component-catalog.ts) — `kpi_row` entry.

## Sample

```json
{"metrics": [{"label": "Open", "value": "12"}]}
```

A more realistic case:

```json
{"metrics": [
  {"label": "Open invoices", "value": "amount_cents"},
  {"label": "Overdue", "value": "overdue_count"},
  {"label": "This week", "value": "weekly_total"}
]}
```

## Visual / behavior summary
A flex row of compact metric cards — no chrome, just label + value per cell. Width is shared evenly across metrics.

## Background / reasoning
The composer prompts the LLM to set `value` to **a schema field name** so the renderer can aggregate it (e.g. `"value": "amount_cents"` → sum of amount_cents column). The alternative is a literal pre-computed value as a string. Both are accepted.

## Source
- App: **Vita** (with KA `pipeline` JSONL as the structural twin)
- Reusability: **reusable** — basic KPI strip primitive.
