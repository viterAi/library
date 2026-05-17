# activity_feed

## What it renders
Timeline-style list of activity messages — a vertical stream of events with timestamps, often used as the fallback when `trend` doesn't have a clean numeric axis.

## Where it's used
- **App:** Vita (genUI).
- **Used by:** Page Composer when `trend` abstract node maps to activity-feed mode (no clean date-vs-number trend, but events do exist).

## Inputs / props

| Prop | Type | Notes |
|------|------|-------|
| `title` | string | Section title. |
| `items` | array of strings | Optional literal items. |
| `max_items` | number | Cap. |
| `x_field` | string | Optional schema field → timestamp. |
| `y_field` | string | Optional schema field → message text. |
| `group_by` | string | Optional grouping field. |
| `value_field` | string | Optional value field per event. |

## Code
- Definition: [`vita/lib/layout/component-catalog.ts`](https://github.com/viterAi/vita/blob/main/lib/layout/component-catalog.ts) — `activity_feed` entry.

## Sample

```json
{"title": "Activity", "max_items": 8}
```

Realistic case for a GitHub source:

```json
{"title": "Recent activity", "max_items": 10, "x_field": "occurred_at", "y_field": "summary"}
```

## Visual / behavior summary
Vertical list. Each row: timestamp (small/muted, on the left or above) + message text. Often used for change logs, event streams, or "what happened today."

## Background / reasoning
- **Trend without numbers.** When the data is event-shaped (GitHub commits, email arrivals) rather than series-shaped (daily totals), a line chart is wrong and a table feels heavy. The composer's `trend` → `activity_feed` fallback handles this gracefully.
- **`max_items` cap is important.** Activity feeds tail-grow unboundedly; the cap is the per-render limit.

## Source
- App: **Vita**
- Reusability: **reusable** — generic activity / event-stream primitive.
