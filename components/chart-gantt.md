# chart_gantt

## What it renders
Gantt timeline — clickable task bars showing start/end dates, optionally colored by status.

## Where it's used
- **App:** Vita (genUI).
- **Used by:** Page Composer when `timeline` abstract node maps to it.
- **Schema requirement:** source rows should have name + at least one date field (start and/or end). When no date columns exist, the composer falls back to a static `tasks` array.

## Inputs / props

| Prop | Type | Notes |
|------|------|-------|
| `title` | string | Optional chart title. |
| `title_field` | string | Schema field name → task label. |
| `start_field` | string | Schema field name → bar start date. Optional. |
| `end_field` | string | Schema field name → bar end date. |
| `status_field` | string | Schema field name → bar color/status. Optional. |
| `max_items` | number | Cap on bars rendered. |
| `tasks` | array | Static fallback when source has no date columns. Each entry: `{title, start, end, status}`. |

## Code
- Definition: [`vita/lib/layout/component-catalog.ts`](https://github.com/viterAi/vita/blob/main/lib/layout/component-catalog.ts) — `chart_gantt` entry.

## Sample

```json
{
  "title": "Project Timeline",
  "title_field": "task_name",
  "start_field": "start_date",
  "end_field": "due_date",
  "status_field": "status",
  "max_items": 20
}
```

## Visual / behavior summary
Horizontal time axis with one bar per task. Bar position = start to end. Bar color = status (when status_field provided). Bars are clickable.

## Background / reasoning
The catalog description explicitly nudges the AI: *"PREFER using title_field/start_field/end_field/status_field to map real row data. Use the static 'tasks' array only when the source has no date columns."* Without this hint the LLM would over-prefer the static array form (which loses the data binding).

## Source
- App: **Vita**
- Reusability: **reusable** — Gantt with schema-driven binding + static fallback.
