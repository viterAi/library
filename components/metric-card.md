# metric_card

## What it renders
A single KPI tile: `label` + `value`, with an optional `hint` (e.g. "vs last month"). Can also be used multi-mode by passing `metrics: [...]` (same shape as `kpi_row`) — in that mode it renders a row of cards.

## Where it's used
- **App:** Vita (genUI).
- **Used by:** Page Composer when `metric_summary` abstract node maps to a single-metric case.

## Inputs / props

| Prop | Type | Notes |
|------|------|-------|
| `label` | string | The metric name. |
| `value` | string | Literal value or schema field name. |
| `hint` | string | Optional subtitle / comparison context. |
| `metrics` | array of `{label, value}` | Optional — when present, renders multi-card mode (same as `kpi_row`). |

## Code
- Definition: [`vita/lib/layout/component-catalog.ts`](https://github.com/viterAi/vita/blob/main/lib/layout/component-catalog.ts) — `metric_card` entry.

## Sample

```json
{"label": "Total", "value": "EUR 1.4M", "hint": "vs last month"}
```

Multi-card mode:

```json
{"metrics": [{"label": "Total", "value": "amount_cents"}, {"label": "Count", "value": "12"}]}
```

## Visual / behavior summary
A single boxed tile with large value text and small label above. Optional small hint text below the value.

## Background / reasoning
`metric_card` and `kpi_row` overlap intentionally — the catalog allows both because the LLM often picks one or the other for the same intent, and forcing them to be distinct components would just create more "wrong component_id" retries. The `metrics` prop on `metric_card` was added to let the composer recover when it accidentally produced multi-metric content under `metric_card`.

## Source
- App: **Vita**
- Reusability: **reusable** — generic KPI tile primitive.
