---
name: books-visual-craft
description: Visual craft rules from Refactoring UI tips, type and colour articles, icon studies, IconScout use
---
# Visual craft rules (type, colour, icons, hierarchy)

Read before the design-system and screens stages. Sources in `books-library.md`.

## Hierarchy and spacing (Refactoring UI chapter list)
- Start from the feature, not the layout. Pick a personality (serious, friendly, premium) and limit choices.
- Not everything deserves equal weight: raise the primary, soften the secondary. Size alone is not hierarchy; use weight and colour too.
- Labels are a last resort; show the value and let context explain it.
- Begin with too much white space, then tighten. Define a spacing and size scale first. Avoid ambiguous gaps between groups.
- Use fewer borders: use shadow, background tone or space instead.
- Do not neglect empty states. Add depth with a consistent light source and layered shadows.
- Do not use grey text on coloured backgrounds; tint the grey instead.

## Colour
- Build from one base colour: darker = lower brightness and higher saturation, lighter = higher brightness and lower saturation. Do not darken with black.
- Define shades up front (you need more than you think), greys may carry a hue, and never use colour alone to convey meaning.
- No pure black text on pure white, and no pure black background with white text: use dark grey (halation and eye strain). Keep a high-contrast mode for low vision.

## Type (Better Web Type, Web Style Guide)
- Base size 100% (16px), sizes in rem. Body text near 18px or larger on mobile.
- Line height 1.3 to 1.7 (more for long lines). Line length 45 to 75 characters, aim 55 to 65.
- No justified text; do not centre paragraphs longer than 2 to 3 lines.
- Use at most 6 heading sizes from a modular scale and 3 to 4 heading levels. Prefer humanist sans or a serif; avoid fonts where I, l and 1 look alike.

## Icons (Smashing, NN/g and UX Movement studies)
- Label icons: users predicted the result of labelled icons 88% of the time, unlabelled 60%, app-specific unlabelled 34%. Icon-only only if space is tight AND the icon is standard or has a physical analogue.
- One consistent icon set; simple and schematic; familiar metaphors (check competitors); avoid heart and star ambiguity; do not port icons between iOS and Android.
- Icon left of the label. Targets at least 44x44 pt (Apple) or 48x48 dp (Google) with space between.
- Solid icons are often recognised faster than outline ones; keep the cue that identifies the object (the tail on a chat bubble).
- Test with first-time users for recognition before launch.

## Using IconScout well
- Choose assets by looking at a contact sheet of the pack, never by name or tags (names lied in practice).
- Recolour illustrations, 3D and Lottie to the brand palette before placing them. A clashing asset looks pasted on.
