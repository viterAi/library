# L2 Reader (Thread Guide Writer)

## Purpose
Reads the raw chat transcript for one thread (`L2/chats/{date}-{thread}.md`) plus the same UTC day's server log (`logs/{date}.md`) and produces a **reader's guide** at `L2/chats/guide/{stem}.md` — a friendly, scannable markdown page that lets someone open the thread cold and understand what's going on without reading every line of dialogue. **Full rewrite every run** — the file is overwritten on every user turn, never edited.

## Skills and tools it draws on
- **No skills loaded** — system prompt is self-contained.
- **Tools (heavily restricted via `_L2_TOOL_NAMES` allowlist):**
  - `mkdir_wiki` — for `L2/chats/guide/` if it doesn't exist.
  - `write_wiki` — to write the guide file (full overwrite).
  - **Not allowed:** `read_wiki`, `list_wiki`, `edit_wiki`, `rename_*` — the L2 Reader works from data passed in via the user message, not from re-reading the wiki.
- **Other agents:** sibling to [`l3-responder.md`](./l3-responder.md) and [`l3-writer.md`](./l3-writer.md); all three run after the main wiki agent.

## How it decides what to do

LLM-driven via the OpenAI tools API with a tool-calling loop bounded at `L2_MAX_TOOL_ROUNDS = 12`. The pattern:

| Turn | What happens |
|------|--------------|
| 1 | LLM receives system + user message with the raw transcript and server log embedded as fenced code blocks. |
| 2 | LLM decides to `mkdir_wiki` + `write_wiki` (or skips mkdir if folder exists). |
| 3 | Each tool call runs via `run_tool(name, inputs)`; result is appended as `tool` role. |
| ... | LLM continues until `finish_reason == "stop"` or no more `tool_calls`. |

Code: [`src/wiki_v2_l2_thread_agent.py`](https://github.com/viterAi/Knowledge-Agent/blob/main/src/wiki_v2_l2_thread_agent.py) — `run_l2_thread_reader(*, turn_at, therod_id, verbose=False)`.

After the loop, the agent verifies the output file actually exists (and is non-empty) before reporting `ok: true`. Returns a status dict: `{stage, stem, l1_path, ok, error, tool_rounds}`.

## Where it's invoked from
- **Host:** [`src/web_app.py`](https://github.com/viterAi/Knowledge-Agent/blob/main/src/web_app.py) — called after the main agent + L3 Responder finish, before / alongside the L3 Writer.
- **Inputs:** `turn_at` (datetime) + `therod_id` (int or None). From these it computes the canonical stem `{YYYY-MM-DD}-{thread_id}` and pulls:
  - Transcript from Supabase Storage at `{org_id}/L2/chats/{stem}.md` (or disk path `WIKI_DIR/L2/chats/{stem}.md` for local mode).
  - Server log from `{org_id}/logs/{day}.md` (or disk).

## Prompt / definition

System prompt (`_L2_SYSTEM` constant in source):

```
You are the Wiki v2 L2 thread reader — you make the chat easy to understand.

You receive a RAW CHAT markdown file (full transcript for one thread) and a SERVER LOG excerpt (same UTC day).

What to write: One markdown page that gives a clear picture of what's going on — friendly, scannable,
easy to read. Think "if someone opened this without reading 80 lines of chat, they'd still get it."
Do not write a dry executive summary, a wall of "Key points," or a section titled Summary.
Prefer short sections with plain-language headings (e.g. what they're trying to do, how the conversation
moved, what changed in the wiki if the log helps). Use bullets only where they genuinely help; small tables
are fine.

Sources: Anything about what the user or assistant said must come only from the RAW CHAT block.
Use the SERVER LOG for side context (tools run, TLDR lines) — never invent dialogue from the log.

No links in the written page: Do not include URLs, markdown links ([text](url)), wiki-style [[...]] links,
or a "sources / references" section pointing to files or sites. If a path matters, mention it in plain
prose or a single backticked path (e.g. `research/phones/index.md`) — never as a clickable link.

Full rewrite every run: This job runs after every user turn. You must replace the whole file each time:
call write_wiki once with the entire new markdown as content (that overwrites the file).
Do not use edit_wiki on this path, do not append, and do not assume any prior version of the file exists —
only the RAW CHAT and SERVER LOG in the user message exist for you.

Tools: You only have mkdir_wiki and write_wiki. Use mkdir_wiki on L2/chats/guide if needed, then
write_wiki with the full document body for L2/chats/guide/{stem}.md exactly as given in the user message.

Open with a human title plus stem/date metadata, then the body.
```

**Limits:**
- `L2_MAX_RAW_CHARS = 100_000` — transcript truncation cap.
- `L2_MAX_LOG_CHARS = 80_000` — server log truncation cap.
- `L2_MAX_TOOL_ROUNDS = 12` — tool-call loop safety bound.
- `max_tokens = 8192` per LLM call.

## State and memory
- **Stateless per invocation.** Reads transcript + log per call; writes the guide file; no retained state between calls.
- **Writes are full overwrites.** Each turn produces a fresh guide from scratch — no incremental edits.

## Background / reasoning

- **"Reader's guide" not "summary."** *"Do not write a dry executive summary, a wall of 'Key points,' or a section titled Summary."* The prompt explicitly bans the default LLM behavior (write a TLDR), because that's not the goal. The goal is the **document a teammate would write to onboard you to this conversation** — informal headings, narrative flow, what they're trying to do, how the conversation moved.
- **Full overwrite, not incremental.** Append/edit modes accumulate stale information from earlier turns. By overwriting each time, the guide is always a fresh read of the current full transcript — drift is impossible. The "do not use edit_wiki on this path" instruction makes this contractual.
- **"Only RAW CHAT and SERVER LOG in the user message exist for you."** The reader is forbidden from reading other wiki pages because that pulls in stale or off-topic context. Tight input scope keeps the output tight.
- **Tool allowlist enforced via `_L2_TOOL_NAMES`.** Beyond just instructing the model, the tools surfaced to the LLM are filtered: `[s for s in WIKI_V2_SCHEMAS if s["name"] in _L2_TOOL_NAMES]`. Even if the model wanted to call `read_wiki`, the binding wouldn't include it.
- **"No links in the written page."** The L2 guide is read inside the wiki, but **inside a chat thread context** — markdown links there clutter rather than help. A backticked path is fine for orientation; a clickable link is overkill.
- **"`L2/chats/` is server-maintained — append-only transcripts."** The transcript at `{stem}.md` is the source of truth for what was said. The guide at `guide/{stem}.md` is the L2 Reader's output — a derived view. Keeping them in adjacent directories with parallel naming makes the relationship obvious from the path alone.
- **Falls back gracefully when Supabase is unavailable.** The reader uses `get_wiki_context()` first (Supabase Storage); when that's None (no org context), falls back to disk at `WIKI_DIR/...`. This dual-mode design keeps local dev workable.
- **Post-loop file-existence check.** After the tool-calling loop, the function verifies the output file exists and is non-empty before reporting `ok: true`. If the LLM finished without writing, `ok: false` + an error string. This catches the failure mode where the model thinks it's done but never called `write_wiki`.
- **`L2_MAX_TOOL_ROUNDS = 12`.** Enough for typical operation (one `mkdir_wiki` + one `write_wiki` = 2 rounds, with margin for retries). Bounded so a confused LLM can't loop forever.
- **Naming note:** the function is `run_l2_thread_reader` but the output field is called `l1_path` (`l1_path: guide_rel`). The naming is inconsistent within the codebase — historical artifact of layer renaming during development.

## Evaluation

- **Verified manually** — guides have been generated for live chat threads.
- **Confidence: medium-high (~75%)** — the format is constrained enough that failures are mostly visible (wrong section titles, hallucinated dialogue from logs).
- **No automated tests** for: (a) "no links" rule enforcement, (b) full-overwrite behavior, (c) reader-friendly tone vs summary tone.
- **What it would take to know rigorously:** a labeled set of (transcript, expected-guide-structure) pairs; automated check that output has no URLs / markdown links / `[[...]]`; tone classifier comparing output against the "narrative" vs "summary" reference distribution.

## Source

- File: [`src/wiki_v2_l2_thread_agent.py`](https://github.com/viterAi/Knowledge-Agent/blob/main/src/wiki_v2_l2_thread_agent.py) (259 lines)
- System prompt: inline `_L2_SYSTEM` constant
- Tool runner: [`src/tools/__init__.py`](https://github.com/viterAi/Knowledge-Agent/blob/main/src/tools/__init__.py) — `run_tool(name, inputs)`
- Tools used: [`/tools/wiki-crud.md`](../tools/wiki-crud.md) — specifically `mkdir_wiki` and `write_wiki`
- App: **Knowledge Agent**
- Reusability: **reusable** — the pattern (read transcript + log → write a friendly reader's guide, full overwrite each turn, with a tool allowlist that physically prevents reading other context) is reusable for any chat system that wants per-thread summaries. Swap the path conventions and the allowlist for your domain.
- Dependencies: OpenAI-compatible client, Supabase client (optional, falls back to disk), `wiki_v2_tools.SCHEMAS`, `run_tool`, `get_wiki_context`.
