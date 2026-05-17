# Viter AI — Reusable Library

This library is the browsable, editable substrate underneath the three apps built during the current engagement (Knowledge Agent, Steve Agent 2.0, Vita). It is **not the apps themselves** — it is the reusable layer pulled out of them: every skill, tool, agent, component, and workflow as its own file, with the context and reasoning around it.

The companion report (`final cut/engagement-report.pdf`) describes *what exists*. This library is *the thing*.

## Layout

| Folder | What's in it |
|--------|-------------|
| [`/skills/`](./skills) | One file per skill — name, context, goal, desired output, the prompt itself (editable), background/reasoning |
| [`/tools/`](./tools) | One file per tool/script — what it does, where it's used, inputs/outputs, code (or link), background |
| [`/agents/`](./agents) | One file per agent — purpose, skills/tools it draws on, how it decides, where it's invoked, prompt/definition, background |
| [`/components/`](./components) | One file per reusable UI / Gen UI component — what it renders, where it's used, code or link, short description |
| [`/workflows/`](./workflows) | One file per multi-step process — trigger, sequence of steps, which skills/tools/agents at each step, code link, narrative |

Each folder has a `_TEMPLATE.md` showing the structure for files in that folder. Open it before editing or adding files.

## How to use this library

- **Browse:** open any folder and read the files. Each file is self-contained.
- **Edit:** every prompt and description is editable directly — change the file, commit.
- **Reference:** the engagement report links into specific files here when it describes a reusable piece.
- **Extend:** to add an asset, copy the relevant `_TEMPLATE.md`, fill it in, commit.

## Evaluation

Each file should answer: *how do you know it works?* — either inline at the bottom of the asset file, or in a sibling `<asset>.eval.md`. An asset without an evaluation story is hard to trust.

## Status

Initial scaffold. The index of assets that need files lives in the engagement report (`Library Index` section). Population in progress — see commits.
