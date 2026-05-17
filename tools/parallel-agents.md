# Parallel Agents

## What it does
Declares the `parallel_agents` tool that the planner/main agent calls when it wants to run multiple independent sub-jobs in parallel — e.g. one summary per file, one reconciliation check per invoice. Each job carries its own goal, rich context, and a "success" definition. The planner intercepts the tool call and dispatches each job to a sub-agent via a `ThreadPoolExecutor`, with `ContextVar` propagation so per-request state (team id, user id, signing keys) survives the thread boundary.

## Where it's used / when it's called
- **App:** Steve Agent 2.0.
- **Callers:** the main planner/executor agent loop ([`agent/app/routes/agent.py`](https://github.com/ohrbot613/steve-agent-2.0/blob/main/agent/app/routes/agent.py)) when the LLM decides multiple jobs can run concurrently.
- **Concrete trigger:** the invoice-reconciliation skill ([`/skills/invoice-reconciliation.md`](../skills/invoice-reconciliation.md)) explicitly tells the agent to use `parallel_agents` when a statement has many invoice rows, so each row gets reconciled by a sub-agent.
- **Scope:** `"agent"` only (not exposed to sub-agents — sub-agents shouldn't recursively spawn more sub-agents).

## Inputs
| Name | Type | Required | Notes |
|------|------|----------|-------|
| `jobs` | string (JSON array as string) | yes | Array of job objects. Each job: `{"job": "<goal>", "context": "<full context including user intent, file/item id, output format expectations, prior findings>", "success": "<what counts as done>"}`. |

The docstring explicitly requires **rich context per job** — the planner does not implicitly share the parent conversation with sub-agents, so each job must be self-contained.

## Returns
- **At the declaration site** (`agents.py`): returns `json.dumps(arr)` — the input array, unchanged. This is a stub; the actual sub-agent dispatch is performed by the planner around the tool call.
- **At the planner layer:** an aggregated result containing each sub-agent's `end_of_subagents` summary, merged in the order the parent expects.

## Code
- Tool declaration (LangChain `@tool`-decorated): [`agent/app/tools/controllers/agents.py:158-169`](https://github.com/ohrbot613/steve-agent-2.0/blob/main/agent/app/tools/controllers/agents.py#L158-L169)
- Sub-agent terminator tool (called by each sub-agent at the end): `end_of_subagents` ([`agent/app/tools/controllers/agents.py:172-175`](https://github.com/ohrbot613/steve-agent-2.0/blob/main/agent/app/tools/controllers/agents.py#L172-L175)) — scope: `"subagent"`.
- Orchestration (ThreadPoolExecutor + ContextVar propagation): in the planner/executor at [`agent/app/routes/agent.py`](https://github.com/ohrbot613/steve-agent-2.0/blob/main/agent/app/routes/agent.py). ⚠️ *Verify exact lines — the orchestration code is not in `agents.py` itself.*

```python
@tool
def parallel_agents(jobs: str) -> str:
    """Use this when you need to do multiple jobs at once. Run several independent tasks in parallel
    (e.g. one summary per file, one check per invoice). Input is a JSON array of job objects.
    Each job must have: "job" (goal for this task), "context" (give a big context so the subagent knows what's
    going on—include user intent, which file or item this job is for, how the user wants output, and any relevant rules or prior findings),
     "success" (what counts as done, e.g. "3-sentence summary"). Always pass rich, detailed context so the subagent can work correctly.
    """
    import json
    arr = json.loads(jobs)
    return json.dumps(arr)
```

## Background / reasoning

- **The tool docstring is itself the prompt.** Because LangChain feeds tool docstrings to the model as the tool's "description," the verbose instructions about job context are doing prompt-engineering work, not Python work. They're trying to prevent the most common failure: the model spawning sub-agents with shallow context, then sub-agents asking the user clarifying questions through the sub-agent channel (which doesn't exist).
- **"`success` field" forces a definition of done.** Without it, sub-agents drift — they keep working or stop prematurely. Naming success at dispatch time gives the sub-agent's `end_of_subagents` call a clear target.
- **Decoupled declaration from execution.** The declaration is just `json.loads → json.dumps` — the real work is done by the planner intercepting the call. This split makes the tool work cleanly inside LangChain's tool-binding (which expects a callable) while keeping the executor's parallel logic centralized.
- **`ContextVar` propagation.** Python's `ThreadPoolExecutor` does not propagate `ContextVar`s by default. The Steve Agent code had to explicitly capture and replay context at thread boundaries — this was one of the named "problems solved in building it" in the engagement report (`team_id`, `thread_id`, signing keys all live in `ContextVar`s).
- **Sub-agent scope segregation.** `parallel_agents` scope is `"agent"` (main only), `end_of_subagents` scope is `"subagent"` only. This prevents recursive sub-agent dispatch (which would explode resource use) and keeps the main agent from accidentally calling the sub-agent terminator.

## Evaluation

- **Verified manually** — multi-invoice statements have been reconciled successfully via parallel dispatch.
- **No automated tests** for thread-safety / `ContextVar` propagation under concurrent load.
- **Confidence:** medium (~70%) — the pattern works in normal use, but high-concurrency edge cases (many parallel jobs, slow sub-agents, mid-flight cancellations) are not stress-tested.
- **What it would take to know rigorously:** a load test that dispatches 50+ parallel jobs and asserts (a) all jobs complete, (b) `ContextVar`s in each sub-agent match the expected per-request value, (c) results merge in dispatch order.

## Source

- Tool declaration: [`agent/app/tools/controllers/agents.py`](https://github.com/ohrbot613/steve-agent-2.0/blob/main/agent/app/tools/controllers/agents.py)
- Orchestration site: [`agent/app/routes/agent.py`](https://github.com/ohrbot613/steve-agent-2.0/blob/main/agent/app/routes/agent.py)
- Tool registry / scoping: [`agent/app/tools/registry.py`](https://github.com/ohrbot613/steve-agent-2.0/blob/main/agent/app/tools/registry.py)
- App: **Steve Agent 2.0**
- Reusability: **reusable** — the "parallel sub-agents with rich per-job context + thread-safe context propagation" pattern is fully domain-agnostic. Lift it out by copying the tool declaration, the planner-side interception, and the `ContextVar` propagation helpers.
- Dependencies: LangChain (`langchain_core.tools.tool`), Python `concurrent.futures.ThreadPoolExecutor`, `contextvars`.
