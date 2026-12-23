# Viter Ad & Design Library

Einfall-style reference library of **53 visually verified print ads** plus the craft system used to score, dissect, and reuse them. Built for Mishpacha and Ami magazine work, and for global top-1% print (Cannes Lions, D&AD, and tactile editorial studios).

This directory is the complete 53-ad reference archive: scored catalog, element bank, scoring rubric, daily learnings, playbook, **full visual assets**, and the library contact sheet. Viter's own local render outputs (`studio/` and `studio/outputs/`) are not part of this reference library.

Start here, then open the reusable skill: [`skills/mishpacha-ami-ad-craft.md`](../../skills/mishpacha-ami-ad-craft.md).

## What is inside

| Path | Role |
|------|------|
| [`catalog_scored.json`](./catalog_scored.json) | Current scored catalog. `schema_version: 3.0-einfall-ads`. 53 entries across four source tiers, each with a 12-dimension teardown, originality/wildness scores, extracted element ids, and `asset_path`. |
| [`elements_bank.json`](./elements_bank.json) | 101 reusable design, layout, typography, copy, and color/ink elements in five buckets. |
| [`index.json`](./index.json) | Earlier library index (`schema_version: 2.0`, 26 entries) with Mishpacha/Ami trim, bleed, and paywall notes. Kept as harvested. Use `catalog_scored.json` as the current 53-ad catalog. |
| [`scoring_rubric.md`](./scoring_rubric.md) | Einfall-for-Ads scoring formula, tier priors, anti-slop penalties, and the closed-loop production rule. |
| [`daily-learnings.md`](./daily-learnings.md) | Running log of daily visual and copywriting teardowns, sprint passes, and takeaways through 23 Dec 2026. |
| [`skill-draft.md`](./skill-draft.md) | Mishpacha & Ami Top-1% Ad Craft playbook, including Section 19 on structural absence, silhouette substitution, and paradox headlines. |
| [`assets/`](./assets/) | All 53 visually verified ad images referenced by `catalog_scored.json`. The 26 `index.json` paths are a subset of these files. |
| [`library-contact-sheet.jpg`](./library-contact-sheet.jpg) | Harvested visual contact sheet. Inspect at full size. The complete 53-ad set, including Cannes, D&AD, and editorial-wild plates, lives in `assets/` and `catalog_scored.json`. |
| [`source-readme.md`](./source-readme.md) | Original harvest README from the first 26-ad library snapshot. Historical; this file is the current overview. |

## How it is structured

Four source tiers in `catalog_scored.json`:

| Tier | Count | What it trains |
|------|------:|----------------|
| `orthodox-glossy` | 33 | Mishpacha/Ami agencies: The Anelis Group, BLMG, Ptex Group, Creative Chinuch |
| `dandad-type` | 8 | D&AD press advertising: deadpan type, infographic portraits, shadow-casting type |
| `editorial-wild` | 7 | It's Nice That and Israeli editorial studios: dioramas, risograph, Hebrew/Latin type |
| `cannes-wit` | 5 | Cannes Lions Print: one-second conceptual twists and frame-breaking gags |

Five element buckets in `elements_bank.json`: `image_direction`, `design_factors`, `typography`, `copy_mechanics`, `color_ink`.

Each catalog entry points at a file under `assets/` (for example `assets/dandad-wsj-missing-articles.jpg`). Open that image when you need to verify a teardown, compare a new plate against Hall-of-Fame winners, or run the playbook's blush test.

## How other agents should use it

1. Read this README, then [`skills/mishpacha-ami-ad-craft.md`](../../skills/mishpacha-ami-ad-craft.md).
2. Browse [`library-contact-sheet.jpg`](./library-contact-sheet.jpg) and the matching files in [`assets/`](./assets/).
3. Look up the ad in [`catalog_scored.json`](./catalog_scored.json) and follow `extracted_element_ids` into [`elements_bank.json`](./elements_bank.json).
4. Score new work with [`scoring_rubric.md`](./scoring_rubric.md).
5. Check [`daily-learnings.md`](./daily-learnings.md) and playbook Sections 7–19 before producing a new ad, spread, booklet, or web section.

The playbook still names the original harvest path `/workspace/orthodox-mag-ad-library/` and a local `studio/render.mjs` compositor. In this repository the library lives at `libraries/ad-design-library/`. The compositing studio and Viter's own render outputs are outside this archive.

## Visual archive

All 53 catalog images and `library-contact-sheet.jpg` are committed here, next to the scored catalog. Agents can discover, browse, visually inspect, and reuse the library without a separate image download.
