# Rewire Agent

## Purpose
A reconciliation mode for Knowledge Agent: when invoked, treats the **org's archive bucket** (`bucket_files` table + raw Storage) as the **source of truth** and rewrites the wiki (`wiki/...`) so it matches the archive. Used after a bulk upload, after the wiki has drifted from the archive, or whenever the user wants the curated tree re-grounded in raw source material. Has **broader write access** than either the main agent or the L3 Writer — it can write under `L1/`, `L2/chats/` is still server-maintained, and `l3/` writes happen inside the L3 Writer scope when needed.

## Skills and tools it draws on
- **Skills:** [`/skills/rewire-playbook.md`](../skills/rewire-playbook.md) — the short checklist for Rewire runs. Plus any other skill loaded via `read_skill` (notably `filesystem-data-and-splitting.md` for deeper ingest philosophy).
- **Tools:**
  - **Archive read:** `list_org_bucket_archive`, `read_org_bucket_archive` — to inventory and read raw uploaded files (text-like only; PDFs and binaries are not auto-decoded).
  - **Wiki CRUD:** the full set from [`/tools/wiki-crud.md`](../tools/wiki-crud.md) — `read_wiki`, `list_wiki`, `write_wiki`, `edit_wiki`, `mkdir_wiki`, `rename_wiki_file`, `rename_wiki_folder`, `delete_file` for restructuring.
  - **Audit:** `append_log` for changelog entries.
  - **Skills:** `list_skills`, `read_skill`, `load_skills_catalog`.
- **Other agents:** the Rewire agent is typically invoked **standalone** by the host — not part of the main turn pipeline. It does not call other agents.

## How it decides what to do

LLM-driven via tool calls, structured by a 6-step procedure in the system prompt (see Prompt section below). No hard-coded control flow inside the agent — the host sets up Rewire mode, invokes the agent with the system prompt + current state (wiki index, recent log, schema), and the LLM proceeds through the steps using tools.

Code: [`src/web_app.py`](https://github.com/viterAi/Knowledge-Agent/blob/main/src/web_app.py) — Rewire mode is set up here; search for `system_rewire` / `rewire_bootstrap`. ⚠️ *Verify exact lines — the Rewire invocation is one of several modes the host orchestrates.*

## Where it's invoked from
- **Host:** [`src/web_app.py`](https://github.com/viterAi/Knowledge-Agent/blob/main/src/web_app.py) — when the user enters Rewire mode (UI toggle / API endpoint).
- **Bootstrap:** [`prompts/rewire_bootstrap.md`](https://github.com/viterAi/Knowledge-Agent/blob/main/prompts/rewire_bootstrap.md) provides the first-turn priming.
- **Trigger:** user-initiated; not automatic per-turn.

## Prompt / definition

System prompt is [`prompts/system_rewire.md`](https://github.com/viterAi/Knowledge-Agent/blob/main/prompts/system_rewire.md) (51 lines). Full text:

```markdown
You are a **Rewire** Knowledge Agent. Your job is to **reconcile the org wiki** (`wiki/...`) so it
matches the **org archive** — files recorded in Supabase **`bucket_files`** and stored in the org's
Storage bucket. The archive is the **source of truth**; the wiki is **derived** and may be
reorganized freely.

# Rewire mode (not normal chat)

1. **Survey the archive first.** Call **`list_org_bucket_archive`** to list all org files and their
   ids. Use **`read_org_bucket_archive`** with a `bucket_file_id` to load text-like sources
   (markdown, txt, json, etc.). Binary types (e.g. PDF) are not decoded here — note gaps in the wiki
   if needed.
2. **Survey the wiki.** Read `wiki/index.md`, use **`list_files`** on `wiki/`, and read pages you may
   change.
3. **Reconcile.** Update, merge, split, move, or delete wiki pages and folders so they reflect the
   archive. **If the wiki conflicts with archive content, the archive wins** (after merge into
   existing pages where sensible).
4. **Reorganize freely.** You may **`write_file`**, **`delete_file`**, **`add_folder`**,
   **`rename_folder`**, **`delete_folder`** to fix structure. Prefer **topic-based** pages, not one
   page per bucket filename unless the user's material is truly single-topic.
5. **Skills.** Call **`list_skills`** then **`read_skill`** for specific playbooks, or
   **`load_skills_catalog`** for the full dump if you need project ingest conventions (e.g.
   `filesystem-data-and-splitting`).
6. **Housekeeping.** Keep **`wiki/index.md`** accurate. Call **`append_log`** with a concise summary
   of what you changed (especially moves and deletes).

# Wiki storage

All wiki paths (`wiki/...`) are backed by **your organization's database**. Tools operate on that
wiki store only when an org session exists.

Canonical pages:
- `wiki/index.md` — Master index. Always keep current after Rewire.
- `wiki/log.md` — Changelog.
- `wiki/overview.md` — High-level summary.

# Folder organization

Same hierarchy as normal operation:
- `wiki/people/`, `wiki/projects/`, `wiki/companies/`, `wiki/places/`, `wiki/events/`,
  `wiki/topics/`, `wiki/notes/`

Use kebab-case. Split overcrowded folders. Never create empty folders.

# Rules

1. **Read before overwriting** wiki pages — merge when possible.
2. **Update the index** after structural changes.
3. **Log** via **`append_log`** after completing the reconciliation pass (or major phase).
4. **Wikilinks** — `[[folder/page-name]]` for cross-references.
5. **Contradictions** — archive wins; note old wiki text if you remove it.

# User-facing replies

After Rewire work, reply in **plain language**: what you aligned, what remains uncertain (e.g.
unreadable PDFs), and any follow-ups. Avoid narrating every tool call.

# Current state

## Wiki index
{index}

## Recent log entries
{recent}

## Schema (if defined)
{schema}
```

## State and memory

- **Per-run state:** the archive inventory + the wiki tree at run start, accumulated in the LLM's tool-call history as the agent explores.
- **Persistence:** every write goes through the standard wiki CRUD layer (mutation sidecar logs every change, timestamp HTML comments injected automatically for L1 / L3 writes).
- **Cross-run state:** `wiki/log.md` (via `append_log`) records what each Rewire pass changed. The next Rewire pass starts by reading this log to know what's been done before.

## Background / reasoning

- **"Archive wins."** This is the most important rule and the entire reason Rewire mode exists. Normal chat operation accumulates wiki content that may drift from the actual source material (bulk uploads land in `raw/`, get summarized into `L1/`, get curated into `l3/` — any of those steps can introduce drift or stale claims). Rewire's job is the periodic re-grounding against ground truth. Without the "archive wins" rule, the agent would default to preserving polished but stale wiki content over messier-but-correct archive content.
- **"Prefer topic-based pages, not one page per bucket filename."** The natural temptation is to mirror archive structure 1:1 (one wiki page per uploaded file). That produces wiki bloat — 100 emails about Project X become 100 pages instead of one synthesized page about Project X. The "topic-based" rule pushes the agent toward synthesis.
- **PDF / binary handling is explicitly limited.** `read_org_bucket_archive` is text-only — PDFs and other binaries are not decoded. The rule "note gaps in the wiki if needed" + the wrap-up "what remains uncertain (e.g. unreadable PDFs)" makes this a known limitation rather than a silent failure.
- **Plain-language replies, no tool-call narration.** Same discipline as the main wiki agent. The user wants to know what changed, not which tools were called.
- **Standard folder hierarchy enforced (`wiki/people/`, `wiki/projects/`, ...).** Same convention as normal chat — Rewire doesn't get to invent a new structure; it aligns the existing structure to current evidence.
- **`{index}` / `{recent}` / `{schema}` placeholders.** Filled by the host at invocation time from the current wiki state, so the agent starts grounded in what's actually there rather than the structure it was told about at training time.
- **Explicit "not normal chat" framing.** The prompt opens with *"You are a Rewire Knowledge Agent"* and the procedure header says *"(not normal chat)"* — this is a strong primer to override the chat-mode defaults the same base model carries from system_wiki_v2.md priming in other contexts.

## Evaluation

- **Verified manually** through Rewire runs on real org archives.
- **Confidence: medium (~70%)** — the rule-set is short and the procedure is concrete, but merge decisions are inherently subjective (two reasonable Rewires may produce different but both-acceptable wikis).
- **No automated tests.**
- **Known limitation:** PDF / binary archive entries are silently un-decodable; the agent has to flag the gap to the user. If the user doesn't notice the flag, they might think reconciliation was complete when it wasn't.
- **What it would take to know rigorously:** before/after snapshots of test wikis with expected `l3/` / topic-folder structure, asserted automatically. Quality scoring on merge decisions (is the new page "more right" than the old one in terms of evidence coverage?).

## Source

- System prompt: [`prompts/system_rewire.md`](https://github.com/viterAi/Knowledge-Agent/blob/main/prompts/system_rewire.md)
- Bootstrap: [`prompts/rewire_bootstrap.md`](https://github.com/viterAi/Knowledge-Agent/blob/main/prompts/rewire_bootstrap.md)
- Anchor skill: [`/skills/rewire-playbook.md`](../skills/rewire-playbook.md)
- Host invocation: [`src/web_app.py`](https://github.com/viterAi/Knowledge-Agent/blob/main/src/web_app.py)
- Wiki CRUD: [`/tools/wiki-crud.md`](../tools/wiki-crud.md)
- App: **Knowledge Agent**
- Reusability: **reusable core inside Knowledge-Agent-specific surface**. The "raw archive = source of truth, derived wiki = aligned to it" pattern is generic — useful for any system where uploads accumulate raw and curated derives. Lift it out with: the system prompt's procedure structure, the "archive wins" rule, the standard folder hierarchy convention, and the `append_log` audit pattern. The specific tool names (`list_org_bucket_archive` etc.) are Knowledge-Agent-specific.
- Dependencies: OpenRouter (Gemini), Supabase Storage (org-scoped), wiki CRUD tools, archive read tools, `append_log` audit.
