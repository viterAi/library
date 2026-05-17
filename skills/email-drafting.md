# Email Drafting

## Context
Lives in **Knowledge Agent** at [`skills/axioms/emails/SKILL.md`](https://github.com/viterAi/Knowledge-Agent/blob/main/skills/axioms/emails/SKILL.md). The Wiki v2 system prompt instructs the main agent to call `read_skill("emails")` (or `read_skill("axioms/emails")`) before emitting any email-shaped JSONL. The skill folder ships **two sub-playbooks** — `emails/formal-style` and `emails/follow-up` — which are loaded explicitly via `read_skill` when their tone is needed. Triggered whenever the user asks the agent to draft, reply to, or send an email through the Composio Gmail integration.

## Goal
Produce a valid, editable email draft rendered inline in chat as a UI-JSONL block — with To/Subject/Body fields the user can edit before clicking **Send** or **Save as draft**. The skill enforces correct interpretation of Composio Gmail tool results (sender, recipients, subject, snippet, messageId/threadId/draft id) and the rule that the agent must never invent recipient addresses.

## Desired output
A single assistant turn containing:
1. One short human lead-in sentence.
2. A `<<<BEGIN_UI_JSONL>>>` … `<<<END_UI_JSONL>>>` block with header `{"schema":1}`, then a `[{"type":"context",...}]` row, `input` rows for To/Subject, a `textarea` row for Body, and a final row containing **both** `Send` and `Save as draft` buttons side by side as one JSON array.
3. Buttons use the three-part **prompt sandwich** defined in `UI.md` so clicking re-enters the conversation with full instructions.

Draft-only flows must stay draft-only until the user explicitly sends.

## Prompt

````markdown
---
name: emails
title: Emails
description: Two on-disk templates — JSONL email UI shapes, Composio mailbox handling.
---

# Emails

Repo ships **two** sub-playbooks under **`skills/axioms/emails/`**:

| Template | Path for `read_skill` |
|----------|------------------------|
| Formal / neutral tone | `emails/formal-style` |
| Follow-up / bump | `emails/follow-up` |

Call **`read_skill`** with **`path`: `emails`** (this folder) to see an auto-generated **sub-skills** index. **`list_skills`** only names top-level ids — it does not enumerate files inside this folder.

Full UI rules: **`UI.md`** and **`prompts/system_wiki_v2.md`** (JSONL delimiters, row types, Send + Save as draft).

---

## Composio / Gmail (and similar) results

After **`COMPOSIO_MULTI_EXECUTE_TOOL`**, **`GMAIL_FETCH_EMAILS`**, **`GMAIL_LIST_DRAFTS`**, **`GMAIL_SEARCH_PEOPLE`**, etc., **read the tool JSON response** before you draft prose or JSONL:

- Note **sender**, **recipients**, **subject**, **snippet**, **messageId** / **threadId** / **draft id** when present.
- **If there is more than one plausible match** (multiple people named similarly, several drafts, several threads) → **ask the user one short question** to choose which row/id to use. Offer **numbered options** or paste candidate subjects/lines.
- **If exactly one clear match** → use it; **do not** ask for confirmation just to pad the reply.
- **If you cannot infer** To/Subject/body from tools + wiki + thread → **ask one targeted question** (e.g. confirm address); **never** invent private addresses you did not read from evidence.

Draft-only flows stay draft-only until the user explicitly sends or clicks **Send** per host rules.

---

## Email UI JSONL — examples (shape only)

Each block is **one assistant message**: short human lead-in sentence, then delimiters and JSONL. One **logical line per row** after the header; use **strict JSON** (double-quoted keys). Email blocks **must** end with a **single row** containing **both** **`Send`** and **`Save as draft`** buttons side by side (one JSON **array** line). See **`UI.md`** for the three-part **`prompt`** sandwich on buttons.

### Example A — new draft with filled fields

```text
<<<BEGIN_UI_JSONL>>>
{"schema":1}
[{"type":"context","name":"Draft email"}]
[{"type":"input","name":"To","value":"contact@example.com"}]
[{"type":"input","name":"Subject","value":"Following up"}]
[{"type":"textarea","name":"Body","value":"Hi,\n\nFollowing up on our last note.\n\nBest,\nAlex"}]
[{"type":"button","label":"Send","variant":"primary","prompt":"I clicked Send. Please send this email. To: contact@example.com Subject: Following up Body: (same as fields).","auto_send":true},{"type":"button","label":"Save as draft","variant":"secondary","prompt":"I clicked Save as draft. Save the same To/Subject/Body as a draft only; do not send."}]
<<<END_UI_JSONL>>>
```

### Example B — empty To (user must fill; placeholder hint only)

```text
<<<BEGIN_UI_JSONL>>>
{"schema":1}
[{"type":"context","name":"Draft email"}]
[{"type":"input","name":"To","value":"","placeholder":"Recipient email"}]
[{"type":"input","name":"Subject","value":"Checking in"}]
[{"type":"textarea","name":"Body","value":"Hi,\n\nQuick check-in.\n\nThanks"}]
[{"type":"button","label":"Send","variant":"primary","prompt":"…","auto_send":true},{"type":"button","label":"Save as draft","variant":"secondary","prompt":"…"}]
<<<END_UI_JSONL>>>
```

*(Replace the `…` button **`prompt`** strings with full sandwich text per **`UI.md`** — shown shortened here.)*

### Example C — two columns on one row (metadata side-by-side)

```text
<<<BEGIN_UI_JSONL>>>
{"schema":1}
[{"type":"context","name":"Reply draft"}]
[{"type":"input","name":"To","value":"them@domain.com"},{"type":"input","name":"Subject","value":"Re: Budget"}]
[{"type":"textarea","name":"Body","value":"Thanks — see inline replies below.\n\n…"}]
[{"type":"button","label":"Send","variant":"primary","prompt":"…","auto_send":true},{"type":"button","label":"Save as draft","variant":"secondary","prompt":"…"}]
<<<END_UI_JSONL>>>
```

---

## Anti-patterns

- Do **not** use legacy shapes (`"button":"Send"` without `"type"`).
- Do **not** put filler emails in **`value`** unless they came from wiki thread, Composio results, or the user.
````

## Background / reasoning

- **"Never invent private addresses you did not read from evidence."** The agent has Composio Gmail tools and can search the user's mailbox. Earlier iterations would confabulate plausible-looking email addresses (e.g. `firstname.lastname@company.com`) when the agent had enough partial information to guess. That created sent-mail risk. The hard rule plus the "ask one targeted question" fallback is the safety net.
- **Mandatory `Send` + `Save as draft` pair as the final row.** The agent shouldn't be able to produce an email block that only auto-sends — the user always needs the draft-save escape. Enforcing this at the skill level (rather than relying on the agent to remember) makes accidental auto-send much harder.
- **`draft-only flows stay draft-only`.** When the agent enters a flow via `GMAIL_LIST_DRAFTS` (looking at existing drafts), the user expects edits to stay as drafts, not be sent. The rule prevents accidental escalation.
- **"Ask one short question" on ambiguous matches.** Composio tool results often return multiple plausible threads/drafts/people — the skill enforces a single-question disambiguation rather than the agent picking one silently or asking a long branching question.
- **The three-part button "prompt sandwich"** (defined in `UI.md`) is required so when the user clicks Send/Save-as-draft, the resulting message re-enters the conversation with enough context for the agent to act correctly. Without the sandwich, button clicks lost the structured payload and the agent couldn't tell what was being approved.

## Evaluation

- **Verified manually** — drafts have been generated end-to-end through the UI and sent via Composio Gmail.
- **No automated eval** for prompt adherence (does the agent always emit the correct delimiters? always include both buttons?). Confidence: **medium (~70%)**.
- **What it would take to know rigorously:** a fixture suite of 20+ "draft an email about X" prompts with assertions on (a) JSONL well-formedness, (b) presence of both Send and Save buttons, (c) absence of invented addresses when no recipient evidence was available.

## Source

- Skill: [`skills/axioms/emails/SKILL.md`](https://github.com/viterAi/Knowledge-Agent/blob/main/skills/axioms/emails/SKILL.md)
- Sub-playbooks: `skills/axioms/emails/formal-style`, `skills/axioms/emails/follow-up`
- UI wire format: [`UI.md`](https://github.com/viterAi/Knowledge-Agent/blob/main/UI.md) (delimiters, row types, button sandwich)
- System prompt that loads it: [`prompts/system_wiki_v2.md`](https://github.com/viterAi/Knowledge-Agent/blob/main/prompts/system_wiki_v2.md)
- Tool for loading: `read_skill` ([`src/tools/wiki_v2_tools.py`](https://github.com/viterAi/Knowledge-Agent/blob/main/src/tools/wiki_v2_tools.py))
- App: **Knowledge Agent**
- Reusability: **reusable** — the UI-JSONL email shape is generic; the only client-specific assumption is "Composio Gmail is the mail backend." Swap the integration and the skill works for any agent that needs an editable email-draft UI inline in chat.
