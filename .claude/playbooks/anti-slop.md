# Anti-AI-slop checklist (from proven, high-rated sources)

Distilled on 16 Dec 2026 from the most-starred design skills on GitHub. The owner asked for
proven sources only: projects with tens of thousands of stars, open licences, and updates in
December 2026. Re-check these sources at each `/retro` and pull in their new rules.

| Source | Stars (Dec 2026) | Licence | What we take from it |
|---|---|---|---|
| [anthropics/skills](https://github.com/anthropics/skills) (`frontend-design`) | ~208k | see repo | Commit to one bold aesthetic direction; no default fonts or layouts |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | ~164k | MIT | Style, palette and font-pairing database by product type |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | ~130k | MIT | Show the real thing on every screen; one section per screen |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | ~127k | Apache-2.0 | "Refuse" list, modes (Persuade/Operate/Read/Experience), critique rubric, iOS and Android notes |
| [Nutlope/hallmark](https://github.com/Nutlope/hallmark) | ~71k | MIT | "The Floor" rules, never invent facts, the material ask, `sloplint` |

The designer applies this list in Figma at every checkpoint. The engineer and code reviewer
apply it in code. In a coding session that can install skills, prefer running the real
skills: Impeccable for critique and audit, and Hallmark's `sloplint` on built pages.

## 1. Pick the mode before the look (Impeccable)
- **Persuade** (landing pages, marketing): bold and distinctive, with real imagery.
- **Operate** (apps, dashboards): scanability and consistency; use the patterns users know.
- **Read** (docs, articles): structure for comprehension.
- **Experience** (portfolio, showcase): the work leads and the chrome recedes.

Ambition scales with the mode. Serious products show ambition through precision, not
spectacle.

## 2. Never (fix before showing the owner)
Page structure:
- A grid of same-size cards with icon + heading + text used as the page structure. Never a
  card inside a card.
- The hero-metric template: big number, small label, supporting stats, accent colour.
- An eyebrow or kicker label above every heading, or labels in tracked capitals.
- Section numbers (01 / 02 / 03) when the order means nothing.
- The default run of sections: hero → three features → steps → stats → testimonials → email
  band. Build the page from what real sites in that category contain (the menu, the lineup,
  the fleet, the product) instead.
- A modal for a task that doesn't need one.

Surfaces:
- Purple-to-blue gradients, gradient text, glass and blur used as decoration.
- A coloured bar down one side of a rounded box.
- Hard offset shadows outside a deliberate neo-brutalist style.
- Sparklines, progress rings and soft rounded rectangles standing in for real content.
- Monospace used as a "techy" costume rather than for code or data.
- Emoji or Unicode symbols as icons, or hand-drawn browser or OS windows.
- Geometric masks faking a photo cut-out: make a real cut-out asset instead.
- Choosing light or dark by category instead of by where and when the product is used.
- One italic word inside a roman headline. Middle-dot meta strings, arrows glued to link text,
  decorative status dots.

Content:
- **Never invent** a metric, testimonial, client logo or case-study count. Missing facts get a
  labelled slot, and we ask the client for them.
- No slop copy: "Unlock", "Elevate", "Seamless", "Empower", "Revolutionise", "In today's
  fast-paced world". Use the product's own language. A button names its action.
- "Clean and modern" is not a tone. Choose an extreme: editorial, brutalist, soft,
  utilitarian, luxury, playful, technical or austere.

## 3. Always
- **Show, don't describe** (Taste, Hallmark): the real product, place, people or result on
  every screen, and a different picture in each section. Every promise in a headline is
  pictured. No empty background areas.
- **Hero**: a headline of about 7 words or fewer, one sentence of 12 words or fewer, and one or
  two actions. All of it visible at 1280×800 without scrolling.
- **One idea per screen, set big**: about 6–9 sections. Fullness comes from scale and
  pictures, never from more words.
- **Page invariants**: one primary button style, one container width, one radius per nesting
  level. More left-aligned heading groups than centred ones.
- **Type**: at most 2 families, body 16 px or more, chosen faces rather than system
  defaults, and tabular numbers for data.
- **Controls** designed in every state: default, hover, focus, pressed, disabled, loading,
  error, success.
- **Motion**: animate transform and opacity only, with one purposeful reveal. Always provide a
  reduced-motion version.
- **The material ask**: every delivery ends by listing each image or content slot, its size,
  what belongs there, and the one piece of client material that would most improve the work.

## 4. The final check
Before a checkpoint, run `design:design-critique` (or Impeccable `critique` where it is
installed) against this list. Report the result honestly, for example: "2 items left, waived
because…". A claimed pass that didn't happen is slop too.
