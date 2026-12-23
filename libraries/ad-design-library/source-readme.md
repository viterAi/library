# Orthodox Glossy Magazine Ad Library (Mishpacha & Ami)

Persistent, visually inspected reference library of **26 real print ads and flagship brand campaigns** from the agencies that dominate Mishpacha Magazine and Ami Magazine (The Anelis Group, Bottom Line Marketing Group / BLMG, and Creative Chinuch, including verified September to November 2026 Tishrei/Cheshvan releases), paired with a runnable print-compositing studio.

## Directory Layout

- `index.json`: Structured catalog of all 26 visually inspected real ads with craft teardowns.
- `assets/`: 26 verified high-res print ad and brand images (5 off-topic event/logo files were inspected and culled).
- `library-contact-sheet.jpg`: Visual inspection sheet of the harvested library.
- `skill-draft.md`: Upgraded Top-1% Mishpacha & Ami Ad Craft Playbook encoding the 5-Role Ad Team workflow and exact studio commands.
- `studio/`: Runnable Headless Chrome print-compositing engine (`render.mjs`) outputting exact Mishpacha (`8.375" x 10.5"`) and Ami (`8.625" x 11.125"`) PNGs and print PDFs.
  - `studio/outputs/viter-ad01-typographic.{png,pdf}`
  - `studio/outputs/viter-ad02-watch-wit.{png,pdf}`
  - `studio/outputs/viter-ad03-tishrei-luxury.{png,pdf}`
  - `studio/outputs/blush-test-contact-sheet.png` (3 finished Viter ads side-by-side with 3 flagship real Mishpacha/Ami ads).

## Paywall Transparency

Mishpacha Magazine (`mishpacha.com`) publishes public 2026 ad specs and articles, while full digital issue flipbooks for Tishrei 5787 and Chanukah 5787 require a paid subscriber login. Ami Magazine (`amimagazine.org`) returns HTTP 403 to automated fetches and gates digital issues behind a subscription. Ptex Group (`ptexgroup.com`) timed out (HTTP 504) during this harvest. Drop PDF tear-sheets or phone photos into `assets/` anytime to expand toward 40+ tear-sheets for Flux LoRA training.
