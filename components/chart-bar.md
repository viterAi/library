# chart_bar

## What it renders
Simple grouped bar chart — sums a numeric field by a categorical field.

## Where it's used
- **App:** Vita (genUI).
- **Used by:** Page Composer when `breakdown` abstract node maps to it (for category-vs-value rendering).
- **Schema requirement:** source must have structured rows; `group_by` and `value_field` must be exact schema field names.

## Inputs / props

| Prop | Type | Notes |
|------|------|-------|
| `group_by` | string | Categorical schema field name. |
| `value_field` | string | Numeric schema field name. Empty string = count. |
| `title` | string | Optional chart title. |

## Code
- Definition: [`vita/lib/layout/component-catalog.ts`](https://github.com/viterAi/vita/blob/main/lib/layout/component-catalog.ts) — `chart_bar` entry.

## Sample

```json
{"group_by": "status", "value_field": "amount_cents"}
```

## Visual / behavior summary
One vertical bar per distinct value of `group_by`, height proportional to the sum of `value_field`. Standard bar chart conventions.

## Background / reasoning
Sibling to `chart_donut` (composition) and `chart_line` (trend over time). The catalog separates them because the LLM picks correctly more often when each chart shape has its own component_id than when one polymorphic chart component takes a `chart_type` prop.

## Source
- App: **Vita**
- Reusability: **reusable** — generic bar chart with schema-validated field references.
