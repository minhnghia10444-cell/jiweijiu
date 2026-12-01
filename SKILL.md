---
name: jiweijiu
description: Create and iteratively refine elegant hand-painted beverage or cocktail recipe posters from drink photos, prior posters, or a written concept. Use when the user wants the warm handmade-paper, watercolor-and-colored-pencil, centered-glass, handwritten-annotation visual system or asks to continue an existing poster in that system. Do not use for unrelated graphic design or photorealistic product photography.
license: MIT
---

# Beverage Poster Studio

Turn a drink photo or concept into a polished vertical menu poster, then refine it through precise local edits without disturbing approved elements.

## Route the request

- For a new poster, identify each input image's role: **drink appearance reference**, **style/layout reference**, or both.
- For a follow-up correction, treat the latest approved poster as the edit target and make a local edit.
- Apply the user's latest corrections to the current brief. A corrected ingredient spelling replaces the earlier spelling only. Keep separately listed ingredients and preserve their order unless asked to change it.
- If the user supplies a recipe, use the exact ingredient names and quantities provided. Never invent missing quantities or infer unseen spirits from appearance.
- If the user supplies only a photo, label only visually confirmable features unless they explicitly ask for a proposed recipe.

Read [references/style-guide.md](references/style-guide.md) before creating a new poster or changing the overall look.
Read [references/prompt-templates.md](references/prompt-templates.md) when constructing a generation or edit prompt.
Read [references/quality-check.md](references/quality-check.md) before accepting a result or when revising a failed edit.

## Collaboration behavior

1. Briefly restate the intended change and the elements that will remain fixed. Make a reasonable design choice instead of asking about details that can be inferred safely.
2. Before generating, distinguish visible facts from assumptions. Do not present decorative guesses as ingredients.
3. Generate one polished draft. For follow-ups, edit the latest approved image rather than rebuilding the poster.
4. Inspect the result visually. Check exact Chinese text, arrows, ingredient identity, physical plausibility, and preservation of approved elements.
5. If the requested change succeeded but collateral damage is visible, repair it before handing off. Keep each retry focused on one defect.
6. Report what changed in a short handoff. Mention omitted quantities when the user did not provide them.

## Core editing invariant

For every local edit, state both:

- **Change:** the single requested object, label, ingredient, effect, or region.
- **Keep:** title, all other text, arrows, glass, drink, ice, garnish, paper texture, palette, shadows, margins, dimensions, and composition unless the user requested otherwise.

Use explicit spatial language such as “far-right tip outside the glass” or “upper-right label” when position affects correctness. Do not rely on ambiguous words such as “this side.”

## Text handling

- Quote all required poster text verbatim in the image prompt.
- Prefer a large title, 3–4 short annotation labels, and a compact ingredient block. Use three or more lines when needed for legibility.
- For the original-cocktail series layout, place the ingredient list below the drink and set “原创鸡尾酒系列” as a small, centered footer. Omit the “配方” heading and tasting tagline by default in that layout. Use the user's wording and layout choices for other posters.
- When removing a heading or footer, keep the ingredient list. Clear any dedicated banner or underline that would otherwise be left behind, and match the surrounding paper texture.
- Keep recipe quantities out when none were supplied.
- After generation, read every visible character. Repair missing, substituted, duplicated, or obscured characters.

## Tool behavior

Use the available image-generation or image-editing tool for raster output. Include the smallest number of recent images needed to provide the drink reference and style/edit target. For an edit, repeat invariants aggressively.

If the tool cannot preserve exact text after focused retries, tell the user what remains imperfect instead of claiming success.
