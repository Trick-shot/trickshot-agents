# UX mistakes ledger

Every row is something the designer did, or skipped, that gave the owner an output they did
not experience as good. Read it before starting a design task. The `ux-critic` checks every
row. Add a row when the owner corrects you.

Format: what happened → what the owner got → rule from now on.

| # | What happened | What the owner got | Rule from now on |
|---|---|---|---|
| 1 | Went straight to a full page in one pass (Malco homepage) | A template look: stacked sections, flat CSS-style drawings, cross-fades. "Doesn't like it at all" | Break the references down first, show 2 to 3 art directions, then build. Craft before coverage |
| 2 | Skipped the loop (grain dashboard) | 4/10: invented patterns, no components, AI-looking KPIs, no domain research | The same loop every time. Never free-ball |
| 3 | Put too much on one screen (Njiani bus tracker) | 65 while the critic said 86: "too much info in one place" | Show only what the next decision needs. Detail goes behind icons, sheets and transitions |
| 4 | Swapped icons for IconScout icons without changing hierarchy or density (Njiani redo) | 50 while the critic said 78 | A better icon on a crowded screen is still a crowded screen. Fix hierarchy first |
| 5 | The critic was the designer in a second mood | Scores 13 to 28 points above the owner's | The critic is a separate agent (`ux-critic`) that scores against the best reference and is compared with the owner's scores |
| 6 | Ran a "quick test" for two variants and guessed their scores | "We are testing the rules, not your hallucination" | Testing a rule set means running the whole loop for every variant. Never shortcut a variant, never guess a score |
| 7 | Drew the screens first, then collected inspiration and audited the screens against it | 20 references that changed nothing. Colour, fonts and layout came from before the research | Research first, then screens. No screen until the Trace page lists the reference behind every part |
| 8 | Built a design system but drew the screens as edited copies | Screens not tied to the components, so the system is decoration | Screens are instances of the design system or the page fails |
| 9 | Showed motion and sound as spec tables | Nothing to see or hear | A film or GIF and real audio at the 2 to 4 key moments. A table alone is zero |
| 10 | Used 5 icons and nothing else from IconScout | The owner pays for a lot more | Use icons, 3D, Lottie and illustrations. Report the count per type |
| 11 | Kept two references that were the same image, and used three-phone promo composites | A board that looks full and is not | Every reference is unique, a real screen, readable at full size, with a take naming the exact element |
| 12 | A "take" praised a mascot while the Breakdown said to avoid mascots | A board that contradicts itself | The critic reads takes against decisions |
| 13 | Same fact differed across screens (soonest slot, three different times) | A booking flow you can't trust | Check each fact (price, time, name) across every screen |
| 14 | Chips and stat tiles with no reference | Invented UI, "AI tells" | No element without a source. If you can't name it, remove it |
| 15 | Empty lower thirds and flat illustrated portraits next to polished references | Screens plainer than the references, scored 82 to 86 | The critic anchors on the best reference. Plainer than the anchor cannot pass |
| 16 | Same model designed and scored | Indicative numbers only | The critic is a separate agent with no access to the designer's reasoning |
| 17 | Shared research between variants without saying so | A comparison that hid a shortcut | Say what is shared. A fair test gives each variant its own research or states the sharing up front |
| 18 | Kept the pirate-site route open (Z-Library) | A refusal and wasted time | Use only the owner's own copies and free, legal sources |
| 19 | Picked icons by name or tag | Wrong icons ("Point Up" was a house) | Look at a contact sheet of the pack before choosing |
| 20 | Figma slips: "Semi Bold" vs "SemiBold" (Inter uses "Semi Bold"), sizes lost when reparenting into a component | Failed calls, 100x100 components | Verify font styles with `listAvailableFontsAsync`. Set sizing modes after reparenting, then `resize()` |
| 21 | The strict critic subtracted points for what a showcase cannot show and scored classy Behance work 52 to 75 (owner: 90 to 95) | A critic nobody could satisfy, so a 95 pass mark was unreachable | Calibrate in both directions: place a design against the owner's scored set first, never subtract for what the format cannot show, and report process failures in a separate gate |
