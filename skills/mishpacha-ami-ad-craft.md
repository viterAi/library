# Mishpacha & Ami Top-1% Ad Craft

## Context
Lives in this repository as the reusable playbook for the [Viter Ad & Design Library](../libraries/ad-design-library/README.md). Use it when an agent needs to discover, browse, score, or reuse the 53-ad print reference archive, or when producing Mishpacha (`8.375" × 10.5"`), Ami (`8.625" × 11.125"`), or other high-craft print, advertorial, booklet, or print-to-web work.

The library data sits in [`libraries/ad-design-library/`](../libraries/ad-design-library/):

- Scored catalog: [`catalog_scored.json`](../libraries/ad-design-library/catalog_scored.json)
- Element bank: [`elements_bank.json`](../libraries/ad-design-library/elements_bank.json)
- Scoring rubric: [`scoring_rubric.md`](../libraries/ad-design-library/scoring_rubric.md)
- Daily learnings: [`daily-learnings.md`](../libraries/ad-design-library/daily-learnings.md)
- Playbook source: [`skill-draft.md`](../libraries/ad-design-library/skill-draft.md)
- Visual archive: [`assets/`](../libraries/ad-design-library/assets/) (all 53 catalog images) and [`library-contact-sheet.jpg`](../libraries/ad-design-library/library-contact-sheet.jpg)

The playbook text below still names the original harvest path `/workspace/orthodox-mag-ad-library/` and a local `studio/render.mjs` compositor. In this repository, resolve library files under `libraries/ad-design-library/`. The compositing studio and Viter's own `studio/outputs` renders are not part of this reference archive.

## Goal
Produce top-1% magazine print and related Viter collateral by scoring real ads, extracting reusable elements, recombining those elements across source tiers, and visually comparing finished work against the Hall-of-Fame library — including Section 19 on structural absence, silhouette substitution, and paradox headlines.

## Desired output
A successful run leaves:

- A visually inspected reference set: contact sheet plus the specific `assets/` files used, each matched to a `catalog_scored.json` entry.
- New or revised work that logs 4–6 `element_id`s from `elements_bank.json` across at least 3 source tiers before any plate is generated.
- Copy and layout that pass the playbook bans (no lone shiny object on a dark backdrop, no disconnected headline-over-photo box, no banned age or AI-slop words, Orthodox/tznius fluency).
- A short teardown that cites catalog ids, element ids, rubric scores, and any new rule appended to the daily learnings.

## Prompt
The prompt itself, in full and editable. Paste it verbatim from the source — do not paraphrase.

````markdown
# Mishpacha & Ami Top-1% Ad Craft (v3.0 — Einfall-for-Ads Engine)

A closed-loop, five-role print advertising studio and daily learning system designed to produce top-1% full-page magazine ads for **Mishpacha** (`8.375" × 10.5"`), **Ami** (`8.625" × 11.125"`), and high-craft luxury print — combining Orthodox cultural fluency with Cannes Lions Print wit, D&AD typographic mastery, and tactile editorial magic.

---

## 1. The 4 Source Tiers (Persistent Library at `/workspace/orthodox-mag-ad-library/`)
Never train taste on a single echo chamber. Maintain and expand all 4 tiers in `catalog_scored.json`:
1. **`orthodox-glossy`** (Mishpacha, Ami, The Anelis Group, BLMG, Ptex Group, Creative Chinuch): Community-native dignity, tznius discipline, Shabbos-table cultural subtext, and Mishpacha/Ami print margins.
2. **`cannes-wit`** (Cannes Lions Print & Outdoor / Ads of the World): 1-second conceptual twist, physical frame-breaking gags (*McBanksy*, *Stabilo Highlight*, *KitKat Phone Break*), and zero-word confidence.
3. **`dandad-type`** (D&AD Press Advertising Pencils / Communication Arts): Deadpan understatement (*The Times*), infographic-as-portrait (*Sunday Times Rich List*), and physical shadow-casting typography (*Havaianas*).
4. **`editorial-wild`** (It's Nice That + Israeli Editorial Print Studios like AlefAlefAlef): Handmade tabletop dioramas (*Kyle Bean*), risograph/samizdat collector monographs, and subject-interlocking Hebrew/Latin display type.

---

## 2. Einfall-Style 12-Dimension Teardown & Scoring Schema (`catalog_scored.json`)
Every newly harvested ad MUST be visually inspected with `Read` (delete broken, tiny, watermarked, or non-ad images) and scored across 12 structured dimensions:
- `id`, `source_tier`, `agency`, `brand`, `date`
- `conceptual_twist` — the 1-second intellectual surprise
- `visual_surprise_mechanism` — the physical, photographic, or graphic trick
- `cultural_subtext` — why the target reader smirks or leans in
- `grid_and_whitespace_math` — exact breathing room & framing geometry
- `typography_pairing` — display/body contrast, weight, italic tension
- `color_and_ink_system` — stock hex, dominant ink, single accent pop
- `copy_cadence` — word count, rhythm, deadpan vs imperative
- `originality_score` (1–100) & `wildness_score` (1–100) → `composite_score` & `craft_tier`
- `stealable_move_for_viter`

---

## 3. Atomic Element Extraction Protocol (`elements_bank.json`) — "Einfall for Ads"
From every scored ad, extract reusable, composable atomic building blocks into **5 clean buckets**:
1. **`image_direction`** (`EL-IMG-*`): camera/lighting move, physical or surreal visual gag, staging/prop mechanism, film/paper texture.
2. **`design_factors`** (`EL-DES-*`): grid geometry, negative-space move, framing/bleed trick, typography-meets-image interaction.
3. **`typography`** (`EL-TYP-*`): display/body pairing, scale contrast, tracking/leading move, graphic type devices (strikethrough, crop, wrap, lockup).
4. **`copy_mechanics`** (`EL-COP-*`): headline formula, conceptual tension/twist, cultural subtext cue, peer-to-peer cadence.
5. **`color_ink`** (`EL-COL-*`): paper stock hex, dominant ink, accent pop, tonal contrast.

**Mandatory Closed-Loop Production Rule**: Every new ad MUST explicitly log **4–6 `element_id`s** recombined from `elements_bank.json` across at least 3 source tiers before generating any visual plate.

---

## 4. Non-Negotiable Anti-AI-Slop & Cultural Bans
- **HARD VISUAL BAN**: **ZERO lone shiny objects on dark backdrops** (no watches, no chess pieces, no coffee cups, no marble desks, no generic notebooks, no glowing screens).
- **HARD LAYOUT BAN**: Never park a centered headline neatly above a separate rectangular image with zero physical interaction. Typography must either whisper over a rich full-bleed narrative scene, physically weave behind/over sliced imagery, or wear tactile marginalia/annotations.
- **HARD COPY BAN (Viter)**: NEVER say "older people", "seniors", "retirees", or "elderly"; NEVER show stock senior portraits; ZERO AI-slop words ("unlock", "empower", "navigate", "seamless", "elevate", "game-changer", "future-proof"); light on the word "AI"; understated peer-to-peer real-consultancy voice.
- **CULTURAL & TZNIUS GATE**: 100% Orthodox print fluency (zero Christian iconography, zero cross finials, tznius-appropriate styling).

---

## 5. Five-Role Ad Studio & Film-Grain Print-Compositing Pipeline (`studio/render.mjs`)
1. **Role 1 — Scout & Teardown Analyst**: Harvests fresh references, scores across 12 dimensions, extracts new atomic elements into `elements_bank.json`.
2. **Role 2 — Wild Concept & Copy Director**: Recombines 4–6 `element_id`s into a 1-second physical/surreal visual gag + ≤ 9-word punchline.
3. **Role 3 — Art Director (Plate Generation)**: Generates text-free raw plates directed as **35mm Kodak Portra / Ilford HP5 documentary photography** or **handmade physical tabletop dioramas** (strictly NO baked-in text).
4. **Role 4 — Print Typesetter & Compositor**: Renders vector HTML/CSS + SVG at exact Mishpacha (`8.375" × 10.5"`) or Ami (`8.625" × 11.125"`) trim via `node studio/render.mjs`, applying real **SVG fractalNoise 35mm film grain + coated/uncoated paper tooth + editorial color grade** to kill synthetic digital sheen.
5. **Role 5 — Brutal Chief Creative Officer (Blush Test)**: Visually inspects every finished PNG AND a side-by-side contact sheet against Hall-of-Fame library winners. Any orphan line break, generic sheen, or safe layout triggers an immediate re-render.

---

## 6. Daily Closed-Loop Learning Routine
Once per day:
1. Harvest 2–4 fresh high-craft print ads across the 4 source tiers (visually verifying every image).
2. Score & append them to `catalog_scored.json`.
3. Extract new >90-originality building blocks into `elements_bank.json` and retire stale tropes.
4. Append a concise synthesis to `daily-learnings.md`.

## 7. Print-to-Web Continuity (added Dec 22, 2026, sprint pass 1)
- When a print headline has passed the Chief Taste Officer, the matching web page hero uses that headline unchanged: same words, same line breaks, same roman/italic beats, same short divider rule, same optical italic alignment.
- Web actions are plain text links with a thin underline and a small arrow, never filled buttons. Motion only reports hover/focus state (about 180ms ease-out), and `prefers-reduced-motion` removes it.
- Explain a service as a time-stamped ledger (Before / Hour 1 / Hour 2 / Hour 3 / follow-up) and paired ruled lists, not cards or icon rows.

## 8. Advertorial spreads (added Dec 22, 2026, sprint pass 2)
- Label a paid editorial page "Advertorial" in small tracked capitals at the top, above a hairline. Confirm the publication's required wording before press.
- If the approved display headline stays at display size, do not force the session explanation onto the same page. Use a two-page spread: headline, italic deck, and opening paragraph on the left; the hour-by-hour account and one contact block on the right.
- Carry approved headlines and subheads unchanged. Do not invent a magazine masthead.

## 9. Fresh print ads in an approved system (added Dec 22, 2026, sprint pass 3)
- When a new ad must sit beside passed ads in the same type, stock, and footer system, change the compositional idea (for example from a left-aligned ruled list or a dark stacked lockup to one centered words-only block). A new headline in an old layout reads as a re-skin.
- For a words-only page, let one centered serif headline carry the page, set its closing clause in italic as the turn of the sentence, and keep the signature footer as the only other element.
- Check the subhead against the headline for repeated words and repeated phrasing (for example "in one private session" followed by "in one three-hour session") and choose a different approved subhead that names the work without the echo, rather than submitting the overlap.
- Award-winning print wit can still fail the age rule: reject punchlines that use someone's age, even when the layout is excellent.


## 10. New web sections and reference provenance (added Dec 22, 2026, sprint pass 4)
- A new section on the same site system must change the compositional idea, not only the headline: for example from a left-aligned hero with a ledger and numbered paired lists to a centered statement over two facing columns of prose and a dash list.
- Before labeling a harvested reference as placed in a named publication, confirm the placement is stated on the source page. Say how many references are verified, and label unverified ones as next-best.
- Inspect contact sheets and other review composites at full size for overflow, not only the artifact renders.


## 11. Double readings, cancellation, and ink fields (added Dec 22, 2026, daily learning pass)
- A type-only page can carry a second reading: set the main statement large, leave wide gaps between its stacked lines, and place a short aside in each gap at caption size, in a tone close to the ground. Read in order, statement plus asides should form a second, truer sentence (Nevonim, verified Ami/Mishpacha spread). Use this only with copy Shaul has approved, and check that the combined reading is grammatical and contradicts no approved claim.
- To show what the reader no longer has to deal with, set those items in a tint near the ground color, strike each with a thin rule, and let one contrasting band hold the single line that stands (Infinity Land Services).
- A words-only page does not have to be cream: one full-bleed deep ink with white serif type keeps the same calm, centered structure (The Economist, "It's lonely at the top"). Treat it as a companion option, subject to the Chief Taste Officer.
- When the concept is paperwork, let the document's own language carry the page, including the response line set as a quiet form field, and keep to one ink (The Trojan Fax).


## 12. Client collateral and booklets (added Dec 22, 2026, sprint pass 5)
- For a document the client keeps, let the plain document name (for example "Core Reference") be the cover's display line, and set the approved headline beneath it at a smaller size.
- Turn on-screen settings patterns into print: setting name, one plain check question, and a labeled write-in line for the choice. Do not draw toggles or checkboxes that imitate an app.
- Set the font family explicitly on every heading element, and confirm with `pdffonts` that the export uses no more than two families.
- Measure absolutely positioned blocks after each change, and check contents page numbers against the rendered pages.

## 13. Asymmetric correspondence layouts & crisp vector print PDFs (added Dec 22, 2026, sprint pass 6)
- An asymmetric correspondence-sheet grid gives a distinct print composition without breaking a type-only system: set the opening premise flush left in the upper field, divide the page with a horizontal hairline and a single vertical axis rule in one muted accent ink, leave the lower-left margin open, and step the italic turn and subhead into the right-hand column.
- Keep the italic turn on one unbroken line when its measure allows, so no single word sits alone on the last line.
- For print templates rendered through headless Chrome, declare exact trim in `@page`, size the canvas to `100vw × 100vh` with physical `in`/`pt` units, and omit `feTurbulence` SVG noise filters so exported PDFs stay crisp vector (~70–150 KB) rather than multi-megabyte rasterized files.

## 14. Multi-column index sections (added Dec 22, 2026, sprint pass 7)
- A full-width catalogue index (label column, name column, description column, with a small tracked header row) is a distinct composition from a side ledger beside a hero and from centered facing columns. Use it when the reader needs to scan a plan or list.
- Run the line-break check on each column separately at 1440, 768, and 375. Narrow columns at tablet widths are where short names and tracked labels break with one word on the last line. Fix with non-breaking spaces between the last two words, or widen the label column at those widths, then re-check overflow.
- Keep index rows non-interactive unless they are real links, and give time labels dark ink rather than pale grey.

## 15. Typed client-record templates (added Dec 22, 2026, sprint pass 8)
- In a template that will be completed for each client, show every client-specific item as a clearly labeled blank row or an empty framed area with a plain caption such as "Screenshot from your screen". Do not fill in fictional sample names, sample wording, or drawn screenshots, even when reference documents do.
- A typed follow-up record in the same kit as a handwritten booklet keeps the shared stock, type families, running heads, folios, and footers, but uses typed record heads (label column and value column) and record tables with tracked column heads, so the two documents read as different stages.
- Keep the number of task pages and prompt cards equal, and check that contents page numbers match the rendered pages.

## 16. Low-set print pages and PDF line breaks (added Dec 22, 2026, sprint pass 9)
- A low-set flush-right headline block above the standard footer rule is a distinct full-page composition from a left ruled list, a dark stacked lockup, centered words-only type, and an asymmetric correspondence sheet. The upper field stays empty on purpose, and the headline stays large enough to be the first thing read.
- After rendering, inspect the print PDF page for line breaks. A screenshot PNG can keep a line that the PDF wraps. If an italic turn must stay on one line, set `white-space: nowrap` and confirm the line fits the PDF width.

## 17. Web-to-PDF font purity and hairline discipline in banded sections (added Dec 22, 2026, sprint pass 10)
- A Unicode directional arrow (`→`) set inside a body sans-serif that lacks the glyph (such as Familjen Grotesk) silently triggers a third system fallback font (`Arimo-Regular`) in headless Chrome PDF output, violating the two-family limit even when CSS declares only two families. Draw minimal directional arrows as inline SVGs (`stroke="currentColor"`) and always verify `pdffonts` on the exported PDF.
- Always check `pdfinfo` page count on single-section 1440px PDFs: align `@page { size: 15in <H>in; margin: 0; }` with `preferCSSPageSize: true` so Chrome does not rotate or split the section across two pages.
- When stacking horizontal hairline-separated bands above a ruled footer, omit the bottom border on the final band so the page does not show two parallel dark rules stacked directly above the response line.


## 18. One-page referrer leave-behind sheets (added Dec 22, 2026, sprint pass 11)
- A single-sheet referrer overview (US Letter `8.5in × 11in`) should sit cleanly inside an advisor's or attorney's folder without looking like a marketing flyer: use a top-edge masthead strip (`VITER` left, tracked document label right), an asymmetric two-column body separated by a vertical hairline (left rail for session cadence + explicit discretion/non-advice clauses; right column for audience, concrete work areas, and two-stage deliverables), and omit unapproved pricing so the sheet stays accurate before commercial sign-off.
- Always measure all four outer safe margins programmatically (`top`, `bottom`, `left`, `right` ≥ `48px` / `0.50in` at 96dpi) in headless Chrome before exporting to PDF, because a full-height flex layout can silently push the footer into the bottom trim zone while still reporting 1 page.

## 19. Structural Absence, Silhouette Substitution & Paradox Headlines (added Dec 23, 2026, daily learning pass)
- **Structural Editorial Void as Proof of Absence** (*WSJ "Missing Articles"*, D&AD 2025, `EL-DES-35`): Inside a dense, familiar editorial container (masthead, rules, neighbor columns, ledger lines), leaving the primary container literally blank unprinted stock under one stark 5-word headline carries more emotional weight than any photograph. Use deliberate empty framed space to dramatize what is missing or what calm looks like.
- **Logo-Silhouette Word Substitution** (*Heinz "It Has to Be Bread"*, D&AD 2025, `EL-TYP-25`, `EL-COL-11`): Once a brand's typographic lockup or structural signature is recognizable, a hero page can omit the logo and brand name completely and set an associated companion/outcome word inside that exact typographic silhouette over a full-bleed monochrome macro material surface.
- **Orthodox Moral-Paradox Headlines & Two-State Craft Diptychs** (*Ptex Keren HaShviis*, *Anelis Batya's Kitchen*, *BLMG Adopt A Shadchan*, `EL-COP-19`, `EL-COP-20`, `EL-IMG-08`, `EL-TYP-26`): Replace sentimental charity copy and static single-shot lifestyle ads with (a) a moral-paradox inversion that honors restraint (`"We owe them everything for doing absolutely nothing"`), (b) a tiny contrasting micro-badge on the pivot preposition (`For`) to slow eye velocity before the twist, (c) unsaccharine two-sentence realism (`"Ideas are easy. Real shidduchim aren't."` ), and (d) two-state diptychs pairing a restrained mid-process gesture with the finished result.
````

## Background / reasoning
The playbook is modeled on Einfall's scored-catalog plus element-bank loop, adapted for print ads. Taste is trained on four source tiers so Orthodox glossy fluency is not the only teacher: Cannes wit, D&AD typography, and tactile editorial work sit beside Mishpacha/Ami agency craft.

The 12-dimension teardown forces a visual inspection of each ad image, then a structured score. The five-bucket element bank turns those teardowns into composable moves (`EL-IMG-*`, `EL-DES-*`, `EL-TYP-*`, `EL-COP-*`, `EL-COL-*`). The closed-loop rule — 4–6 elements from at least 3 tiers — exists because earlier Viter plates copied a single luxury look (lone shiny objects on dark backdrops) and read as AI-generic.

Sections 7–19 are dated production rules from the 22–23 Dec 2026 sprint and daily-learning passes: print-to-web headline continuity, advertorial spreads, compositional change inside an approved system, provenance checks, double readings, booklets, correspondence grids, catalogue indexes, typed client records, low-set print pages, PDF font purity, referrer one-pagers, and Section 19's structural absence / silhouette substitution / paradox headlines.

The visual archive is stored next to the catalog so an agent can open the actual ad, not only the written teardown. `index.json` is the earlier 26-ad harvest index; `catalog_scored.json` is the current 53-ad scored catalog.

## Evaluation
- **JSON integrity:** `catalog_scored.json` reports `schema_version` `3.0-einfall-ads` and 53 entries; `elements_bank.json` reports 101 elements; every catalog `asset_path` resolves to a file in `assets/`; `index.json` paths are a subset of those same files.
- **Visual check:** open [`library-contact-sheet.jpg`](../libraries/ad-design-library/library-contact-sheet.jpg) at full size and spot-check Hall-of-Fame files such as `assets/dandad-wsj-missing-articles.jpg`, `assets/dandad-heinz-it-has-to-be-bread.jpg`, and `assets/cannes-mcbanksy.jpg` against their catalog teardowns.
- **Playbook check:** a production run is working when the agent cites 4–6 element ids from at least 3 tiers, visually compares the finished plate to library winners, and rejects anti-slop failures listed in the rubric.
- **No automated taste eval.** Confidence in the archive itself is high because paths, counts, and image files can be checked mechanically. Confidence in generated ads remains medium until a Chief Taste Officer (or equivalent human) runs the blush test against Hall-of-Fame files in `assets/` and the contact sheet.
- **What it would take to know rigorously:** a fixed set of briefs, generated plates, and scored before/after comparisons against Hall-of-Fame library ads, with the anti-slop penalties applied automatically where they can be (banned words, missing element-id logs) and visually where they cannot.

## Source
- Playbook: [`libraries/ad-design-library/skill-draft.md`](../libraries/ad-design-library/skill-draft.md)
- Library README: [`libraries/ad-design-library/README.md`](../libraries/ad-design-library/README.md)
- Catalog: [`libraries/ad-design-library/catalog_scored.json`](../libraries/ad-design-library/catalog_scored.json)
- Elements: [`libraries/ad-design-library/elements_bank.json`](../libraries/ad-design-library/elements_bank.json)
- Rubric: [`libraries/ad-design-library/scoring_rubric.md`](../libraries/ad-design-library/scoring_rubric.md)
- Daily learnings: [`libraries/ad-design-library/daily-learnings.md`](../libraries/ad-design-library/daily-learnings.md)
- Visual archive: [`libraries/ad-design-library/assets/`](../libraries/ad-design-library/assets/) and [`libraries/ad-design-library/library-contact-sheet.jpg`](../libraries/ad-design-library/library-contact-sheet.jpg)
- App: Viter Ad & Design Library (print craft reference; not one of the three engagement apps)
- Reusability: **reusable** — the scored-catalog, element-bank, rubric, and visual archive travel to any agent that needs print-ad taste. Viter-specific copy bans and approved headlines stay in the playbook and should be swapped when the client changes.
