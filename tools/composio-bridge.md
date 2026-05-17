# Composio Bridge

## What it does
The integration layer between Knowledge Agent (and Vita) and the Composio SDK — Composio is the OAuth + tool-router service that exposes Gmail, Outlook, Calendar, GitHub, Linear, and other third-party APIs as a uniform tool surface. The bridge:
1. Discovers connected accounts (Gmail mailboxes, Outlook UPNs, etc.) and resolves their display identity, including extracting email addresses from id-token JWTs when the connected-account payload doesn't surface them directly.
2. Merges Composio tool specs with the agent's local tool list so the LLM sees a unified tool catalog.
3. Routes tool calls correctly — Composio **meta** tools (`COMPOSIO_*`) go to the `execute_meta` endpoint, **app** tools go to `execute`.
4. Applies an optional allowlist (`COMPOSIO_TOOL_ALLOWLIST`) when set; otherwise exposes all session tools.

## Where it's used / when it's called
- **App:** Knowledge Agent (primary user); Vita uses Composio too via [`@composio/core`](https://github.com/viterAi/vita) (TypeScript) — not this Python bridge.
- **Callers:**
  - **Main wiki agent** ([`src/agents/wiki_agent.py`](https://github.com/viterAi/Knowledge-Agent/blob/main/src/agents/wiki_agent.py)) — merges Composio tools with the wiki v2 toolset.
  - **API routes** for the connections panel — list / refresh / disconnect Composio accounts.
- **Scope:** primarily server-side; agent-side calls go through the merged tool list.

## Inputs
The module exposes many functions; the agent-facing surface is the **Composio tool catalog** (filtered through `composio_tool_allowed` / `filter_composio_tool_specs`) and the **execute** / **execute_meta** entry points. Per-call inputs follow the Composio SDK's shape — tool name + arguments object.

Connection-resolution functions take connected-account payload dicts from Composio's list/retrieve endpoints.

## Returns
- **Tool specs:** OpenAI-tool-compatible JSON schemas with `name`, `description`, `parameters` — passed straight to the LLM.
- **Execute results:** the raw JSON payload returned by Composio for the underlying integration (Gmail send result, GitHub issue create response, etc.).
- **Connection list:** array of resolved connections — each with display name, email (resolved from headers, id-token JWT, or fallback), provider, status.

## Code
- File: [`src/composio_bridge.py`](https://github.com/viterAi/Knowledge-Agent/blob/main/src/composio_bridge.py) (956 lines)
- Companion policy: [`src/composio_tool_policy.py`](https://github.com/viterAi/Knowledge-Agent/blob/main/src/composio_tool_policy.py) (`composio_tool_allowed`, `filter_composio_tool_specs`).
- Notable helpers:
  - `_email_from_jwt_payload(jwt)` — decodes id-token claims (no signature verification — the JWT is trusted because it came from an authenticated Composio connection) to extract `email` / `upn` / `preferred_username`.
  - `_email_from_jwt_in_tree(obj)` — recursively walks connected-account payloads for any JWT-shaped string (`eyJ...` with two dots) and tries to extract a mailbox from its claims. Skips `access_token` / `refresh_token` keys to avoid trying to decode those.
  - `_composio_cli_log(...)` — JSON-line stderr logs gated by `COMPOSIO_LOG_CONNECTIONS=1`.
  - `composio_connections_deep_lookup_enabled()` — env-gated flag for the slower lookup mode that does extra API calls to resolve identity.

## Background / reasoning

- **Composio is a single tool-router for multiple OAuth integrations.** Knowledge Agent and Vita each connect to ~5 services (Gmail, Outlook, Calendar, GitHub, Linear). Without Composio, each integration is its own OAuth flow, refresh-token storage, and SDK. The bridge accepts that surface area cost in exchange for the same code path connecting all 5 services.
- **Meta vs app tools have different endpoints.** This was a real footgun — calling `COMPOSIO_LIST_CONNECTIONS` (a meta tool) through the regular `execute` endpoint silently fails. The bridge centralizes the dispatch so this can't be wrong at the agent layer.
- **Mailbox identity extraction from JWTs is necessary.** Composio's connected-account list doesn't always surface the user's email directly — for Outlook/Microsoft accounts in particular, the email is buried inside an id-token JWT claim. The agent needs the display identity to render "Connected as you@company.com" in the UI. The recursive JWT walk handles the case where the email isn't at any predictable top-level key.
- **No signature verification on JWT decoding.** The id-token came over an authenticated channel from Composio, which already authenticated it during the OAuth handshake. Re-verifying inside the agent process adds complexity for no security gain — the trust boundary is the Composio API connection, not the JWT itself. **This is a conscious choice, not a bug.**
- **Allowlist is optional but recommended for production.** `COMPOSIO_TOOL_ALLOWLIST` lets ops restrict which Composio tools the LLM can see — without it, every session tool is exposed and the LLM has more attack surface (e.g. it could decide to delete inbox folders if the Gmail connection has the right scopes). Default-off is for development friction; production should set it.
- **`COMPOSIO_LOG_CONNECTIONS=1` exists because connection resolution is fiddly.** The JWT walk, the multiple email-key fallbacks, the optional deep-lookup mode — debugging connection display issues without logs was painful. Logs are JSON-line so they're greppable and structured; tokens are scrubbed before logging.

## Evaluation

- **Verified manually** — connections (Gmail, Outlook, Calendar, GitHub, Linear) have been wired up, listed, and used in chat sessions.
- **Confidence: medium (~70%)** — the happy paths work; edge cases (revoked tokens mid-session, JWT key rotation, Composio API outages) are not stress-tested. JWT decoding has explicit exception handling for malformed/padding cases.
- **No automated tests.**
- **What it would take to know rigorously:** integration tests with mocked Composio responses covering (a) each provider's typical connected-account shape, (b) each known mailbox-resolution path (top-level key vs JWT claim), (c) meta-vs-app dispatch correctness, (d) allowlist filtering.

## Source

- File: [`src/composio_bridge.py`](https://github.com/viterAi/Knowledge-Agent/blob/main/src/composio_bridge.py)
- Policy: [`src/composio_tool_policy.py`](https://github.com/viterAi/Knowledge-Agent/blob/main/src/composio_tool_policy.py)
- Composio Python SDK: `composio_client` package
- App: **Knowledge Agent** (primary). Vita uses the TypeScript Composio SDK separately.
- Reusability: **reusable** — directly portable to any agent that needs a unified OAuth-tool surface across Gmail/Outlook/Calendar/GitHub/Linear/etc. The JWT mailbox-extraction logic, the meta-vs-app dispatch helper, and the allowlist filter are all generic.
- Dependencies: `composio_client` SDK, `COMPOSIO_API_KEY` env, optional `COMPOSIO_TOOL_ALLOWLIST` / `COMPOSIO_LOG_CONNECTIONS` / `COMPOSIO_CONNECTIONS_DEEP_LOOKUP` env vars.
