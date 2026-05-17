# action_panel

## What it renders
View-level action buttons — calls-to-action for the current page. Rendered as a horizontal row of buttons or a sidebar action group, depending on context.

## Where it's used
- **App:** Vita (genUI).
- **Used by:** Page Composer when `action_panel` abstract node maps to it. Common in both rows-present and no-rows cases — actions don't need data.

## Inputs / props

| Prop | Type | Notes |
|------|------|-------|
| `title` | string | Section title (e.g. "Actions"). |
| `actions` | array | Either strings (action ids) or objects `{id, label}` / `{id, label, routing}`. |

The abstract-node form (in the composer prompt) uses richer shape: `actions[]` with `{id, label, routing}` where routing is `view_only` / `write_back` / `agent`. The catalog component accepts either the rich or simple form.

## Code
- Definition: [`vita/lib/layout/component-catalog.ts`](https://github.com/viterAi/vita/blob/main/lib/layout/component-catalog.ts) — `action_panel` entry.

## Sample

```json
{"title": "Actions", "actions": ["mark_followed_up"]}
```

Richer:

```json
{"title": "Actions", "actions": [
  {"id": "mark_followed_up", "label": "Mark Followed Up", "routing": "write_back"},
  {"id": "ask_agent", "label": "Ask the agent", "routing": "agent"}
]}
```

## Visual / behavior summary
A horizontal row of buttons (or a sidebar action group). Clicking a button triggers the action's `routing` mode — `view_only` (UI-only), `write_back` (mutates data), `agent` (sends to the LLM).

## Background / reasoning
- **Three routing modes** capture the action surface concisely: view-only buttons don't mutate, write-back buttons hit the API, agent buttons re-enter the steer dock with a prompt. The classifier doesn't need to disambiguate — the action declares its mode.

## Source
- App: **Vita**
- Reusability: **reusable** — generic action panel with routing modes.
