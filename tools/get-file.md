# Get File

## What it does
Loads a file's extracted text content by `file_id` (a UUID listed in the "Attached files" section of the signed prompt). The Python agent calls the Node server's `/internal/agent-files/parse` endpoint over HTTP with an HMAC signature; the Node side validates the team scope + file id, runs the server-side parse pipeline (which handles PDFs, images, text extraction), and returns the extracted content.

## Where it's used / when it's called
- **App:** Steve Agent 2.0.
- **Callers:** invoice-reconciliation skill (Step 1: "Read content with `get_file`"), and any other skill that needs to read an uploaded file by id.
- **Scope:** `"both"` — main agent and sub-agents may call it.

## Inputs
| Name | Type | Required | Notes |
|------|------|----------|-------|
| `file_id` | string | yes | UUID identifying an uploaded file. Must be one of the ids listed in the **Attached files** block of the signed prompt — the agent must not invent or guess ids. Paths, URLs, and filenames are explicitly rejected. |

## Returns
- **Success:** the extracted text content of the file, as a string.
- **Failure modes (each returned as a plain string starting with `Error:`):**
  - `Error: file_id is required.`
  - `Error: missing team context (server must set team id for this request).`
  - `Error: STEVE_AGENT_INTERNAL_SECRET is not configured on the agent.`
  - `Error: request to internal agent-files failed: <exception>`
  - `Error: file not found or not accessible for this team.` (HTTP 404)
  - `Error: invalid JSON from server (HTTP <code>). <body preview>`
  - `Error: server returned no file results.`
  - `Error: server returned no content.`

## Code
- File: [`agent/app/tools/controllers/files.py`](https://github.com/ohrbot613/steve-agent-2.0/blob/main/agent/app/tools/controllers/files.py)
- Key function: `get_file(file_id: str) -> str` (lines 22–83)

```python
@tool
def get_file(file_id: str) -> str:
    """
    Load a file by file_id (UUID from Attached files in the signed prompt).
    Calls Node with HMAC (STEVE_AGENT_INTERNAL_SECRET); the server checks team + file id.
    Input: file_id only (no paths or URLs).
    Output: extracted text from the server parse pipeline, or a plain error line.
    """
    # ... HMAC header construction via sign_internal_agent_headers ...
    # ... POST to {STEVE_SERVER_BASE_URL}/internal/agent-files/parse ...
    # ... return data["files"][0]["content"] ...
```

## Background / reasoning

- **HMAC-signed cross-service call.** The Node server is the system of record for uploaded files. The Python agent must not access them directly — it has no filesystem path to them anyway, since the parse pipeline (PDF/image extraction) lives on Node. Every fetch is signed with `STEVE_AGENT_INTERNAL_SECRET` so the server can confirm the request actually came from the agent process and not a third party who guessed the URL. This is part of the engagement report's "Ed25519 signed payloads (Node → Python), HMAC internal endpoints" security posture.
- **Team-scoped at the server.** The signature carries the team id; the server confirms the file id belongs to that team before parsing. This is the enforcement point for multi-tenant isolation — the agent cannot read another team's files even if it guessed a valid file id.
- **"`file_id` only — no paths or URLs."** Earlier iterations had the agent passing paths like `/uploads/xyz.pdf`; this opened a path-traversal / file-id-spoofing surface. Restricting to UUIDs from the attached-files manifest closes that.
- **Explicit, parseable error strings.** Every error path returns a string that starts with `Error:` so the model can detect failure and react (ask the user, retry, etc.) without parsing JSON. This is the consistent pattern across Steve's Python tools.
- **Timeout split:** the request uses `(OPENROUTER_CONNECT_TIMEOUT, STEVE_PARSE_VIA_AI_READ_TIMEOUT)` — a short connect timeout but a long read timeout, because the server-side parse can include OCR / vision which takes seconds.

## Evaluation

- **Verified manually** — files are loaded successfully by reconciliation runs.
- **No automated tests** for the failure-path strings (does each error path return the documented prefix?).
- **Confidence:** medium-high (~75%) — the function is small, the failure modes are explicit, and the cross-service contract is well-defined.
- **What it would take to know rigorously:** integration tests with a stub Node server that exercises each branch (404, 5xx, invalid JSON, missing content, valid response) and asserts the agent gets the expected string prefix.

## Source

- File: [`agent/app/tools/controllers/files.py`](https://github.com/ohrbot613/steve-agent-2.0/blob/main/agent/app/tools/controllers/files.py)
- Signing helper: [`agent/app/agent_internal_sign.py`](https://github.com/ohrbot613/steve-agent-2.0/blob/main/agent/app/agent_internal_sign.py)
- Server endpoint: `POST /internal/agent-files/parse` on the Node server
- App: **Steve Agent 2.0**
- Reusability: **reusable core inside Steve-specific surface** — the pattern (HMAC-signed cross-service file fetch with explicit error strings) is generic. Swap the URL, secret, and team-context source for the new system and the rest works as-is.
- Dependencies: `requests`, LangChain tool decorator, `STEVE_SERVER_BASE_URL`, `STEVE_AGENT_INTERNAL_SECRET`, `team_id_var` ContextVar.
