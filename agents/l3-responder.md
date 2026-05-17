# L3 Responder

## Purpose
The **final user-facing voice** in Knowledge Agent. After the main wiki agent produces a draft reply and runs whatever tools it needed, the L3 Responder rewrites the draft into the message the user actually sees. It enforces non-technical language (no paths, files, tools, "your list"), handles topic pivots (throws away draft framing if the user changed subjects), matches the user's tone and length, and preserves any UI-JSONL blocks **byte-for-byte** while rewriting prose around them.

It runs **after** the main agent's tool loop completes, **before** the L3 Writer (background curator) fires. Its output is what gets persisted to the L2 chat transcript.

## Skills and tools it draws on
- **No skills** loaded inline — its system prompt is self-contained.
- **No tools** — the L3 Responder is a **pure LLM rewrite**, no tool-calling loop. Just `chat.completions.create` with system + user message → response.
- **Other agents it interacts with:** receives the draft from [`wiki-main-agent.md`](./wiki-main-agent.md), output feeds the [`l2-reader.md`](./l2-reader.md) (which writes the L2 chat guide) and the [`l3-writer.md`](./l3-writer.md) (background curator).

## How it decides what to do
**Pure rewrite — no control flow, no tool calls.** A single LLM invocation: system prompt + structured user message containing the draft, tool chain, thread L1 (prior reader's guide), and the conversation tail. The model outputs the final reply text.

Code: [`src/wiki_v2_l3_responder.py`](https://github.com/viterAi/Knowledge-Agent/blob/main/src/wiki_v2_l3_responder.py) — `run_l3_responder(*, draft_reply, tool_chain, conversation_messages, therod_id, turn_at, verbose, stream_delta)`.

**Streaming supported:** when `stream_delta` is provided, the responder streams the rewrite token-by-token to the SSE channel so the user sees it appear progressively. When omitted, returns the final string in one shot.

**Failure mode:** on any exception, returns `""` — the host falls back to the original draft so the user always sees something.

## Where it's invoked from
- **Host:** [`src/web_app.py`](https://github.com/viterAi/Knowledge-Agent/blob/main/src/web_app.py) — chained directly after the main agent's tool loop, before the response stream closes.
- **Trigger:** every chat turn (gated by the `WIKI_V2_POST_AGENT_RESPONDER = True` flag at module top).
- **Input plumbing:** the host gathers (a) the draft reply, (b) the tool chain (each tool call's name + arguments + result), (c) the conversation tail (last 5 user/assistant turn-pairs), (d) the thread L1 (current `L2/chats/{date}-{thread}.md` reader's guide) — and passes them as kwargs.

## Prompt / definition

System prompt (the full `_L3_SYSTEM` constant in source — 100 lines). Structure:

1. **Role.** *"You are the Wiki v2 responder — the final voice to the user. The user only sees what you write — not tools, paths, or drafts. Stay non-technical: never mention wiki, files, folders, logs, tools, indexes, or paths."*
2. **What counts as the user's latest message.** Lengthy rules on topic pivots — *"If that last message is clearly a new subject... rewrite so the reply matches only what the user just asked. Do not tie back to the previous topic unless they explicitly continued it."*
3. **Hard rules.** No backend mentions; no claiming a "specific document was edited"; no URLs / markdown links / `[[wikilinks]]`; preserve "draft review" framing if present (don't imply the user already sent something they haven't); no filler openers ("Great!", "Sure!", "Absolutely!"); match the user's tone and length.
4. **Structured UI (JSONL) preservation.** *"If the draft already has a JSONL block, copy it byte-for-byte into your final output (same line breaks and characters between sentinels). You may rewrite prose only outside those sentinels. Never drop, summarize, or 'simplify away' JSONL into plain text — the client renders that block as the interactive surface."*
5. **Email JSONL discipline.** Preserve the `Send` + `Save as draft` row if present; if missing but the situation calls for it, add it without changing existing field `value`s.
6. **Examples.** Four worked examples showing bad vs good rewrites — comparison query, save-this request, statement-of-interest, project-intro.
7. **Inputs description.** What CONVERSATION TAIL, THREAD L1, TOOL CHAIN, DRAFT REPLY each are and how to use them.

User message body assembled in `run_l3_responder`:
- `CONVERSATION TAIL` — last 5 user/assistant turns, latest user message at the bottom.
- `THREAD L1` — `L2/chats/{date}-{thread}.md` content (or empty).
- `TOOL CHAIN` — JSON-formatted list of `{name, arguments, response}` per tool call (results truncated at 4000 chars each, total chain capped at 40000).
- `DRAFT REPLY` — what the main agent was about to send (capped at 12000 chars).

All four sections are wrapped in dynamically-sized code fences (`_fence` picks the shortest fence that doesn't collide with the content).

**Limits (constants at top of source):**
- `L3_TAIL_TURNS = 5` — conversation context window.
- `L3_MAX_DRAFT_CHARS = 12_000`
- `L3_MAX_TOOL_CHARS = 40_000`
- `L3_MAX_L1_CHARS = 40_000`
- `L3_MAX_TAIL_CHARS = 40_000`
- `L3_MAX_RESPONSE_TOKENS = 4096`

## State and memory
- **Stateless per call.** No retained state between invocations — everything is in the input args.
- **Reads:** `L2/chats/{stem}.md` from disk-or-Supabase via `_load_thread_l1`. No writes.

## Background / reasoning

- **Why a second pass at all?** The main wiki agent is optimized for **tool discipline** (correct retrieval, correct skill loading, correct JSONL shape). Its drafts can be technically correct but socially awkward — e.g. saying *"I've updated the index.md and l3/people/john.md"* when the user said *"remember I met John."* The L3 Responder is the layer that translates a tool-disciplined draft into a tone-matched final reply. Splitting these concerns lets each agent be good at its own job.
- **"Throw away the draft framing on topic pivot."** Topic pivots were one of the most common failure modes — the main agent would keep arcing back to the prior subject because its tool calls and retrieved pages were about the prior subject. The L3 Responder gets one job at the rewrite layer: **last user message is the topic.** Examples in the prompt explicitly demonstrate this.
- **Byte-for-byte JSONL preservation.** UI-JSONL blocks are *executable content* for the client (they render as forms, KPI strips, etc.). The L3 Responder must not "simplify" them into prose — that would silently break the interactive surface. The prompt is heavy on this rule because it's a common LLM temptation when rewriting.
- **Preserve "review" framing on emails.** If the draft says *"Here's a draft email — adjust if you like"*, the L3 Responder must not rewrite that into *"I've sent the email"* — they sound similar to a model but mean opposite things to the user. Anti-hallucination guardrail against confident misclaims.
- **No URLs, no markdown links, no `[[wikilinks]]`.** Three separate rules because three different ways the model can leak the internal structure. `[[wikilinks]]` are wiki-internal references that look weird in a chat reply.
- **Match the user's tone and length.** *"If they wrote 6 sloppy words, don't reply with 6 polished paragraphs."* Mismatched register is a giveaway that the assistant isn't actually listening.
- **Streaming support via `stream_delta` callback.** Token-by-token streaming halves perceived latency. The streaming branch and the single-shot branch are kept in parallel inside `run_l3_responder` so either mode works depending on the caller's needs.
- **Empty string on failure → caller falls back to draft.** No exception bubbles up to the user. *"On any failure, returns an empty string so the caller can fall back to the draft."* This is the right tradeoff: the main agent already produced something usable, and a failed rewrite shouldn't break the response.

## Evaluation

- **Verified manually** — the L3 Responder runs on every turn in production.
- **Confidence: medium-high (~75%)** — the rewrites are usually clean; failures are mostly around the topic-pivot rule (still occasionally over-corrects toward the prior topic) and the JSONL-preservation rule (rarely, the model rewrites JSONL fields when it shouldn't).
- **No automated tests** for: (a) JSONL byte-equality preservation, (b) absence of backend terminology in output, (c) topic-pivot adherence.
- **What it would take to know rigorously:** a labeled set of (draft, conversation tail, expected-final) triples; automated diff between input JSONL and output JSONL; regex check for forbidden terms ("wiki", "l3/", "tool", "index.md", "[[", etc.).

## Source

- File: [`src/wiki_v2_l3_responder.py`](https://github.com/viterAi/Knowledge-Agent/blob/main/src/wiki_v2_l3_responder.py) (333 lines)
- Module flag: `WIKI_V2_POST_AGENT_RESPONDER = True` controls whether the host runs this pass.
- Host: [`src/web_app.py`](https://github.com/viterAi/Knowledge-Agent/blob/main/src/web_app.py) — invokes after main agent's tool loop.
- Reads: `L2/chats/{stem}.md` (thread L1) via `_load_thread_l1`.
- App: **Knowledge Agent**
- Reusability: **reusable** — the "two-pass agent" pattern (tool-disciplined first pass → tone-matched rewrite) is generally useful. The Knowledge-Agent-specific parts are the L2 thread L1 input and the UI-JSONL preservation rule (which generalizes if your system also has structured-UI primitives). Lift out the prompt + the `run_l3_responder` function + the wrapping conventions; swap the thread L1 source for your equivalent.
- Dependencies: OpenAI-compatible client (OpenRouter), `_L3_SYSTEM` prompt, conversation history shape, optional Supabase Storage for thread L1 reads.
