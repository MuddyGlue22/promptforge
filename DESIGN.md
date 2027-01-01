# Design: Tavern Portraits

The locked system. Every Hallmark run reads this first and pages share it. Change it on purpose; the file is the rule.

## System
- Genre: editorial
- Shape of the first page: app screen (the builder), with the gallery as Gallery Hang and prose pages as Long Document
- Theme: Atelier (deal 3/3, 19 December 2026)
- Axes: light/roman-serif/cool · posture: restrained
- After dark: a composed dark theme follows the device setting (`prefers-color-scheme`), with no toggle. See Dark theme below.

## Tokens
`public/tokens.css` is the source of truth. The roles:
```css
:root {
  --color-paper: oklch(94.5% 0.010 76);  --color-paper-2: oklch(91.8% 0.013 74);  --color-paper-3: oklch(88% 0.015 72);
  --color-ink: oklch(19% 0.024 52);  --color-ink-2: oklch(31% 0.018 54);  --color-muted: oklch(47% 0.014 60);  --color-rule: oklch(81% 0.011 70);
  --color-accent: oklch(41% 0.075 248);  --color-accent-ink: oklch(96% 0.008 76);  --color-focus: oklch(50% 0.095 248);
  --font-display: "Sentient", Georgia, serif;  --font-body: "Hanken Grotesk", system-ui, sans-serif;  --font-mono: ui-monospace, "SF Mono", Menlo, Consolas, monospace;
  --radius-card: 0;  --radius-pill: 3px;  --rule-hair: 1px;  --shadow-card: (the cotton-stock shadow in tokens.css);
}
```
### Dark theme
The same atelier by lamplight, in a `prefers-color-scheme: dark` block at the end of `tokens.css`. Only the colour roles, the card shadow and the fibre texture change, so every rule in `styles.css` works in both themes. Never add a colour outside the roles.
- Paper is a warm charcoal wall (`oklch(17% 0.010 60)`); cards, mats and fields are a step lighter (`22.5%`), so stock still reads as held in front of the wall. Depth comes from lightness and a deeper black shadow, not from glow.
- Ink is warm bone (`92%`), ink-2 `82%`, muted `68%`. The slate accent lifts to `76%` and the focus ring to `74%`, still under 4% of a screen.
- Contrast, measured: body text 15.1:1 on paper and 13.5:1 on cards; muted 6.6:1; the primary button 15.1:1; the focus ring 8.4:1. Check any new pair in both themes.
- Portraits keep their mats and are never dimmed or filtered in dark mode.

The spacing scale, the type scale, the easings and the durations are the scaffold's and live in `tokens.css`. `public/base.css` holds the shared base rules.

Fonts are self-hosted in `public/fonts/` (Sentient 300 and 400 under the ITF Free Font License, Hanken Grotesk 400 under the OFL; both licences sit beside the files). Never load fonts from a third-party server: the privacy page says no font service receives the visitor's IP address.

## Pictures
- Gallery portraits are never filtered, cropped or retouched. They hang in a cotton mat (`.mat`, or the mat rules on `.card img` and `.character-img img`) with a wall label below: title in Sentient 400, model in ink-2, style in muted.
- Mono is for prompts only (the builder output and `.prompt`).

## Controls
- Primary: ink fill, paper text · 3px radius · 44px. One per page: Copy prompt on the builder, Try this character on gallery pages.
- Secondary: 1px ink outline, transparent; on hover a paper-2 fill with a 2px ink edge, so it never looks like the primary · same radius and height.
- Fields: card-coloured, 1px muted edge, inset focus outline in the slate focus colour.
- The slate accent stays under 4% of a screen: link underlines, the drop cap, the focus ring, the copied state.

## Motion
- Character: still. Colour changes on hover at 220ms; no reveals; under reduced motion everything ends at once.

## Exports
`public/tokens.css` in this project. Tailwind, DTCG or shadcn blocks are added here on request.
