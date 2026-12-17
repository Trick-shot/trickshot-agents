# UI/UX principles and numbers (from Figma's resource library)

Distilled from a full read of figma.com/resource-library (348 articles), /best-practices (25)
and the /solutions pages (316), December 2026. Use this as the measurable checklist behind
every screen. The reports (/reports) sit behind a form that asks for personal data, so they
were not read. Promo for Figma's own AI tools is left out.

## 1. The numbers (check every screen against these)
| Thing | Rule | Why |
|---|---|---|
| Grid | 12 columns desktop, 8 tablet, 4 mobile; 8pt spacing grid, 4pt for type and small gaps | One rhythm for every gap |
| Body text | 16px minimum on web and mobile; H1 around 40–56px on desktop | Readable without zoom |
| Line height | Body x1.4–1.6 (snap to multiples of 4); headings x1.1–1.25 | Dense headings, airy body |
| Line length | 50–80 characters (about 10 words) | Longer lines lose the eye |
| Type styles | 2 families at most, 2–3 weights; a type scale, not ad-hoc sizes | Consistency reads as quality |
| Colour mix | 60% base, 30% secondary, 10% accent; one accent for actions | The eye finds the action |
| Contrast | 4.5:1 text, 3:1 large text (24px, or 19px bold), 3:1 icons, borders and focus rings (WCAG 2.2 AA) | Legal and usable |
| Text spacing | Layout survives line height 1.5x, letter spacing 0.12em, paragraph spacing 2x (WCAG 1.4.12) | Users override styles |
| Touch target | 44x44pt iOS, 48x48dp Android; never under 24x24 (WCAG 2.5.8) | Fingers, not cursors |
| Motion | Micro-interactions 100–200ms, screen transitions 200–400ms, ease-out in, ease-in out; never linear | Feels physical |
| Video clips (AI) | One action per 5–10s clip; plan several clips for a story | Models drift on long clips |

## 2. Seven UI principles (name the one each decision serves)
1. **Hierarchy**: one focal point per screen; size, weight, colour and position set the reading order.
2. **Progressive disclosure**: show what the step needs, keep the rest one tap away, and show where the user is (step 2 of 4).
3. **Consistency**: same action, same look, same place. Internal (our system) and external (platform patterns users already know: logo goes home, cart top right, bottom nav on mobile).
4. **Contrast**: for meaning and focus, not decoration.
5. **Accessibility**: the numbers above, plus focus order, labels, alt text, no colour-only meaning.
6. **Proximity** (Gestalt): related things close, groups separated by more space than items inside them.
7. **Alignment**: everything sits on the grid; one alignment edge per block.
Also: Fitts's law (big, near targets for frequent actions), Hick's law (fewer choices per step),
Jakob's law (users expect our site to work like the sites they already use).

## 3. Components and states
- Every interactive component has 5 core states (default, hover, pressed, focus, disabled) and the
  functional ones it needs (loading, success, error, selected). Map them in a state diagram before UI.
- A disabled control says why ("Add a delivery address to continue"), or stays enabled and explains on tap.
- Buttons start with a verb that names the result: "Create account", "Book table", never "Submit" or "OK".
- Errors say what happened and how to fix it: "Payment failed. Check your card details and try again."
- Empty states teach the next action; loading uses skeletons shaped like the content.
- Variants only where they map to code props; nest base components instead of multiplying variants.
- Stress-test with real data: 200-item lists, 40-character names, missing photos, slow network, error replies.

## 4. Tokens and design system
- Three layers: primitive (blue-500, space-16) → semantic (color-action-primary, space-section) → component (button-bg).
- Semantic tokens point to primitives, never to other semantic tokens. Themes (light/dark, brand) are variable modes.
- A token's name says what it is for. One name per component, the same in Figma and code.
- Brand rules are measurable ("accent only on primary actions, max 10% of a screen"), never adjectives ("bold, friendly").

## 5. Process facts worth keeping
- **User flow**: one flow per task: user + goal → entry point → meaningful steps → decision points → success end state.
- **IA** is the organisation, labels, navigation and search; the sitemap is only one view of it. Do it before UI.
- **Personas** come from research (or market research when there are no users yet); goal-directed personas suit most of our work.
- **Wireframes**: skip low fidelity when the pattern is known; use real content, not lorem ipsum, for content-heavy screens.
- **Mood board**: goal keywords first, hero image in the centre, a note on each reference saying why it is there.
- **Research by stage**: discover (interviews, competitor teardown) → define → evaluate (usability tests, 5 users find most issues).
- **Validation** runs through the whole design, not only at handoff: click-through prototype, variables for logic, edge cases.
- **Hamburger menu** hides navigation: use it only for secondary links; primary navigation stays visible (bottom bar on mobile).
- **Mobile-first**: start from a content inventory and the smallest screen, then add.

## 6. Trust and conversion (from Figma's 2026 consumer survey articles)
- Fake urgency backfires: countdown timers and "only 2 left" made about a third of shoppers suspicious and about a quarter leave. Use it only when true.
- Hidden fees and pop-ups are the top frustrations: show the full price early, no entry pop-ups.
- One typo makes two thirds doubt the whole site: proofread every string.
- Landing pages: one goal, a CTA that changes with the journey (learn → try → buy), social proof near the CTA, real photos, a calculator or quiz when the choice is complex. A sticky CTA on long mobile pages.
- Pricing: 3 tiers, highlight one, show what is included in plain words.

## 7. Making images, clips and 3D with AI
- Image prompt order: subject + action → medium and style → lighting (direction, colour temperature) → setting → mood. Name materials ("matte ripstop nylon"), lens and shot size ("85mm, waist-up").
- Video prompt: one action per clip, a named camera move ("slow push-in", "orbit left"), phrased positively ("steady camera", not "no shake").
- Character or product consistency: a clean reference image → a multi-angle sheet (front, side, back, three-quarter) → reuse it in every prompt. Drift comes from generating each shot without the reference.
- Product photos: sharp, evenly lit, neutral background, full-resolution source; say what must not change (logo, seams, colour).
- Generate with 2–3 models from the same prompt and compare side by side before choosing; upscale and relight the winner rather than regenerating.
- Cinemagraph: one region moves, the rest is still; export MP4/WebM for the web, GIF only inside Figma.

## 8. Advice to ignore (it conflicts with the rules above)
- "Trend" lists that push neumorphism (fails contrast), heavy glassmorphism on content (fails contrast without a solid fallback), gamification and urgency timers on business sites. Use a trend only when it passes the numbers and the trust rules.
- Solution pages that say "describe your site and AI builds it": generic one-prompt output is what our anti-slop rules exist to prevent. Use AI for assets and variations, not for the layout.
