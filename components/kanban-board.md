# kanban_board

## What it renders
Lane-based task board — rows grouped into vertical lanes by a categorical field, each card showing a title (and optional subtitle/value).

## Where it's used
- **App:** Vita (genUI).
- **Used by:** Page Composer when the steer instruction asks for kanban-style layout (not currently the default mapping from any abstract node — typically reached via steer amendments).
- **Schema requirement:** source must have structured rows + a categorical field for lanes.

## Inputs / props

| Prop | Type | Notes |
|------|------|-------|
| `group_by` | string | Categorical schema field that splits rows into lanes. |
| `title_field` | string | Schema field name → card title. |
| `subtitle_field` | string | Optional schema field name → card subtitle. |
| `value_field` | string | Optional schema field name → card value/amount. |
| `lanes` | array of strings | Optional explicit lane order. Defaults to all distinct values of `group_by`. |

## Code
- Definition: [`vita/lib/layout/component-catalog.ts`](https://github.com/viterAi/vita/blob/main/lib/layout/component-catalog.ts) — `kanban_board` entry.

## Sample

```json
{"group_by": "follow_up_status", "lanes": ["todo", "in_progress", "followed_up"]}
```

## Visual / behavior summary
Horizontal scroll of lanes; each lane has a column of cards. Cards render `title_field` (large) + `subtitle_field` (small) + `value_field` (corner).

## Background / reasoning
Explicit `lanes` ordering exists because the natural order of distinct `group_by` values is arbitrary; a kanban with "Done | Todo | In Progress" reads worse than "Todo | In Progress | Done". Letting the composer specify lane order solves this.

## Source
- App: **Vita**
- Reusability: **reusable** — generic kanban primitive.
