---
name: books-interface-and-usability
description: Rules from Getting Real, Task-Centered UI Design, Design Methods, Search UIs, NN/g and Laws of UX
---
# Interface and usability rules from the free books

Read this before designing any screen or flow. Sources are listed in `books-library.md`.

## Getting Real (37signals, free online), interface chapters
- Interface first: design screens before code. They are cheap to change, and they are the product.
- Epicenter design: design the page's core element first (the thing the page exists for). Navigation, footer and chrome come last.
- Three states per screen: regular, blank (first use, no data) and error. Design all three; the blank state is the first impression.
- Blank slate: say what this page is, what to do next, and show a sample of it full.
- Get defensive: find the screens where users get stuck (errors, failures) and design them as carefully as the happy path.
- Context over consistency: a control may differ from page to page when the step needs it. Add nothing just to match the rest.
- Copywriting is interface design: button and label words are design. Use the audience's words, short, no jargon.
- One interface: no separate admin look. Editing lives in the normal screens.
- Work large to small. Skip fine details early, refine once the whole works.
- Half, not half-baked: cut the idea in half, then cut again. Say no to features by default; they must earn their place.
- Avoid preferences: decide the default yourself (no "25/50/100 per page" setting).
- Zero training: inline help where users get confused, not a manual.
- Use real words in designs, never lorem ipsum, so field lengths and tables are true.

## Task-Centered UI Design (Lewis and Rieman, free PDF)
- Borrow first from proven apps and the platform's own kit. Invent only for a central feature and only after a precedent check.
- Cluster related controls in titled blocks. Visibility follows frequency of use.
- Design in grayscale first; colour only supplements meaning, never carries it alone.
- Name real users, with real tasks written as complete jobs (inputs, steps, outputs), not features.
- Cognitive walkthrough per action: will the user want to do it, see the control, recognise it, and get feedback that confirms it?
- Back-of-envelope action analysis: count the steps (about 2 to 3 seconds each). If a frequent task is long, redesign.

## Design Methods (Amy Ko, free online) and critique
- Define inputs, outputs, state and events before drawing.
- Signifiers show what can be acted on; feedback explains what the system did; do not hide key controls in menus.
- Make the current mode obvious; prefer modes that end when the action ends.
- Critique with specifics tied to elements, give reasons and alternatives, say what works too, and define "good" for this context. Banned words without a definition: "intuitive", "user-friendly".

## Search UIs (Hearst, free online)
- Informative feedback, user control, low memory load, shortcuts, easy undo, simple error handling, closure on each task, and care for small details and aesthetics.

## Nielsen's 10 heuristics (NN/g) and Laws of UX
- Run the 10 heuristics as a review pass: status, real-world match, control and exit, consistency, error prevention, recognition over recall, shortcuts, minimal design, plain-language errors, help.
- Apply: Hick (fewer choices), Fitts (big near targets), Miller (chunk), proximity/common region (group by space and containers), Jakob (follow conventions), Doherty (respond under 400 ms), peak-end (make the high point and ending strong), Tesler (move complexity, do not pretend it vanished), Zeigarnik (show unfinished state to bring users back).
- Mobile (NN/g): content over chrome, save state, short tasks, bigger targets, minimal typing, use device hardware, work on poor networks, undo for accidental taps.
