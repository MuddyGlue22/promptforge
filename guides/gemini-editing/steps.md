# Step sheet: editing a portrait in the Gemini app

One conversation in the Gemini app (gemini.google.com): the builder's Goliath Fighter prompt, then follow-up messages written one at a time after looking at each result, the way you'd really use it. The post will show every step exactly as it happened, including any that go wrong.

## Before you start

- **Save Google's terms as a PDF** the day you generate: the Gemini Apps terms and the Generative AI Prohibited Use Policy (browser: File → Export as PDF). These are the site's first images from Google directly, so we want a record of what applied.
- **Start a new chat**, and use it for this and nothing else, so the conversation can be shared later if you choose.
- **Note what the app says about the model.** If the chat shows a model name or mode (for example in the model picker, or on the image), write it down exactly. If it shows nothing, write "not shown". The post will name only what the app displayed.

## For every step

- Paste each image into the Claude chat so we can decide the next edit together. Then type the agreed message into Gemini **exactly**, in the same chat, and keep a copy of what was sent.
- **One try per step.** Don't regenerate or retry. If Gemini refuses, ignores the request or changes something else, that's a result: note it and carry on with the next step.
- **Download each image with the app's download button**; don't screenshot. Keep the file untouched, including any Gemini mark in the corner.
- Save into `guides/gemini-editing/images/` as `step-1.<ext>`, `step-2.<ext>` and so on, with the extension the download came with. Or leave them in Downloads and tell me the order.
- If Gemini replies with text as well as the image, copy that text into the notes at the bottom.

## Step 1: the builder's prompt, unchanged

Builder link (gives the identical prompt): https://tavernportraits.com/?ruleset=D%26D+5e&ancestry=Goliath&class=Fighter&gender=Male&age=Adult&build=Muscular&hair=Bald&eyes=Amber&skin=Grey&expression=Determined&weapon=Greataxe&armour=Half+plate&framing=Full+body&setting=Tavern&lighting=Warm+firelight&pose=Standing+heroically&style=Painterly+fantasy+illustration&target-model=Most+models+%28GPT+Image%2C+Seedream%2C+etc.%29

```text
Generate an image.

SUBJECT
An adult, muscular male goliath, a humanoid of giant descent standing seven to eight feet tall, towering over the people and doorways around them, with skin marked by darker, stone-like patches, portrayed as a fighter, in well-maintained armour, with the disciplined bearing of a trained soldier. A fantasy tabletop RPG character.

APPEARANCE
hair: bald, eyes: amber, skin: grey, expression: determined.

GEAR
wearing half-plate armour, carrying a massive two-handed greataxe with a long haft and a broad, heavy blade.

SCENE
Framing: full-body shot, the entire character visible from head to toe. Pose: standing heroically. Setting: tavern. Lighting: warm firelight.

STYLE
Painterly fantasy illustration.

REQUIREMENTS
A single main character, clearly the focus of the image; other people may appear in the background, smaller, to show their size. Correct anatomy with natural hands. No text, lettering, logos, brand marks, captions, watermarks, signatures, or borders.
```

Things to note: does his height read? Are there other people, and are they standing or seated?

## Steps 2 onwards: edits decided as we go

After each image, we look at what it got right and wrong and agree one follow-up message, usually fixing one thing at a time. Aim for about four to six steps in total. The message actually sent for each step is recorded below.

Worth trying somewhere along the way, if the results allow: making his height obvious, changing just the lighting or pose, and finally asking for something close to the first image, to see how far the character has drifted.

## Step 8: a fresh chat with a changed prompt

The editing run's lesson is "for size, layout or mood, change the prompt instead of editing". This tests it: a **new Gemini chat**, the same Goliath settings, plus one line in the builder's Extra notes box. One try, as before. Save as `step-8.<ext>`.

Builder link (gives the identical prompt): https://tavernportraits.com/?ruleset=D%26D+5e&ancestry=Goliath&class=Fighter&gender=Male&age=Adult&build=Muscular&hair=Bald&eyes=Amber&skin=Grey&expression=Determined&weapon=Greataxe&armour=Half+plate&framing=Full+body&setting=Tavern&lighting=Warm+firelight&pose=Standing+heroically&style=Painterly+fantasy+illustration&target-model=Most+models+%28GPT+Image%2C+Seedream%2C+etc.%29&notes=The+tavern+has+a+low%2C+beamed+ceiling%2C+and+he+has+to+stoop+to+fit+under+the+beams.

```text
Generate an image.

SUBJECT
An adult, muscular male goliath, a humanoid of giant descent standing seven to eight feet tall, towering over the people and doorways around them, with skin marked by darker, stone-like patches, portrayed as a fighter, in well-maintained armour, with the disciplined bearing of a trained soldier. A fantasy tabletop RPG character.

APPEARANCE
hair: bald, eyes: amber, skin: grey, expression: determined.

GEAR
wearing half-plate armour, carrying a massive two-handed greataxe with a long haft and a broad, heavy blade.

SCENE
Framing: full-body shot, the entire character visible from head to toe. Pose: standing heroically. Setting: tavern. Lighting: warm firelight.

STYLE
Painterly fantasy illustration.

NOTES
The tavern has a low, beamed ceiling, and he has to stoop to fit under the beams.

REQUIREMENTS
A single main character, clearly the focus of the image; other people may appear in the background, smaller, to show their size. Correct anatomy with natural hands. No text, lettering, logos, brand marks, captions, watermarks, signatures, or borders.
```

Things to note: does he stoop under the beams, and does his height read? Is he still recognisably the same kind of goliath as steps 1-7 (it's a new image, so he won't be identical)?

## Notes (fill in as you go)

- Date: 16 December 2026, one Gemini chat, about 17:20–17:36.
- Model or mode the app showed: "Creating your image with Nano Banana 3" (screenshot: images/model-name.png).
- Images: 864x1152 JPEG (3:4) every step; no aspect ratio was asked for.
- Shared chat link: not made.
- Step 1: builder prompt above. Good goliath (grey skin with stone patches, half-plate, long double-bladed greataxe) in a busy tavern, but nothing near him shows his height: everyone is seated or far back. Lighting fairly flat rather than warm firelight; eyes pale yellow-green rather than amber.
- Step 2: "He should look seven to eight feet tall, but nothing here shows it. Add an ordinary human tavern-goer standing right beside him, facing the viewer, so the top of the man's head only reaches the goliath's chest. Keep the goliath, his armour, his axe and the tavern exactly as they are." Man added at chest height, everything else untouched (smallest change of the run). But he faces us with a mug and smile, standing behind the axe blade: reads as two characters.
- Step 3: "The man beside him makes this look like a picture of two people. Move him a few steps back and to the right, clear of the axe, walking away towards the fireplace with his back to us and his mug in hand. He should still be close enough that you can tell the top of his head would only reach the goliath's chest. Keep the goliath, his armour, his axe and the rest of the tavern exactly as they are." Man moved back, mostly side-on, heading for the door. Goliath unchanged. Unasked: the two drinkers by the fire and their table vanished; light slightly cooler. Height now suggested rather than measured.
- Step 4: "The prompt asked for warm firelight, but the room looks evenly lit and slightly cold. Make the fire and the lanterns the main light: a warm orange glow on his armour and face, with deeper shadows in the corners of the tavern. Change nothing else." Barely visible change: measured about 10% darker and warmer overall, nothing else moved.
- Step 5: "Now change only his pose: he is walking towards the bar, stooping slightly so his head clears one of the low ceiling beams, with the greataxe resting on his shoulder. Keep his face, skin, armour, the axe itself, the man walking away and the tavern the same." Axe on his shoulder, same double-bladed axe; still clearly the same goliath after a full redraw. Ignored: stooping and walking; he stands upright with lots of headroom, so he looks less tall. Unasked: fireplace redrawn bigger with a stronger fire.
- Step 6, attempt 1: "He isn't stooping, and there's lots of room above his head. Make him tall enough that his head would hit the nearest ceiling beam, so he has to bend his neck and duck under it. Keep the axe on his shoulder and everything else the same." Gemini: "I encountered an error doing what you asked. Could you try again?" (screenshot: images/step-6-error.png)
- Step 6, attempt 2: same message, same error.
- Step 6, attempt 3: "Lower the ceiling beam just above him so it almost touches the top of his head, and have him tilt his head down slightly to clear it. Keep everything else the same." Head tilted down slightly (reads as a glare); beam not moved. Nothing else changed.
- Step 7: "Put him back in the pose from the very first image: standing upright facing us, holding the greataxe low and diagonally across his body with one hand. Keep everything else as it is now." Pose back almost exactly as step 1. Measured closest to step 4 (closer than step 4 was to step 3): it appears to have gone back to the step-4 image rather than undoing the pose on step 6, so the bigger fire and head tilt from steps 5-6 are gone too, despite "keep everything else as it is now". The man walking away and the missing drinkers remain.
- Step 8 (new chat, builder prompt with the Extra notes line, one try): a new image, not an edit. The ceiling is properly low: the beams sit just above his bald head, so for the first time his height reads from the room itself, with seated drinkers around him much smaller. Not a clear stoop (he stands nearly upright, chin slightly down), probably pulled by 'standing heroically'. Warmer firelight than step 1. Same kind of goliath (grey, stone patches, half-plate) but a new face and a single-bladed axe with a back spike instead of the double-bladed one.
