# Einfall-for-Ads Scoring Rubric & Atomic Element Protocol (v3.0)

Modeled directly on Einfall's `catalog_scored_v2.json` + `scoring_v2_block.py` multi-platform velocity/craft engine, adapted for **top-1% magazine print advertising** (Mishpacha, Ami, Cannes Lions Print, D&AD, and It's Nice That / Israeli Editorial).

## 1. The 4 Source Tiers
| Tier | Role in the Creative Stack | Prior |
|---|---|---|
| `orthodox-glossy` | Cultural fluency, tznius discipline, Mishpacha/Ami print margins, community dignity | 1.00x |
| `cannes-wit` | 1-second conceptual twist, frame-breaking physical gags, zero-word confidence | 1.04x |
| `dandad-type` | Surgical copy-meets-typography fusion, deadpan understatement, infographic portraits | 1.03x |
| `editorial-wild` | Tactile tabletop dioramas, risograph/halftone print swagger, Hebrew-English typographic interplay | 1.02x |

## 2. Scoring Formula & Anti-Slop Penalties
- **Originality Score (1-100)**: Would a senior D&AD juror stop flipping on Page 3?
- **Wildness Score (1-100)**: Does it have unexpected physicality, surreal wit, or tactile magic (not safe luxury wallpaper)?
- **Craft Bonus (0 to +6)**: +1.5 per verified, reusable atomic element extracted into `elements_bank.json`.
- **Hard Anti-Slop Penalties (applied during critique of our own Viter outputs)**:
  - `-40` Single shiny object on a dark backdrop (watches, chess pieces, coffee cups, marble desks).
  - `-35` Synthetic AI-sheen / HDR plastic lighting without film grain or paper tooth.
  - `-30` Centered headline boxed neatly above a separate photo rectangle with zero interaction.
  - `-50` Disqualifying copy ('seniors', 'older people', 'retirees', 'elderly', 'unlock', 'empower', 'navigate').

## 3. Atomic Element Extraction (5 Buckets)
Every harvested ad is dissected into composable building blocks in `elements_bank.json`:
1. `image_direction` — camera/lighting move, physical or surreal visual gag, staging/prop mechanism, film/paper texture.
2. `design_factors` — grid geometry, negative-space move, framing/bleed trick, typography-meets-image interaction.
3. `typography` — display/body pairing, scale contrast, tracking/leading move, graphic type devices.
4. `copy_mechanics` — headline formula, conceptual tension/twist, cultural subtext cue, peer-to-peer cadence.
5. `color_ink` — paper stock hex, dominant ink, accent pop, tonal contrast.

## 4. Closed-Loop Production Rule
Every new Viter ad MUST explicitly log 4-6 `element_id`s recombined from `elements_bank.json` across at least 3 source tiers — proving the **extract -> score -> recombine -> render -> critique** loop.