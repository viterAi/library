# chart_line

## What it renders
Trend chart — a numeric value plotted over a date/timestamp axis. Standard line chart.

## Where it's used
- **App:** Vita (genUI).
- **Used by:** Page Composer when `trend` abstract node maps to it.
- **Schema requirement:** source must have a date/timestamp field (`x_field`) and a numeric field (`y_field`).

## Inputs / props

| Prop | Type | Notes |
|------|------|-------|
| `x_field` | string | Date/timestamp schema field name. |
| `y_field` | string | Numeric schema field name. |
| `title` | string | Optional chart title. |

## Code
- Definition: [`vita/lib/layout/component-catalog.ts`](https://github.com/viterAi/vita/blob/main/lib/layout/component-catalog.ts) — `chart_line` entry.

## Sample

```json
{"x_field": "due_date", "y_field": "amount_cents"}
```

## Visual / behavior summary
Sorted X axis (dates) with line connecting consecutive points. Standard line chart.

## Background / reasoning
The composer's `trend` abstract node explicitly requires a date `x_field` and numeric `y_field`. If the source has no date field, the AI is steered toward `activity_feed` instead (the `trend` → `chart_line` mapping is conditional on data shape).

## Source
- App: **Vita**
- Reusability: **reusable** — generic time-series line chart.
