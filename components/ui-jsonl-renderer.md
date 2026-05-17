# UI-JSONL Renderer (Knowledge Agent)

## What it renders
The **inline structured-UI rendering layer** in Knowledge Agent's chat client. When the agent emits a `<<<BEGIN_UI_JSONL>>>` … `<<<END_UI_JSONL>>>` block in a chat message, the renderer parses the JSONL inside and renders interactive components inline in the chat stream — KPI strips, attention lists, editable email forms, action buttons, etc.

This is the **single primitive** that powers all of Knowledge Agent's structured UI. The skill files ([`/skills/email-drafting.md`](../skills/email-drafting.md), [`/skills/kpi-pipeline.md`](../skills/kpi-pipeline.md), [`/skills/attention-list.md`](../skills/attention-list.md), [`/skills/ui-jsonl.md`](../skills/ui-jsonl.md)) all produce content that this renderer consumes.

## Where it's used
- **App:** Knowledge Agent.
- **Server side helpers:** [`src/ui_jsonl.py`](https://github.com/viterAi/Knowledge-Agent/blob/main/src/ui_jsonl.py) — strips sentinels, clips oversized payloads, extracts prose for thread titles.
- **Client side renderer:** the chat client's `static/app.js` (the Knowledge Agent UI is vanilla HTML/JS with `marked.js` for markdown + `DOMPurify` for sanitization). The renderer parses the JSONL block-by-block and produces DOM nodes per `type`.

## Inputs / props

The renderer accepts any `type`-tagged JSON row defined in [`UI.md`](https://github.com/viterAi/Knowledge-Agent/blob/main/UI.md) — the authoritative wire format. Common row types:

| `type` | Description |
|--------|-------------|
| `context` | Section header with `name` or `prompt`. |
| `input` | Single-line text input. `name`, `value`, `placeholder`. |
| `textarea` | Multi-line text input. Same shape as `input`. |
| `button` | Clickable button. `label`, `variant` (`primary` / `secondary`), `prompt` (three-part sandwich injected into composer on click), `auto_send` (optional). |
| `heading` | Section heading. `level`, `text`. |
| `pipeline` | KPI strip — `variant`, `title`, `metrics: [{label, value, sub, trend, explain_prompt}]`. |
| `attention` | Triaged needs-attention list — `variant`, `title`, `items: [{label, sub, right, tier}]`. |

## Code
- Server helpers: [`src/ui_jsonl.py`](https://github.com/viterAi/Knowledge-Agent/blob/main/src/ui_jsonl.py)
- Client renderer: [`static/app.js`](https://github.com/viterAi/Knowledge-Agent/blob/main/static/app.js) — the rendering and DOM construction.
- Wire format: [`UI.md`](https://github.com/viterAi/Knowledge-Agent/blob/main/UI.md) — single source of truth for row schemas.
- Per-skill UX rules: [`/skills/email-drafting.md`](../skills/email-drafting.md), [`/skills/kpi-pipeline.md`](../skills/kpi-pipeline.md), [`/skills/attention-list.md`](../skills/attention-list.md).

## Sample

A complete email block (from the email-drafting skill):

```text
<<<BEGIN_UI_JSONL>>>
{"schema":1}
[{"type":"context","name":"Draft email"}]
[{"type":"input","name":"To","value":"contact@example.com"}]
[{"type":"input","name":"Subject","value":"Following up"}]
[{"type":"textarea","name":"Body","value":"Hi,\n\nFollowing up on our last note.\n\nBest,\nAlex"}]
[{"type":"button","label":"Send","variant":"primary","prompt":"...","auto_send":true},{"type":"button","label":"Save as draft","variant":"secondary","prompt":"..."}]
<<<END_UI_JSONL>>>
```

## Visual / behavior summary

- **One assistant message** contains the JSONL block. The renderer extracts the block, parses each line, and renders the corresponding interactive component **inline** in the chat stream.
- **Layout rules** (per `UI.md` §4): one line = one row. A JSON array on a line → multi-column row (N elements → N columns, equal width). A single object → one full-width row.
- **Button clicks** inject the button's `prompt` into the composer; if `auto_send: true`, the message is auto-submitted as the user's next message. Buttons are the primary way structured UI invites user action.
- **Guardrails:** `MAX_UI_JSONL_BYTES = 512_000` cap on persisted payloads. Sentinels stripped server-side via `strip_ui_jsonl_sentinels` before storage.

## Background / reasoning

- **"Chat is the interface."** The engagement report names this as Knowledge Agent's signature UI/UX choice: *"Vanilla HTML/JS — no framework. The agent can emit structured UI blocks (UI-JSONL) that render as interactive dashboards, attention queues, email drafts with send buttons, KPI metrics — all inline in chat."* The UI-JSONL renderer is what makes that real.
- **Why JSONL inside delimiters, not a JSON object?** Streaming. The agent emits one row at a time as the model produces it; the client renders rows as they arrive. A single JSON object would have to be fully buffered before rendering. JSONL is line-by-line.
- **Sentinels rather than a JSON wrapper at the message boundary.** The chat message itself can contain markdown prose around the JSONL block. Using `<<<BEGIN_UI_JSONL>>>` / `<<<END_UI_JSONL>>>` as line-delimiters keeps prose and structured UI cleanly separable without forcing the whole message to be JSON.
- **`{"schema":1}` header line.** Forward-compatible — future schema changes can bump this version, and the renderer can route to the right parser.
- **`type`-tagged rows, allowlisted.** Earlier versions used positional / shorthand rows (`{"button": "Send"}` without `type`). The renderer would silently drop those when the format changed. Mandatory `type` plus an allowlisted set of values means invalid rows fail loudly rather than silently render-as-prose.
- **Three-part `prompt` sandwich on buttons.** A button's `prompt` is what the user "says" when they click. The sandwich (action → labeled content → recap) makes button clicks behave as full user messages, not just form-submit shorthand. This is the integration point between structured UI and conversational flow.
- **Server-side helpers stay focused.** `src/ui_jsonl.py` is small (60 lines) because most logic is client-side. The server only needs to: strip sentinels for storage (so the persisted message is just the inner JSONL), clip oversized payloads, and extract prose outside JSONL for thread-title generation.

## Source

- Server helpers: [`src/ui_jsonl.py`](https://github.com/viterAi/Knowledge-Agent/blob/main/src/ui_jsonl.py)
- Client renderer: `static/app.js` in the Knowledge Agent repo
- Wire format: [`UI.md`](https://github.com/viterAi/Knowledge-Agent/blob/main/UI.md)
- Skill consumers: [`/skills/email-drafting.md`](../skills/email-drafting.md), [`/skills/kpi-pipeline.md`](../skills/kpi-pipeline.md), [`/skills/attention-list.md`](../skills/attention-list.md), [`/skills/ui-jsonl.md`](../skills/ui-jsonl.md)
- App: **Knowledge Agent**
- Reusability: **reusable** — flagged in the engagement report as `Medium` lift-out cost. The pattern (delimiter-wrapped JSONL inline in chat, `type`-tagged rows from a UI.md-style spec, three-part button prompt sandwich) is a generic primitive for chat-driven structured UI. The closest Vita equivalent is the catalog-component renderer, but Vita's runs on React inside a Surface canvas — KA's runs inline in the chat stream itself.
