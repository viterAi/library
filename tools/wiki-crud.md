# Wiki CRUD (Wiki v2 Tools)

## What it does
The full CRUD surface for the Knowledge Agent wiki, backed by per-org Supabase Storage keys under `{org_id}/...`. Exposes seven tools to the agent (`read_wiki`, `write_wiki`, `edit_wiki`, `rename_wiki_file`, `list_wiki`, `mkdir_wiki`, `rename_wiki_folder`), each enforcing per-org scoping, write-path allowlists by L-Theory layer, and automatic timestamp injection for L1 staging and L3 curated content.

## Where it's used / when it's called
- **App:** Knowledge Agent.
- **Callers:**
  - **Main wiki agent** ([`src/agents/wiki_agent.py`](https://github.com/viterAi/Knowledge-Agent/blob/main/src/agents/wiki_agent.py)) — read-only (uses `read_wiki`, `list_wiki`).
  - **L3 Writer agent** ([`src/wiki_l3_writer_agent.py`](https://github.com/viterAi/Knowledge-Agent/blob/main/src/wiki_l3_writer_agent.py)) — runs inside `wiki_v2_l3_writes_scope()`, can write to `l3/…` and root `index.md`.
  - **L2 thread reader / L3 responder** — read-only.
  - **Rewire agent** — broader write access during reconciliation runs.
- **Scope:** controlled by `_is_allowed_wiki_v2_write_key()` and the `_wiki_v2_allow_l3_writes` ContextVar.

## Inputs

Seven tool entry points, each with its own schema (full schemas in `SCHEMAS` list in source):

| Tool | Inputs | Description |
|------|--------|-------------|
| `read_wiki` | `path` | Read a wiki file. Reads work anywhere under `wiki/`. |
| `write_wiki` | `path`, `content` | Create or overwrite a wiki file (full body). Path must be in allowed write set for current scope. |
| `edit_wiki` | `path`, `old_string`, `new_string`, `replace_all?` | Substring patch. `old_string` must be non-empty and present. |
| `rename_wiki_file` | `old_path`, `new_path` | Rename / move a file. Both paths must be in allowed write set. |
| `list_wiki` | `directory?` | List file paths under wiki root or a subfolder. |
| `mkdir_wiki` | `path` | Create a virtual folder (writes a `.keep` marker). |
| `rename_wiki_folder` | `old_path`, `new_path` | Rename / move a folder (copies all files, deletes source). |

Paths are normalized: `wiki/people/jane.md`, `people/jane.md`, and `/people/jane.md` are all treated the same.

## Returns
- **Success:** `"OK: <message>"` for writes; file contents for reads; newline-separated paths for list.
- **Failure:** strings starting with `"ERROR: ..."` (e.g. `"ERROR: read failed: ..."`, `"ERROR: target path already exists"`, `"ERROR: under L3 Writer scope only l3/… and index.md are writable"`).

## Code
- File: [`src/tools/wiki_v2_tools.py`](https://github.com/viterAi/Knowledge-Agent/blob/main/src/tools/wiki_v2_tools.py) (670 lines)
- Key surfaces:
  - **Scope guard:** `wiki_v2_l3_writes_scope()` context manager (lines 24–31) — toggles `_wiki_v2_allow_l3_writes` ContextVar.
  - **Path normalization:** `_wiki_key_from_any()` (lines 46–53) — strips `wiki/` prefix, returns posix relative key.
  - **Write allowlist:** `_is_allowed_wiki_v2_write_key()` (lines 200–212) — L1, L2/chats, index.md by default; only l3/… and index.md inside L3 Writer scope.
  - **Timestamp injection:** `_ensure_l1_write_timestamp` (L1 staging), `_ensure_l3_index_write_timestamp` (L3 + root index), edit markers via `_insert_l3_index_edit_markers`.
  - **Object key construction:** `_object_key(org_id, key)` → `"{org_id}/<rel>"` — every Storage call is org-prefixed.
  - **Mutation sidecar:** each write emits an `append_wiki_mutation_sidecar(...)` audit row.

## Background / reasoning

- **Per-org Storage prefix is the multi-tenant boundary.** Every key the tool reads or writes is `"{org_id}/<path>"`. There is no path in the function signature where org id is optional — it comes from `get_wiki_context()` per request. This is the architectural enforcement of "org-based multi-tenancy" called out in the engagement report.
- **L-Theory layer policy is encoded in `_is_allowed_wiki_v2_write_key`.** The main chat agent must not write to `l3/…` (curated layer) because L3 is the responsibility of the **L3 Writer agent**, which runs in a `wiki_v2_l3_writes_scope()` block. The main agent gets `L1/…`, `L2/chats/…`, and `index.md`. This separation was the named "problem solved in building it" — see the engagement report: *"Main agent needs read-only wiki access (prevent corruption), but knowledge must be persisted."*
- **`ContextVar`-based scope flag.** `_wiki_v2_allow_l3_writes` is a ContextVar so it works correctly under concurrent requests and inside ThreadPoolExecutor sub-agents (which is critical because L3 Writer runs as a background task after the main turn finishes).
- **Timestamp HTML comments by layer.** L1 writes get `<!-- l1_written_at_utc: ... -->` and `<!-- l1_edited_at_utc: ... -->`. L3 / index writes get `<!-- l3_written_at_utc: ... -->` and `<!-- l3_edited_at_utc: ... -->` inserted near the patched region (not just EOF). This makes the audit trail visible inside the wiki itself, not only in sidecar logs.
- **Best-effort bucket/marker bootstrap.** `_ensure_bucket_and_org_root` tries to create the bucket and a `.org_root` marker; if it fails (user-key contexts often can't create buckets), it silently continues. This makes the tool work both in privileged-key contexts (service role) and end-user-key contexts.
- **Mutation sidecar on every write.** `append_wiki_mutation_sidecar(...)` records every successful mutation with `l3_writer_scope` set so the downstream history can be reconstructed. This is the audit substrate.

## Evaluation

- **Verified manually** — wiki CRUD has been exercised via real chat sessions, the L3 Writer agent, and the Rewire reconciliation flow.
- **Confidence: high (~85%)** — the tool is heavily used, error paths are explicit, the scope guard is clean.
- **No automated tests** for: (a) layer-write rejection under wrong scope, (b) Storage list pagination beyond 1000 rows per directory, (c) folder rename mid-flight failures (partial rename leaves orphaned files).
- **What it would take to know rigorously:** integration tests against a real Supabase project: write attempts from main scope vs L3 scope, large directory listing, concurrent writes from different request contexts.

## Source

- File: [`src/tools/wiki_v2_tools.py`](https://github.com/viterAi/Knowledge-Agent/blob/main/src/tools/wiki_v2_tools.py)
- Related: [`src/wiki_context.py`](https://github.com/viterAi/Knowledge-Agent/blob/main/src/wiki_context.py) (per-request org context), [`src/wiki_mutation_sidecar.py`](https://github.com/viterAi/Knowledge-Agent/blob/main/src/wiki_mutation_sidecar.py) (audit log).
- App: **Knowledge Agent**
- Reusability: **reusable** — the pattern (per-tenant Storage prefix, layer-aware write policy, ContextVar scope flags, timestamp injection, audit sidecar) generalizes to any tenant-scoped document store with a privileged-writer role.
- Dependencies: Supabase Python client, `contextvars`, `_wiki_v2_allow_l3_writes` ContextVar, `get_wiki_context()`, `append_wiki_mutation_sidecar()`.
