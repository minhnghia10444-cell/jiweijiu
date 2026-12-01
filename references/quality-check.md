# Quality Check

Inspect the generated image, not only the prompt.

## Content

- Does the title exactly match the user's name for the drink?
- Are ingredients based on user input rather than visual guesswork?
- If quantities were not provided, were they omitted?
- Do garnish labels identify the correct objects?

## Text

- Read every Chinese character individually.
- Check for missing first or last characters, homophones, substitutions, duplicated characters, and labels partly hidden by smoke or arrows.
- Check the ingredient list against the latest user wording and order. Confirm each item appears once, including similarly named items the user listed separately.
- Check the exact footer wording and placement. Verify deleted headings and taglines are gone and all ingredient lines are still present.
- Confirm no unwanted or illegible text appeared.

## Visual continuity

- Does the poster retain the warm paper, watercolor-pencil rendering, brown handwriting, centered drink, and generous negative space?
- Are glass shape, liquid color, ice form, garnish arrangement, shadows, and existing labels preserved after a local edit?
- Did the requested edit accidentally change the title, dimensions, or layout?

## Serving logic

- Could ash, smoke, fire, powder, or loose garnish fall into an unsafe or unwanted place?
- Are arrows pointing to the correct ingredient?
- Are decorations physically supported and plausible?
- Does the drink remain practical to hold and serve?

## Retry rule

If one defect remains, perform one focused edit naming that defect and repeating all invariants. Do not rebuild the entire poster. If correction causes new collateral damage, repair the collateral damage before delivery or disclose the limitation.
