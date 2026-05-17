# L3 Writer

## Purpose
A **background wiki curator** that runs **after** the main chat agent finishes a turn. The user does not see its output directly — its job is to write the durable, curated layer (`l3/` and root `index.md`) into the Supabase-backed wiki, based on the last user-assistant turn plus thread context. It enforces "one topic per page," maintains `[[wikilinks]]` between related pages, and handles structural moves (renames, splits, folder creation) so the curated tree stays clean.

## Skills and tools it draws on
- **Skills:** the **rewire-playbook** ([`/skills/rewire-playbook.md`](../skills/rewire-playbook.md)) is always loaded as the anchor playbook (the `__REPO_SKILLS_PLAYBOOK__` placeholder in its system prompt). Other skills are loaded on demand via `read_skill`.
- **Tools:** wiki CRUD ([`/tools/wiki-crud.md`](../tools/wiki-crud.md)) — `read_wiki`, `write_wiki`, `edit_wiki`, `list_wiki`, `mkdir_wiki`, `rename_wiki_file`, `rename_wiki_folder` — plus `list_skills`, `read_skill`, `load_skills_catalog`. **Critically, all writes happen inside `wiki_v2_l3_writes_scope()`** which restricts writes to `l3/...` paths and the root `index.md`.
- **Other agents:** standalone. Triggered by `src/web_app.py` after the main wiki agent finishes its visible reply.

## How it decides what to do

LLM-driven via tool calls inside an enforced 11-step procedure (in the system prompt):

| Step | What happens |
|------|--------------|
| 1. Classify the delta | Decide whether the last turn has anything durable worth saving. Skip only if purely ephemeral. |
| 2. Locate home | `list_wiki` / `read_wiki` to find best existing `l3/` page; create new file if none fits. |
| 3. Read before write | Open candidate pages + nearby ones that might duplicate or contradict. Spot mixed-topic files to split. |
| 4. Plan | Internally decide what to add / split / rename / move; what `[[wikilinks]]` need updating. |
| 5. Structure first | `mkdir_wiki`, `rename_wiki_file`, `rename_wiki_folder` *before* big text edits. |
| 6. Integrate content | `edit_wiki` preferred (surgical patches); `write_wiki` for new files. Weave wikilinks while editing. |
| 7. Reconcile duplicates | Align or remove conflicting claims; one canonical page per fact. |
| 8. Cross-linking pass (required) | For every file changed: outbound `[[wikilinks]]` to related pages + inbound updates (hubs, "see also"). Fix broken links from renames. |
| 9. Light consistency check | Broken headings, orphan/missing wikilinks, stale `[[...]]` post-rename. |
| 10. Post-write review | Re-read new/heavily edited files; note paths touched; remind user about backup/commit. |
| 11. Stop | When done, end. No chat unless host asked for a summary. |

The LLM is responsible for execution; the procedure is its mental model.

**Hard constraints (enforced both in prompt and at the storage layer):**
- **Write scope:** `l3/...` + root `index.md` only. Enforced at the tool layer via `_is_allowed_wiki_v2_write_key` checking `wiki_v2_l3_writes_enabled()` ContextVar.
- **No writes to `L1/`, `L2/chats/`, or `logs/`.**
- **No `end_conversation`** — this is not a user-facing turn; the agent ends by producing a (possibly empty) summary message.

## Where it's invoked from
- **Host:** [`src/web_app.py`](https://github.com/viterAi/Knowledge-Agent/blob/main/src/web_app.py) — fired as a **background task** after the main agent's visible reply has streamed to the user. Specifically wrapped in `wiki_v2_l3_writes_scope()` so the wiki tools allow `l3/...` writes during this turn only.
- **Trigger:** every chat turn that produces a non-ephemeral assistant reply. The L3 Writer decides for itself whether the turn is worth persisting (Step 1).

## Prompt / definition

System prompt is [`prompts/system_l3_writer.md`](https://github.com/viterAi/Knowledge-Agent/blob/main/prompts/system_l3_writer.md) (137 lines). Structure:

1. **Role.** *"You are the L3 Writer — a background wiki curator that runs after the main chat agent. The user does not see your output unless the host surfaces it elsewhere."*
2. **What you receive.** Last turn (user + assistant) as primary delta, thread context, wiki index / day log / schema, repository skills anchor.
3. **Your job.** Keep `l3/` aligned with the user's knowledge. **Default to persisting:** when the last turn contains anything worth keeping, write it. Only skip on purely ephemeral turns.
4. **Wikilinks discipline.** Bidirectional, hub-aware, fix stale links after renames. *"Never ship a new note with zero outbound wikilinks when other relevant pages exist."*
5. **Structure / folders / one topic per page.** Split mixed-topic files; rename freely; don't fear churn — but always update links and the index.
6. **Hard constraints.** Write scope (l3 + index only); automatic timestamps preserved; ground in evidence from the delta; contradictions = update or qualify, not silent deletion; surgical patches preferred.
7. **11-step procedure** (above).
8. **Optional host output.** If the host requests a summary: compact list of files created/edited, renames, links added, contradictions resolved, one line on backup/version control.
9. **Injected context placeholders.** `__REPO_SKILLS_PLAYBOOK__`, `__LAST_TURN__`, `__THREAD_CONTEXT__`, `__WIKI_INDEX__`, `__DAY_LOG__`, `__SCHEMA__` — filled by the host before invocation. Uses `__PLACEHOLDER__` shape instead of `{placeholder}` so user-supplied content with literal `{` doesn't break `str.format`.

## State and memory

**Within a session (this turn):**
- The agent's working memory is the last turn + thread context + wiki state at read time.
- All writes go through `wiki_v2_l3_writes_scope()` — the ContextVar is set by the host, the tools check it, scope is reset in `finally`.
- Automatic timestamps (`<!-- l3_written_at_utc: ... -->`, `<!-- l3_edited_at_utc: ... -->`) injected by `wiki_v2_tools.py` are part of the persisted state.

**Across sessions:**
- The wiki on disk **is** the persistent memory. Per the engagement report: *"Only app with true cross-session agent memory."*
- Edit history is reconstructable from (a) the inline timestamp comments in pages, (b) the mutation sidecar log (`append_wiki_mutation_sidecar` on every write), (c) Supabase Storage's own versioning if enabled.

## Background / reasoning

- **Background curator, not co-pilot.** Splitting curation off from the main chat agent was the key architectural decision (named "problem solved" in the engagement report). The main agent stays fast, focused, and read-only; the L3 Writer handles the careful work of consolidating knowledge without slowing the user-facing reply.
- **"Default to persisting."** Earlier versions defaulted to skipping unless content was obviously durable; this missed too much. The current default is **save unless obviously ephemeral** because the wiki tolerates being denser much better than being sparser.
- **Wikilinks are mandatory work.** *"Never ship a new note with zero outbound wikilinks when other relevant pages exist."* Knowledge Agent's L-Theory architecture leans on the wiki being a **graph**, not a folder of isolated files — a page with no links is effectively invisible. The procedure makes the cross-linking pass non-optional (Step 8).
- **Structure first, content second.** *"Do structural moves before big text edits when possible; then fix broken references and links."* Reorder operations so renames don't invalidate the text edits that follow. This is a workflow lesson — easier to follow than the alternative (edit text, then realize you need to move the file, then have to redo links).
- **`__PLACEHOLDER__` (not `{placeholder}`) in the prompt template.** *"Avoids `{` in user text breaking format."* If a user's message contained a literal `{`, `str.format(...)` on the prompt would crash. Using `__NAME__` placeholders with string replacement avoids the format-string footgun. **This is a deliberate engineering choice, not a typo.**
- **Inline timestamp comments next to edits, not only at EOF.** `<!-- l3_edited_at_utc: ... -->` is inserted **right after** each patched region (via `_insert_l3_index_edit_markers` in wiki_v2_tools.py), so the audit trail sits with the change. EOF-only timestamps lose the "what was changed" signal.
- **No `end_conversation`.** This is not a user-facing chat turn. Termination is implicit when the LLM stops calling tools. Adding `end_conversation` would create a misleading API surface (the L3 Writer's "reply" is the disk state, not a user message).
- **Backup / version control reminder in the optional summary.** *"Backing up or committing those paths is a good idea after important changes."* The L3 Writer doesn't run backup itself — Supabase Storage versioning, git, Time Machine are out of scope. Surfacing the reminder is the right move at the right time.

## Evaluation

- **Verified manually** — L3 Writer runs against real conversations have produced reasonable curation.
- **Confidence: medium (~60%)** per the engagement report's eval section: *"L3 Writer curation — Medium (60%) — page quality checks; what it would take: quality scoring (structure, wikilinks, dedup)."*
- **Known issues:** *"Wiki curation varies (duplicates, missed cross-refs)"* — sometimes creates pages that should have been merged, sometimes misses adding the right inbound `[[wikilinks]]`. The cross-linking pass is the hardest step to enforce.
- **No automated tests.**
- **What it would take to know rigorously:** before/after snapshots of test wikis with expected `l3/` tree, asserted automatically. Quality scoring of generated pages on (a) outbound link count vs neighborhood, (b) topic coherence, (c) absence of duplicate facts.

## Source

- File: [`src/wiki_l3_writer_agent.py`](https://github.com/viterAi/Knowledge-Agent/blob/main/src/wiki_l3_writer_agent.py) (378 lines)
- System prompt: [`prompts/system_l3_writer.md`](https://github.com/viterAi/Knowledge-Agent/blob/main/prompts/system_l3_writer.md)
- Anchor playbook: [`skills/rewire-playbook.md`](../skills/rewire-playbook.md)
- Write-scope enforcement: [`src/tools/wiki_v2_tools.py`](https://github.com/viterAi/Knowledge-Agent/blob/main/src/tools/wiki_v2_tools.py) — `wiki_v2_l3_writes_scope()` context manager, `_is_allowed_wiki_v2_write_key` policy.
- Host: [`src/web_app.py`](https://github.com/viterAi/Knowledge-Agent/blob/main/src/web_app.py) — invokes the L3 Writer as a background task per turn.
- App: **Knowledge Agent**
- Reusability: **reusable** — the pattern (background curator running after the user-facing agent, write-scoped via ContextVar, evidence-grounded in last-turn delta, mandatory cross-linking pass) generalizes to any system that needs a curated knowledge layer to grow without polluting from mid-conversation mistakes.
- Dependencies: OpenRouter (Gemini), Supabase client, `wiki_v2_l3_writes_scope` ContextVar, mutation sidecar logging.
