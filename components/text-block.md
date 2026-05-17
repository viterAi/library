# text_block

## What it renders
Short explanatory text block — a `title` + `body`. Used for narrative summaries synthesised from source data.

## Where it's used
- **App:** Vita (genUI).
- **Used by:** Page Composer when `text_summary` abstract node maps to it. Heavily used when the source has no structured rows (chat-shaped data, narrative content).

## Inputs / props

| Prop | Type | Notes |
|------|------|-------|
| `title` | string | Section title. |
| `body` | string | 2–4 sentences of actual prose synthesised from the source. |

## Code
- Definition: [`vita/lib/layout/component-catalog.ts`](https://github.com/viterAi/vita/blob/main/lib/layout/component-catalog.ts) — `text_block` entry.

## Sample

```json
{"title": "Summary", "body": "Open invoices increased this week."}
```

Realistic case (composer-generated):

```json
{
  "title": "Trends",
  "body": "Acme Corp accounts for 60% of overdue invoices this quarter. Three of the top-five overdue clients are in the consumer goods sector. Average days-overdue rose from 12 to 18 since the September policy change."
}
```

## Visual / behavior summary
A boxed text section: title (small, label-style) + body (paragraph). Multi-paragraph bodies are honored.

## Background / reasoning
- **"Write real prose synthesised from the sample rows."** The composer's prompt for `text_summary` explicitly requires the AI to include *"specific names, numbers, and facts from the data."* Without this rule, the LLM produces generic boilerplate ("This page shows trends in the data") which adds no value.
- **`title` AND `body` are both required.** The catalog's steer-mode rule explicitly enforces *"for text_block: always set both 'title' and 'body' from actual source content."* — earlier versions occasionally left one empty.

## Source
- App: **Vita**
- Reusability: **reusable** — basic narrative-text primitive.
