# Wiki Curation Pipeline (Multi-Agent Staging)

## What the workflow does end-to-end
The full per-turn pipeline in Knowledge Agent: every chat message triggers a staged sequence of agents that produces the user-facing reply, persists the L2 chat transcript, regenerates the L2 reader's guide, and curates the L3 layer of the wiki — all from a single user message. This is the **"multi-agent staging pipeline"** named in the engagement report as the central architectural decision.

## Trigger
User sends a chat message in a per-org Knowledge Agent thread. The FastAPI SSE endpoint runs the pipeline; tokens stream back as each stage produces output.

## Sequence of steps

| # | Step | Agent / tool | Notes |
|---|------|-------------|-------|
| 1 | Main agent runs read-only over the wiki | [`/agents/wiki-main-agent.md`](../agents/wiki-main-agent.md) | Reads `wiki/` content; emits draft reply with possible UI-JSONL blocks. **Cannot write to wiki.** |
| 2 | L3 Responder rewrites draft for the user | [`/agents/l3-responder.md`](../agents/l3-responder.md) | Single LLM call — strips backend language, handles topic pivots, preserves JSONL byte-for-byte, matches user tone. Streamed to client token-by-token. |
| 3 | Final reply persisted to L2 transcript | (server) | `L2/chats/{date}-{thread}.md` is server-maintained — append-only transcript of user + assistant turns. |
| 4 | L2 Reader regenerates the thread guide | [`/agents/l2-reader.md`](../agents/l2-reader.md) | Reads the **full** transcript + day's server log → writes `L2/chats/guide/{date}-{thread}.md` (full overwrite). |
| 5 | L3 Writer curates the wiki | [`/agents/l3-writer.md`](../agents/l3-writer.md) | Background turn. Reads the last user-assistant delta + thread context → writes / patches / renames under `l3/...` + `index.md`. Runs inside `wiki_v2_l3_writes_scope()` ContextVar. |

In narrative form: the **main agent is fast and safe** (read-only, focused on a good first draft). The **L3 Responder** makes the draft sound human. The **L2 Reader** keeps a friendly recap of the thread up to date. The **L3 Writer** is where durable knowledge gets persisted — but it runs after the user has already seen the reply, so it can't slow down the visible response or corrupt anything mid-conversation.

## Code
- Host orchestration: [`src/web_app.py`](https://github.com/viterAi/Knowledge-Agent/blob/main/src/web_app.py)
- Per-agent files in `/agents/` (linked above).

## Reliability

- **Guardrails:** read-only main agent + scoped L3 Writer is itself the biggest guardrail (no mid-conversation wiki corruption). UI-JSONL preservation in the L3 Responder. Tool allowlist on L2 Reader (only `mkdir_wiki` + `write_wiki`).
- **Retries / fallbacks:**
  - L3 Responder failure → return `""`, host falls back to the main agent's draft.
  - L2 Reader bounded at `L2_MAX_TOOL_ROUNDS = 12` rounds; post-loop file-existence check surfaces silent failures.
  - L3 Writer can decide to skip persistence on purely ephemeral turns ("default to persisting" rule).
- **Where errors surface:** each agent has its own error path. L3 Writer failures are silent in the user-facing flow (curation is non-blocking).
- **Engagement report flags:** *"L3 Writer failures silent. Wiki curation varies (duplicates, missed cross-refs)."*

## Background / reasoning

- **Separation of concerns is the central architectural decision.** Per the engagement report: *"Multi-agent orchestration with separation of concerns. Main agent needs read-only wiki access (prevent corruption), but knowledge must be persisted. Built a multi-agent staging pipeline: Main (read-only) → L3 Responder (rewrite reply) → L2 transcript → L3 Writer (background wiki curation) → L2 Reader (human-readable recap). Coordinating these without stepping on each other was the hardest part."*
- **Why each agent exists** (one-line each):
  - **Main agent:** be fast and safe. Read-only. Produce a good first draft.
  - **L3 Responder:** translate draft → human. Topic pivots, tone matching, no backend language.
  - **L2 Reader:** keep the thread guide fresh. Full overwrite each turn — drift impossible.
  - **L3 Writer:** persist the durable layer. Background. Wiki-link-aware. Default to persisting.
- **L2 Reader after L3 Responder, not before.** The L2 reader uses the final (responder-rewritten) reply that's already been written to the transcript. Earlier ordering had it read the main agent's draft, which produced different tone in the guide vs in the chat.
- **L3 Writer last, in background.** Lets the user-visible flow complete without waiting for curation. The wiki gets the changes a few seconds later — acceptable because the user can't see `l3/` directly.

## Evaluation

- **Verified in production** — Knowledge Agent runs this pipeline every turn at https://knowledge-agent-production-f2da.up.railway.app.
- **Confidence: ~75-80%** per the engagement report. Main chat flow reliable; L3 curation variable.
- **No automated tests** for the full pipeline.
- **What it would take to know rigorously:** synthetic chat sessions with expected outputs at each stage (draft, final reply, L2 guide, L3 changes); automated diff against expectations.

## Source

- Host: [`src/web_app.py`](https://github.com/viterAi/Knowledge-Agent/blob/main/src/web_app.py)
- Agents: [`wiki-main-agent`](../agents/wiki-main-agent.md), [`l3-responder`](../agents/l3-responder.md), [`l2-reader`](../agents/l2-reader.md), [`l3-writer`](../agents/l3-writer.md)
- App: **Knowledge Agent**
- Reusability: **reusable** — the engagement report names the multi-agent staging pipeline as a reusable pattern (`Medium` lift-out cost). Generic substrate for any chat system that needs to balance fast user-facing replies against durable knowledge persistence.
