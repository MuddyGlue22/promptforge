# Gallery archive

Earlier runs of the gallery, kept for a future write-up on how the builder and the site evolved. Every image here is exactly as downloaded: never cropped, retouched or re-encoded.

## Run 1: Siray (21 November 2026)

- 12 characters generated through siray.ai on several models (FLUX, Seedream, GPT Image and others; see `characters.json`).
- The first gallery, built in commit `0671ca4`. Never went live: Siray's terms restrict commercial use and public display, which led to the switch to OpenMov.
- **The images are kept on the local machine only** (`run1-siray/images/` is in `.gitignore`), because their display rights were never cleared and this repository is public. `characters.json` and `prompts.md` are the versions from `0671ca4`.
- Notable lessons: FLUX added a D&D logo until game names were taken out of the prompt, and kept "signing" its oil paintings.

## Run 2: OpenMov (22 November 2026)

- 12 characters on Seedream 5 Pro, Nano Banana 2.1, Qwen Image Pro and WAN 2.7 Pro (three each), paid credits. Live from commit `89c621c`.
- Added the same day: the Dwarf Warrior comparisons (one prompt, four models; then the Painted miniature on two models) and character 13.
- `13-dwarf-warrior-miniature-first-try.png` is the first Painted miniature (Seedream). It was framed three-quarter, cropping the base, which led to the builder always asking for full body with that style. Its prompt and notes are in commit `07b254d`.
- Builder fixes that came out of this run, and prompted run 3: greataxes drawn as hand axes, Katari looking like house cats, the Daggerheart ancestry list and descriptions checked against the rulebook, giants that didn't look like giants.
- `characters.json` and `comparisons.json` are the live data at the end of the run; `prompts.md` is the run-2 prompt sheet.

## Run 3: OpenMov (22–24 November 2026)

- 13 characters regenerated on 22 November from the corrected builder (big-cat Katari, insectile Faerie, two-handed greataxe, full-body miniatures, "young adult", unambiguous armour). Same model per character as run 2, paid credits.
- 24 November: four D&D characters added (Warforged Paladin, Tabaxi Rogue, Goliath Fighter, Orc Ranger). The Goliath took three attempts: Seedream left both a mountain pass and a tavern empty, so nothing showed his height; Nano Banana filled the tavern despite "a single character".
- The Orc Barbarian took three attempts too: the first two came out bare-chested, which led to the Barbarian description asking for a fully covered torso.
- The two comparisons were not regenerated in this run: `images/compare/` holds the run-2 comparison images, which were still live at the end of run 3.
- Builder fixes that came out of this run, and prompted run 4: weapons without an article ("carrying longsword"), a paladin in vestments also told to wear polished armour, and "a single character" leaving goliaths with nothing to stand next to.
- `characters.json` and `comparisons.json` are the live data at the end of the run (commit `dc6fc10`); `prompts.md` is the run-3 prompt sheet.

## Run 4: OpenMov (9 December 2026)

- The 14 characters whose prompts changed with the 9 December builder fixes (weapon articles, no armour wording over vestments, room for tall folk), each on the same model as before, plus both Dwarf Warrior comparisons (6 images). Paid credits.
- Clank Guardian was refused once by OpenMov's adult-content check; the identical prompt went through on the second try.
- From the Undead Wizard on, Seedream was run at 3:4 instead of 2:3 by mistake (same model, Seedream 5 Pro), so those images are 1776x2368 JPEGs; Clank Guardian and Dwarf Cleric are 2:3 PNGs (1680x2512). WAN and Qwen came back at 1672x2508 apart from the Dragonborn (1365x2048).
- Sources are in `gallery/run4/` (not tracked) and live in `gallery/images/`. `run4-openmov/` holds the run-4 sheet (`prompts.md`) and the live data at the end of the run (`characters.json`, `comparisons.json`).
- Builder fixes that came out of run 5's planning: the Pathfinder goblin wasn't named, armour lacked an article ("wearing chain shirt"), and "empty hands" clashed with class text.

## Run 5: OpenMov (21 December 2026)

- 11 new characters (18–28) chosen to match search queries, plus remakes of Faerie Sorcerer, Tiefling Warlock and Dwarf Cleric after the 21 December builder fixes. Same model per remake as before; paid credits.
- Every image came out at 3:4 rather than 2:3: Seedream 1776x2368 JPEG, Nano Banana 1792x2400 PNG, Qwen and WAN 1773x2364 PNG. Matched to the sheet by download order and size.
- The Half-Orc Barbarian (WAN, comic book) came out bare-chested despite "torso fully covered"; kept with a note.
- Sources are in `gallery/run5/` (not tracked) and live in `gallery/images/`. `run5-openmov/` holds the run-5 sheet and the live data before run 6.

## Run 6: chat apps (24 December 2026)

- 14 new characters (29–42) made in the image tools of the chat apps themselves: five in the Gemini app (which showed Nano Banana 3), five in ChatGPT and four in Grok. Only Gemini displayed a model name, so the others are credited to the app. Every image was a first try.
- Chat apps have no aspect ratio setting, so each prompt asked for a tall 2:3 image in its Extra notes line. Gemini and Grok returned 832x1248 JPEGs, ChatGPT 1024x1536 PNGs.
- Google's terms were saved as PDFs in `gallery/run6/terms/` (not tracked). OpenAI and xAI block automated saving, and the chat apps' own "terms PDFs" were summaries, not the terms.
- Sources are in `gallery/run6/` (not tracked) and live in `gallery/images/`. `run6-chat-apps/` holds the run-6 sheet and the live data at the end of the run (commit `6cea9c5`).
