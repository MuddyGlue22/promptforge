# Comparison prompt: Lizardfolk Ranger in three chat apps

One prompt, pasted unchanged into Gemini, ChatGPT and Grok, for a new comparison page at `/gallery/compare/lizardfolk-ranger/`. Made from the live builder on 25 December 2026.

Why this character: "lizardfolk ranger" is the site's top Google search (7 impressions in the 28 days to 23 December), and lizardfolk are a test of whether a model knows a non-human ancestry. The settings are the ones on the existing Lizardfolk Ranger page (WAN 2.7 Pro on OpenMov), plus the 2:3 note run 6 used, so the new page can link to that one.

## Before you start

- Google's terms from 24 December are already in `gallery/run6/terms/`. OpenAI's and xAI's still need saving from your own browser (File → Print → Save as PDF): https://openai.com/policies/eu-terms-of-use/ (the EU version, which applies in Czechia) and https://x.ai/legal/terms-of-service. Put them in `gallery/run7/terms/`.
- Use the same accounts and plans as run 6, so the three apps match what's already in the gallery.

## For each app

- **Start a new chat.** Paste the prompt below exactly, once.
- **Take the first image**, even if it's worse than you hoped. The page is about what each app does with one try. If the app asks a question, refuses, rewrites the prompt or gives more than one image, write down what happened.
- **Record the model name the app shows**, if any. In run 6 only Gemini showed one (Nano Banana 3).
- **Download the original** with the app's download button (in Gemini, "Download full size"). No screenshots, no re-saving. Keep any watermark.
- Save into **`gallery/run7/`** as `lizardfolk-ranger-gemini`, `lizardfolk-ranger-chatgpt` and `lizardfolk-ranger-grok`, each with the extension it came with. Or leave them in Downloads and tell me the order.

## Worth watching

- **Does she look like a lizardfolk?** A long snout, sharp teeth, a thick tail and green scales, not a human woman with scaly skin.
- **The longbow and the crouch.** "Crouched and alert" with a longbow can come out as standing, or with a short bow.
- **Full body.** In Gemini a full-body framing line once seemed to trip an adult-content check. If any app refuses, note it and don't edit the prompt.
- **The 2:3 shape.** Run 6 got 832x1248 from Gemini and Grok and 1024x1536 from ChatGPT. Keep whatever shape comes back.

## The prompt

Builder link (loads the same settings and gives the identical prompt):
https://tavernportraits.com/?ruleset=Pathfinder+2e&ancestry=Lizardfolk&class=Ranger&gender=Female&age=Adult&build=Athletic&eyes=Gold&skin=Green&expression=Wary&weapon=Longbow&armour=Studded+leather&accessories=Hood&framing=Full+body&setting=Swamp&lighting=Overcast+daylight&pose=Crouched+and+alert&style=Painterly+fantasy+illustration&notes=Tall+portrait+image%2C+2%3A3+aspect+ratio.&target-model=Most+models

```
Generate an image.

SUBJECT
An adult, athletic female lizardfolk, a reptilian humanoid with a long snout, sharp teeth, and a thick tail, portrayed as a ranger, in weathered, earth-toned travel layers, with a quiver, a hunting knife, and road-worn boots. A fantasy tabletop RPG character.

APPEARANCE
eyes: gold, scales: green, expression: wary.

GEAR
wearing studded leather armour, carrying a longbow, accessories: hood.

SCENE
Framing: full-body shot, the entire character visible from head to toe. Pose: crouched and alert. Setting: swamp. Lighting: overcast daylight.

STYLE
Painterly fantasy illustration.

NOTES
Tall portrait image, 2:3 aspect ratio.

REQUIREMENTS
A single character, clearly the focus of the image. Correct anatomy with natural hands. No text, lettering, logos, brand marks, captions, watermarks, signatures, or borders.
```
