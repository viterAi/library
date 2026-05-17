# Rewire Playbook

## Context
Lives in **Knowledge Agent** at [`skills/rewire-playbook.md`](https://github.com/viterAi/Knowledge-Agent/blob/main/skills/rewire-playbook.md). Loaded when **Rewire mode** is active — the mode where the org's archive bucket (raw uploaded files) is treated as **the source of truth** and the wiki is reconciled to match it. Invoked by the Rewire agent, whose system prompt sits at [`prompts/system_rewire.md`](https://github.com/viterAi/Knowledge-Agent/blob/main/prompts/system_rewire.md). Used when the user runs a reconciliation pass — typically after a bulk upload or when the wiki has drifted from what's actually in the archive.

## Goal
Walk the agent through a short, opinionated checklist for reconciling the wiki against the org archive: inventory the archive first, read only what's needed, merge rather than duplicate, keep "archive wins" as the conflict-resolution rule, update the index, and log what changed.

## Desired output
- An accurate wiki tree under `wiki/` that reflects archive content.
- An up-to-date `wiki/index.md` matching the current tree.
- An `append_log` entry summarizing the changes (moves, merges, deletions).
- One-topic-per-page maintained throughout, with wikilinks connecting related pages.
- PDFs / binary archive entries the tool can't auto-decode flagged to the user rather than silently skipped.

## Prompt

````markdown
---
name: rewire-playbook
description: Short checklist for Rewire runs — reconcile org wiki to org archive (bucket_files).
---

# Rewire playbook

Use when **Rewire mode** is active (org archive = source of truth).

## Before editing

- `list_org_bucket_archive` — full inventory.
- `read_org_bucket_archive` — only for ids you need; mind the size cap and text-only decode.
- `read_file` / `list_files` on `wiki/` — know current state.

## While editing

- Prefer **merge** over duplicate pages; **archive wins** on conflicts.
- **Move** by writing the new path and **delete_file** the old path (or use folder tools as appropriate).
- Keep **one topic per page** where possible; link with wikilinks.

## After editing

- Update **`wiki/index.md`** to match the tree.
- **`append_log`** — what changed (moves, merges, deletions).

## Limits

- PDF and other binary archive entries are not auto-read by `read_org_bucket_archive`; flag gaps for the user.

For deeper splitting/ingest philosophy, see `skills/filesystem-data-and-splitting.md`.
````

## Background / reasoning

- **"Archive wins on conflicts."** The whole point of Rewire is that the wiki has drifted from reality — so when the two disagree, the source-of-truth must win, not whatever the agent finds "more polished" in the wiki. Without this rule, the agent would sometimes preserve a tidy-but-stale wiki page over a messier-but-correct archive entry.
- **"Prefer merge over duplicate pages."** Earlier reconciliation runs produced wiki bloat — every archive entry became a new page, and existing related pages were left alongside. Forcing the agent to seek out the existing page and merge keeps the wiki coherent.
- **"One topic per page."** Knowledge Agent's L-Theory architecture (L0–L5) leans on small, single-topic pages with wikilinks rather than long monolithic documents. The playbook reinforces that decomposition during the messy work of reconciliation.
- **Explicit binary handling.** PDFs and other binary archive entries can't be decoded by `read_org_bucket_archive` (text-only). Without an explicit "flag gaps" rule, the agent silently skipped them and the user thought reconciliation was complete when it wasn't.
- **Three-phase structure (Before / While / After).** Mirrors a workflow rather than a feature list: inventory before you touch anything, follow rules while editing, update the index and log when done. The shape itself is the discipline.

## Evaluation

- **Verified manually** — Rewire runs have been executed against real org archives and produced the intended structure.
- **No automated tests.** Confidence: **medium-high (~75%)** — the steps are short and concrete enough that adherence is easy to spot manually.
- **Risk:** the agent's merge decisions are subjective. Two reasonable agents might merge differently. The skill enforces "merge happens," not "merge consistency."
- **What it would take to know rigorously:** before/after snapshots of test archives + expected wiki tree, asserted automatically.

## Source

- Skill: [`skills/rewire-playbook.md`](https://github.com/viterAi/Knowledge-Agent/blob/main/skills/rewire-playbook.md)
- Calling agent: [`prompts/system_rewire.md`](https://github.com/viterAi/Knowledge-Agent/blob/main/prompts/system_rewire.md) (system prompt) + invocation in [`src/web_app.py`](https://github.com/viterAi/Knowledge-Agent/blob/main/src/web_app.py)
- Tools used: `list_org_bucket_archive`, `read_org_bucket_archive`, `read_file`, `list_files`, `delete_file`, `append_log` (see [`src/tools/`](https://github.com/viterAi/Knowledge-Agent/tree/main/src/tools))
- Related: [`skills/filesystem-data-and-splitting.md`](https://github.com/viterAi/Knowledge-Agent/blob/main/skills/filesystem-data-and-splitting.md)
- App: **Knowledge Agent**
- Reusability: **reusable core inside client-specific surface** — the "archive = source of truth, wiki = derived view" model is generic and reusable for any system where raw uploads and curated knowledge live separately. The specific tool names (`list_org_bucket_archive`, `wiki/index.md`, etc.) are Knowledge-Agent-specific and would need swapping per project.
