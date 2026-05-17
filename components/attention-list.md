# attention_list

## What it renders
A list of items that need attention — each row has a primary label, an optional secondary detail, and (often) a status / amount on the right. The Vita component is the catalog twin of Knowledge Agent's UI-JSONL `attention` block (see [`/skills/attention-list.md`](../skills/attention-list.md) for the JSONL side).

## Where it's used
- **App:** Vita (genUI).
- **Used by:** Page Composer when the `ranked_list` abstract node maps to attention-list mode (when items have a clear "right-side status" shape rather than a wide tabular shape).

## Inputs / props

| Prop | Type | Notes |
|------|------|-------|
| `title` | string | List title (e.g. "Needs attention"). |
| `items` | array | Optional literal items. |
| `max_items` | number | Cap (≤8 typical). |
| `label_field` | string | Schema field name → row label (auto-populates from source rows when set). |
| `detail_field` | string | Schema field name → secondary detail per row. Optional. |
| `rank_by` | string | Schema field name to sort by. |
| `rank_direction` | `"asc" \| "desc"` | Sort direction. |
| `row_key` | string | Unique row identifier (schema field). |
| `columns` | array | Optional column overrides. |

## Code
- Definition: [`vita/lib/layout/component-catalog.ts`](https://github.com/viterAi/vita/blob/main/lib/layout/component-catalog.ts) — `attention_list` entry.

## Sample

```json
{"title": "Needs attention", "label_field": "task_name", "detail_field": "status", "max_items": 5}
```

## Visual / behavior summary
Vertical stack of rows: label on the left, optional smaller detail underneath, status/amount aligned to the right. Color cues per `tier` (in KA's JSONL twin) or status (in Vita).

## Background / reasoning
- **Two surfaces, one primitive.** Vita's `attention_list` and Knowledge Agent's UI-JSONL `attention` block render functionally identical visuals through different pipelines. Keeping them in sync is one of the engagement report's flagged consolidation gaps — they could share a renderer.
- **`label_field` + `detail_field` auto-population.** Earlier versions required the LLM to materialize each row as a literal string in the `items` array — slow and lossy. Field references let the renderer pull from real data with one round-trip.
- **`max_items ≤ 8` is the typical cap.** Attention lists are for the user to act on — past 8 rows the cognitive load defeats the purpose.

## Source
- App: **Vita** (twin: Knowledge Agent UI-JSONL `attention`)
- Reusability: **reusable** — generic triage-list primitive. Lift out as a renderer that takes label/detail/right/tier per row.
