# filter_bar

## What it renders
UI hint block for active filters on a page — names which schema fields the user can filter by.

## Where it's used
- **App:** Vita (genUI).
- **Used by:** Page Composer when `filter_controls` abstract node maps to it. Most useful when no structured rows exist (the composer's no-rows path prefers filter_bar alongside text-summary / KPI components).

## Inputs / props

| Prop | Type | Notes |
|------|------|-------|
| `title` | string | Section title (e.g. "Filters"). |
| `fields` | array of strings | Schema field names the user can filter by. |

The composer's prompt for `filter_controls` actually has richer structure (`filters[]` with `{field, label, control}`) but the catalog's `filter_bar` is the simpler downstream component.

## Code
- Definition: [`vita/lib/layout/component-catalog.ts`](https://github.com/viterAi/vita/blob/main/lib/layout/component-catalog.ts) — `filter_bar` entry.

## Sample

```json
{"title": "Filters", "fields": ["status", "assignee"]}
```

## Visual / behavior summary
A horizontal bar of filter controls (dropdowns / date pickers / search inputs depending on field kind). Acts as a UI hint at this layer; full filter wiring is handled by the canvas state.

## Background / reasoning
The catalog's `filter_bar` is intentionally simpler than the abstract `filter_controls` node — the spec-mapper handles the translation. The simpler shape (`fields: string[]`) is what gets stored; the abstract node's `control` type (`dropdown | date_range | search | toggle`) is inferred by the renderer from each field's kind.

## Source
- App: **Vita**
- Reusability: **reusable** — generic filter-bar primitive.
