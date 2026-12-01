# Prompt Templates

Adapt these templates rather than copying irrelevant fields.

## New poster

```text
Use case: ads-marketing
Asset type: vertical beverage menu poster, 2:3 portrait
Primary request: Create an original poster for “[TITLE]”.
Input images: [identify drink appearance reference and style reference separately].
Scene/backdrop: warm ivory handmade paper with subtle fibers.
Subject: [accurate glass, liquid, ice, garnish, bubbles, condensation].
Style/medium: refined watercolor and colored-pencil illustration with fine warm-brown ink outlines.
Composition: large title above; centered drink; 3–4 short handwritten annotations with curved arrows; optional ingredients below the glass; optional approved footer at bottom; generous margins.
Text (verbatim): Title “[TITLE]”. Labels: “[LABEL 1]”, “[LABEL 2]”, “[LABEL 3]”. Ingredients: “[EXACT INGREDIENT TEXT]”. Footer, if requested: “[FOOTER]”.
Constraints: preserve visually confirmed details; all required Chinese text complete and legible; original artwork; no invented quantities.
Avoid: dark background, clutter, brands, watermark, extra text, photorealism.
```

## Local object edit

```text
Use case: precise-object-edit
Input image: the immediately preceding approved poster is the edit target.
Change only: [exact object and exact spatial location].
Primary request: [replacement or adjustment].
Critical invariants: Keep [list title, every unaffected label, arrows, glass, liquid, ice, garnish, paper texture, shadows, margins, palette, dimensions, composition].
Constraints: no other changes; no new text.
```

## Text correction

```text
Use case: precise-object-edit
Change only the [position] label from “[OLD]” to exactly “[NEW]”. Preserve the same handwriting, color, size, position, and arrow.
Keep all other text and artwork exactly unchanged.
Do not place smoke, garnish, arrows, or highlights over the corrected characters.
```

## Add a recipe without quantities

```text
Add a centered ingredient list below the glass. Wrap it across as many lines as needed for clear handwriting.
Text (verbatim):
“[INGREDIENTS LINE 1]”
“[INGREDIENTS LINE 2]”
Add more lines as needed. Use only supplied quantities. Preserve existing labels and artwork.
```

## Original-cocktail series footer

```text
Add “原创鸡尾酒系列” exactly once, centered in the bottom margin beneath the ingredients, in smaller warm-brown handwriting. Keep every ingredient line and its order. Omit the “配方” heading and tasting tagline, and restore warm paper texture where either is removed.
```

## Physical-plausibility correction

Describe the inside/outside relationship explicitly. Example:

```text
Only the far-right tip projecting beyond the outside of the glass may smolder. The interior-facing end must remain clean and unlit. Smoke and ash must stay outside the glass opening so nothing can fall into the drink.
```
