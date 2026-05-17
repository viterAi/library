# Wiki Main Agent

## Purpose
The user-facing chat agent in Knowledge Agent: a **read-only researcher** over the user's per-org wiki. The agent reads `wiki/` content (L1 staging, L2 chat transcripts, L3 curated pages), optionally uses Composio integrations (Gmail, Outlook, Calendar, GitHub, Linear), and produces conversational answers — often with structured **UI-JSONL** blocks rendered inline as KPI strips, attention lists, or editable forms. **It cannot write to the wiki**; persistence to `l3/` is handled by the **L3 Writer** agent that runs as a background turn after this one.

## Skills and tools it draws on
- **Skills (loaded via `read_skill` on demand):** the full skills catalog under [`/skills/`](../skills/) — most importantly [`email-drafting`](../skills/email-drafting.md), [`kpi-pipeline`](../skills/kpi-pipeline.md), [`attention-list`](../skills/attention-list.md), [`ui-jsonl`](../skills/ui-jsonl.md), [`grill-me`](../skills/grill-me.md). The system prompt has explicit rules about which skill to load before emitting which JSONL `type`.
- **Tools:**
  - **Local wiki (read-only):** [`read_wiki`, `list_wiki`](../tools/wiki-crud.md). No `write_wiki`, `edit_wiki`, `mkdir_wiki`, or rename tools in this mode.
  - **Skills:** `list_skills`, `read_skill`, `load_skills_catalog`.
  - **Composio (when configured):** the merged Composio tool catalog — Gmail / Outlook / Calendar / GitHub / Linear, filtered through the Composio policy allowlist. See [`composio-bridge`](../tools/composio-bridge.md).
- **Other agents this hands off to:** [L3 Responder](./l3-responder.md) (rewrites the visible reply post-turn), [L3 Writer](./l3-writer.md) (curates the wiki in background), [L2 Reader](./l2-reader.md) (writes the L2 chat guide for the thread).

## How it decides what to do

LLM-driven via tool calls — there is no hand-coded control flow inside this agent module. The orchestration around it (which agent runs first, when L3 Writer fires, etc.) lives in `src/web_app.py`. Inside a single turn, the agent's tool loop is the standard `chat.completions.create` loop with tools bound; the LLM decides which tool to call each step.

- **Code:** [`src/agents/wiki_agent.py`](https://github.com/viterAi/Knowledge-Agent/blob/main/src/agents/wiki_agent.py) (830 lines) — the `run_agent(...)` style entry point that the host (`web_app.py`) calls per turn.
- **System prompt source:** [`prompts/system_wiki_v2.md`](https://github.com/viterAi/Knowledge-Agent/blob/main/prompts/system_wiki_v2.md) (179 lines), loaded with `{index}`, `{recent}`, `{schema}` placeholders filled per request from the user's org context.
- **Loop termination:** the agent ends its turn when the LLM produces a final assistant message (no further tool calls). There is no `end_conversation` tool here — it's a single turn of a chat thread, not a multi-tool-cycle until a terminator.

## Where it's invoked from
- **Host route:** [`src/web_app.py`](https://github.com/viterAi/Knowledge-Agent/blob/main/src/web_app.py) — the FastAPI chat SSE endpoint streams the agent's tokens to the browser.
- **Auth context:** the per-request `get_wiki_context()` returns `(supabase_client, org_id)` based on the authenticated user's org membership. This is what scopes every `read_wiki` / `list_wiki` call.
- **Trigger:** every chat message in a per-org chat thread.

## Prompt / definition

System prompt is loaded from [`prompts/system_wiki_v2.md`](https://github.com/viterAi/Knowledge-Agent/blob/main/prompts/system_wiki_v2.md). Full text is in the repo; high-level structure:

1. **Role.** *"You are the Wiki researcher — you help the user think by reading their personal wiki. You do not create, edit, rename, or delete wiki files."*
2. **Layer mental model.** Explains `raw/`, `L1/`, `l3/`, `L2/chats/`, curated tree, and reserved paths (`logs/`, `L2/chats/`).
3. **Retrieval order.** Start from the latest user message; list_wiki → read_wiki on the curated page → drill to L1/L2 only when needed. Critical instruction: *"This turn's user text decides the topic — not the assistant's last reply, not the thread title, not pages you read earlier."*
4. **`read_skill` discipline.** Per-`type` table mapping (pipeline → `data-stats`, attention → `ui-jsonl`, emails → `emails`). Same-turn load before first JSONL emission of each type.
5. **Answering style.** Engage with the question; ground claims in evidence; the visible reply is a *draft* that the L3 Responder may rewrite.
6. **Structured UI rules.** When to emit JSONL vs prose; the `<<<BEGIN_UI_JSONL>>>` / `<<<END_UI_JSONL>>>` delimiters; per-`type` schema references to `UI.md`; the canonical email skeleton (must end with `Send` + `Save as draft` button pair).
7. **Tools.** Lists exactly what's available (read tools + skills tools + Composio when enabled).
8. **User-facing voice.** Short, plain, calm; lead with substance; no narration of paths / tool names / backend mechanics.
9. **Injected context.** Wiki index, recent log entries, schema (filled per request).

The prompt is heavy with **anti-pattern guardrails** ("never pretend you know a private address," "do not glue the answer to the previous subject if topic changed," "never open with limitations," "do not output legacy JSONL shapes") because each one corresponds to a real failure observed during iteration.

## State and memory

**Within a session:**
- The chat thread's recent messages are passed in via the SSE request body.
- The agent has read-only access to the wiki, which is **the persistent memory layer** — it can read what the L3 Writer wrote in prior turns.
- A `WikiContext` is set per request via `set_wiki_context()` (ContextVar pattern). Every wiki tool call reads `get_wiki_context()` to know the org id + Supabase client.

**Across sessions:**
- The wiki itself is the cross-session memory. Per the engagement report: *"Wiki = persistent memory (L3 Writer curates every turn). Only app with true cross-session agent memory."*
- L2 chat transcripts (`L2/chats/{YYYY-MM-DD}-{thread_id}.md`) and L2 guides (`L2/chats/guide/{stem}.md`) are server-maintained — the main agent reads them for continuity but never writes them.

## Background / reasoning

- **Read-only by design.** The wiki must not be corrupted by mid-conversation writes; if the agent could `write_wiki`, every misinterpretation of a user message could pollute `l3/`. The fix was structural: split into **main agent (read-only) + L3 Writer (background, scoped to `l3/` + index)**. Quoting the engagement report's "problem solved": *"Multi-agent orchestration with separation of concerns. Main agent needs read-only wiki access (prevent corruption), but knowledge must be persisted. Built a multi-agent staging pipeline: Main (read-only) → L3 Responder (rewrite reply) → L2 transcript → L3 Writer (background wiki curation) → L2 Reader (human-readable recap)."*
- **"This turn's user text decides the topic."** Earlier versions over-steered toward the prior topic, ignoring user pivots. The explicit instruction + the rule to call `list_wiki` from a folder that fits the **new** turn's topic was the fix.
- **JSONL discipline encoded as `read_skill` requirements.** The structured UI primitives (`pipeline`, `attention`) have non-trivial wire formats that the model would get wrong if it relied on system-prompt memory alone. The "same-turn `read_skill` before emit" rule closes that drift — each first JSONL block of a session forces a fresh schema load.
- **Canonical email skeleton at the end of the prompt.** Show, don't tell. The full working email JSONL block is in the prompt so the model has a concrete template to imitate.
- **"Never tell the user to paste into `l3/...`."** Earlier versions would respond to "remember this" with "OK, here's what to paste into l3/research/..." — surfacing internal paths to the user and putting them in the role of editing the wiki manually. The rule: *"For routine remember-this / note-that / save-for-later, do not say you cannot edit files, do not tell the user to copy text into l3/..., persistence of the turn is enough."* This works because the L3 Writer agent runs after and persists what was discussed.
- **"Their real details, not template copy."** Before drafting any email / RSVP / bio with `value` fields, the prompt mandates reading the relevant wiki page first (often `l3/people/`, self / contact note, etc.) to fill `value` with the user's actual strings. Filler like `"your name here"` or `"example@..."` is banned.
- **Composio dual-mode handling.** *"For mail: if you are only drafting or the user is reviewing text, use create draft / compose-style tools — do not call final send unless the user's message clearly asks to transmit."* This is the read-only-on-defaults discipline applied to external integrations: side effects need explicit user intent.

## Evaluation

- **Verified through real chat sessions** in production — the agent has been running live (per engagement report: Knowledge Agent is live at https://knowledge-agent-production-f2da.up.railway.app).
- **Confidence: ~75-80%** per the engagement report's reliability score for Knowledge Agent: *"Main chat flow reliable. Wiki curation varies (duplicates, missed cross-refs). Email endpoints fragile."*
- **No automated eval** for: (a) topic-switch handling, (b) JSONL schema correctness, (c) wiki citation accuracy, (d) avoid-private-address-invention rule.
- **What it would take to know rigorously:** a labeled set of 50+ chat turns with expected wiki pages read, expected `type` of JSONL emitted (or none), and ground-truth assertions on factual claims. Manual eval today; automated eval is the gap.

## Source

- File: [`src/agents/wiki_agent.py`](https://github.com/viterAi/Knowledge-Agent/blob/main/src/agents/wiki_agent.py)
- System prompt: [`prompts/system_wiki_v2.md`](https://github.com/viterAi/Knowledge-Agent/blob/main/prompts/system_wiki_v2.md)
- Wire format reference (loaded into the prompt by reference): [`UI.md`](https://github.com/viterAi/Knowledge-Agent/blob/main/UI.md)
- Host orchestration: [`src/web_app.py`](https://github.com/viterAi/Knowledge-Agent/blob/main/src/web_app.py)
- Tools: [`/tools/wiki-crud.md`](../tools/wiki-crud.md), [`/tools/composio-bridge.md`](../tools/composio-bridge.md)
- App: **Knowledge Agent**
- Reusability: **reusable core inside Knowledge-Agent-specific surface**. The pattern (read-only chat agent + structured-UI skill discipline + multi-tenant Storage prefix + ContextVar request scoping) generalizes. The L-Theory layer naming (`L1/`, `L2/chats/`, `l3/`) and the wiki content are client-specific.
- Dependencies: OpenRouter (Gemini), Supabase client, Composio SDK (optional), structured-UI skills.
