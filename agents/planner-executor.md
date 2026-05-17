# Planner / Executor (Steve Agent)

## Purpose
The orchestration core of Steve Agent 2.0: every `POST /agent` request runs **one planner LLM call** that picks an intent / goal / skill / path, then **a hand-coded tool loop** in which the executor LLM keeps choosing tools until it calls `end_conversation`. When the executor calls `parallel_agents`, the planner intercepts and dispatches each sub-job to a sub-agent via a `ThreadPoolExecutor` with `ContextVar` propagation.

Plain language: one trip through the planner picks **what to do**; the tool loop **does it**, calling tools one at a time, with Gemini-specific quirks compensated for at every step. Sub-agents exist only inside `parallel_agents` and use a separate, narrower tool binding.

## Skills and tools it draws on
- **Skills:** any skill in the Markdown skills system ([`/skills/`](../skills/)) — the planner picks one or more skill ids in its JSON output, and the executor's system prompt is built to instruct the LLM to follow those skills to the letter. Loaded via the `get_skill` tool when full text is needed (the planner gets short skill descriptions; the executor loads bodies).
- **Tools (main agent — scope `agent`/`both`):** `get_current_time`, `add`, `multiply`, `write`, `me`, `end_conversation`, `get_skill`, `parse_pdf_content`, `query_db_for_matches`, `get_file_count_from_request`, `parallel_agents`, `parse_file`, `xero_post_invoice`, plus reconciliation tools (`get_file`, `get_contact_id_by_name`, `compare_invoices_with_db`, `export_reconciliation_to_excel`).
- **Sub-agents:** `parallel_agents` dispatches to `run_subagent_in_thread`, which runs `run_subagent` with the **subagent** tool binding (`scope` = `subagent` or `both`). Sub-agents terminate via `end_of_subagents` (which they alone can call).
- **Other agents it invokes:** none — this is the top of the agent tree for Steve.

## How it decides what to do

| Phase | Decision-maker | Where |
|-------|---------------|-------|
| Plan | LLM (one call) | `_build_planner_messages` → `llm.invoke(messages)` → JSON parsed via `AgentStrategy` Pydantic schema (intent / goal / chance / skill_id / skills / path). |
| Tool loop | LLM via tool calls | `run_agent(MAX_TOOL_TURNS=50)` — each iteration: `llm_agent_tools.invoke(tool_messages)`, take **first** tool call, execute, append result, loop. |
| `parallel_agents` dispatch | Hard-coded | Inside the loop: when `tool_name == "parallel_agents"`, build futures from `tool_args["jobs"]` and submit each to a `ThreadPoolExecutor`. Sub-agents max 16 turns. |
| Loop termination | Hard-coded | Loop breaks when the LLM calls `end_conversation` — `reply = str(out)`. Otherwise 50-turn safety cap. |
| Sub-agent termination | Hard-coded | Each sub-agent breaks when it calls `end_of_subagents`. |

Code locations:
- Planner: [`agent/app/routes/agent.py:287-304`](https://github.com/ohrbot613/steve-agent-2.0/blob/main/agent/app/routes/agent.py#L287-L304)
- Tool loop: [`agent/app/routes/agent.py:352-470`](https://github.com/ohrbot613/steve-agent-2.0/blob/main/agent/app/routes/agent.py#L352-L470) (`run_agent`)
- `parallel_agents` dispatch: [`agent/app/routes/agent.py:424-452`](https://github.com/ohrbot613/steve-agent-2.0/blob/main/agent/app/routes/agent.py#L424-L452)
- Sub-agent loop: [`agent/app/routes/agent.py:472-587`](https://github.com/ohrbot613/steve-agent-2.0/blob/main/agent/app/routes/agent.py#L472-L587)
- ContextVar wrapper for sub-agents: [`agent/app/routes/agent.py:589-600`](https://github.com/ohrbot613/steve-agent-2.0/blob/main/agent/app/routes/agent.py#L589-L600)

## Where it's invoked from
- **Endpoint:** `POST /agent` (Flask Blueprint, `bp = Blueprint("agent", url_prefix="/agent")`).
- **Trigger:** the Node Steve server sends an Ed25519-signed body containing `signedPayload` (canonical JSON with prompt + agentFiles + teamId + threadId + userId + conversation history). The agent verifies the signature, parses the trusted payload, and runs planner → executor.
- **Untrusted fields ignored:** only fields parsed from `signedPayload` are trusted; client-supplied body fields outside the signature are not. This is the agent-side enforcement of the cross-service trust boundary.

## Prompt / definition

The agent **does not have a single static system prompt** — both the planner system prompt and the executor system prompt are **constructed per request**:

**Planner system prompt template** (built in `_build_planner_messages`):
```
{AGENT_IDENTITY}
---
You have access to these skills and tools. When the request clearly matches one or more skills,
set 'skill_id' (single match) and/or 'skills' (array of skill ids to use).

Skills:
{skills_text}   # list of `- {id}: {name} — {description}`

Tools:
{tools_text}    # list of `- {tool.name}: {tool.description}`

Answer the user query. In 'path', say which skill/tools and order. Output valid JSON only.
{parser.get_format_instructions()}   # AgentStrategy JSON schema
```

**Executor system prompt template** (built after planner runs):
```
{AGENT_IDENTITY}
---
## Plan
Plan — intent: {result.intent}. Goal: {result.goal}. Skills: {skills_used}. Path: {result.path}.

## MANDATORY: Follow the skill(s) and nothing else
These are the selected skills for this task: {skills_used}.
- Each skill is the sole source of truth for its instructions.
- You MUST follow each skill's instructions to the letter.
- !IMPORTANT: use the data from the skills to answer the user's question. And do not add or change the meaning.
- Do not add steps, skip steps, or do anything outside what the skill specifies.

## Attached files
- {filename1}
- {filename2}

## Tool use
- Use only the tools you are given.
- Do not ask the user for teamId, userId, or tenant ids; the server uses the authenticated request.
- When you have a final reply, you MUST call end_conversation(message='...'). Do not output plain text only.
- When calling a tool, reply with valid JSON only (no markdown).
{tool_call_parser.get_format_instructions()}   # ToolCallResponse JSON schema
```

**Sub-agent prompt template** (built per dispatched job):
```
{AGENT_IDENTITY}
---
## Your task (from main agent)
**Goal:** {job.job}
**Context:** {job.context}
**Success looks like:** {job.success}

## Tool use
- Use only the tools you are given.
- Do not ask for or invent teamId or userId; the server uses the authenticated request.
- When you have a final result, call end_of_subagents(summary='...') with a concise summary.
{tool_call_parser.get_format_instructions()}
```

## State and memory

**Within a session:**
- Full conversation history arrives in the signed payload (`trust["conversation"] | trust["messages"] | trust["history"]`).
- Planner sees the full history. Executor starts with only the planner's system message; it does not see the conversation history directly — only the **plan** distilled from it.
- Inside the loop, all `AIMessage` / `ToolMessage` / `HumanMessage` objects accumulate in `tool_messages` and are sent on every LLM call.
- Sub-agents start fresh — no shared history with the parent.

**Across sessions:**
- Persistence is **outside** this module: the Node server appends user/assistant turns to MongoDB chat threads. The agent does not write back to chat storage directly.
- ContextVars set per request (`team_id_var`, `thread_id_var`, `user_id_var`, `statement_refs_var`, `conversation_history_var`) and reset in `finally` blocks — no leakage between requests.

## Background / reasoning

- **Planner = single LLM call, executor = hand-coded loop.** This is the central architectural choice. A planner-then-do-it loop is simpler and more inspectable than a single end-to-end agent or a LangGraph state machine. The planner's output is a structured JSON object (validated by `AgentStrategy`), so the system prompt of the executor can be **mechanically constructed** from it — no agent-to-agent message passing required.
- **First-tool-call-only with explicit Gemini compatibility.** Gemini sometimes emits multiple tool calls per turn. The executor only runs the **first** call (`tool_calls[0]`) but must still emit a `ToolMessage` for **each** of the extra tool_call ids (Gemini errors otherwise). `_append_extra_tool_messages_for_gemini` returns a stub `{"ok": false, "error": "Only one tool call is processed per turn; this call was skipped."}` for each skipped one. This was named in the engagement report as a "problem solved in building it": *"Tool-call reliability with Gemini — built compatibility layer."*
- **`AIMessage` with matching tool_call id is mandatory before each `ToolMessage`.** Same Gemini/Google quirk. If the LLM returned `tool_calls`, the response object is appended directly. If we parsed a tool call out of `content` JSON (older models do this), an `AIMessage(content="", tool_calls=[{...}])` is **synthesized** so the next `ToolMessage` has a parent — otherwise Google rejects the message stream.
- **Nudge on no-tool turns.** If the LLM produces a turn with no tool call and no parseable tool JSON, the loop appends `HumanMessage("You did not call any tool. You must call a tool to respond.")` and continues. This was needed because Gemini sometimes ends with bare prose despite the explicit `end_conversation` requirement.
- **`MAX_TOOL_TURNS = 50` + sub-agent cap of 16.** Both are safety bounds against pathological loops. 50 is plenty for any normal multi-step skill (reconciliation typically uses 10-20). Sub-agent cap of 16 keeps parallel cost bounded.
- **Tool scope segregation (agent / subagent / both).** Defined in `TOOL_SCOPE` in `agent/app/tools/controllers/agents.py`. `end_conversation` is `agent`-only (sub-agents shouldn't terminate the user-facing conversation). `parallel_agents` is `agent`-only (no recursive parallel dispatch). `end_of_subagents` is `subagent`-only. Everything else is `both`. The scope is enforced at LLM tool binding (`llm_agent_tools` vs `llm_subagent_tools`).
- **`ContextVar` propagation through `ThreadPoolExecutor`.** Python's `ThreadPoolExecutor` doesn't propagate ContextVars by default. `run_subagent_in_thread` explicitly `.set()`s `team_id_var`, `thread_id_var`, `user_id_var`, `statement_refs_var` inside the thread and resets them in `finally`. This was the other named "problem solved": *"Parallel sub-agent coordination — `ThreadPoolExecutor` with correct `ContextVar` propagation across threads."*
- **Signature verification before any logic.** `verify_agent_body_signature` runs first; anything that fails returns 401 (or 503 if the public key isn't configured). After verification, only `signed_payload_str` is trusted — the rest of `request.json` is ignored. This is the agent-side trust boundary.
- **Server-side fallback for `teamId`.** If the signed payload doesn't carry one, falls back to `STEVE_TEAM_ID` env. Useful for local dev / single-team deployments; production payloads always include teamId.

## Evaluation

- **Verified manually** through end-to-end reconciliation runs.
- **Confidence: medium (~60-70%)** per the engagement report's reliability score for Steve Agent (planner/executor solid, but stub tools + Gemini quirks + no output validation = ~30% problematic). The planner-executor pattern itself is solid; failures usually come from downstream tool quality.
- **No automated tests** for: (a) Gemini multi-tool-call handling under load, (b) `parallel_agents` correctness when sub-agents fail, (c) loop termination under pathological model output, (d) ContextVar propagation correctness.
- **What it would take to know rigorously:** scripted load test with 100 reconciliation runs against known inputs; assertion that the workbook output matches an expected golden file; concurrency stress test for ContextVar isolation.

## Source

- Main file: [`agent/app/routes/agent.py`](https://github.com/ohrbot613/steve-agent-2.0/blob/main/agent/app/routes/agent.py) (631 lines)
- Tool registry / scoping: [`agent/app/tools/registry.py`](https://github.com/ohrbot613/steve-agent-2.0/blob/main/agent/app/tools/registry.py)
- LLM chain (OpenRouter binding): [`agent/app/llm/chain.py`](https://github.com/ohrbot613/steve-agent-2.0/blob/main/agent/app/llm/chain.py)
- Request signing: [`agent/app/auth/steve_request_verify.py`](https://github.com/ohrbot613/steve-agent-2.0/blob/main/agent/app/auth/steve_request_verify.py)
- ContextVars: [`agent/app/agent_request_context.py`](https://github.com/ohrbot613/steve-agent-2.0/blob/main/agent/app/agent_request_context.py)
- App: **Steve Agent 2.0**
- Reusability: **fully reusable** — the engagement report calls this out as the highest-value reusable piece. The planner-then-executor pattern, the Gemini compatibility layer, the parallel-sub-agent dispatch with ContextVar propagation, and the markdown skills system are all domain-agnostic. Lift out by copying `agent.py` + the tool registry + the skills loader; swap the tool list for the new project's tools.
- Dependencies: LangChain, Flask, Pydantic, OpenRouter (Gemini), ThreadPoolExecutor.
