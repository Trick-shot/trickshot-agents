# UX designer test log

Every test of the `ux-designer` rules is recorded here: what was run, on which model, what the critic and the owner scored, and where the files are. Add a new entry at the bottom after each test. Scores from the critic are indicative only: the same model family designs and judges.

How to read the scores: the owner scale (95 = as good as the best reference designs the owner picked). The old self-critic scored on a looser scale and is kept below only for history.

## Test history

| Date | Test | Model | Critic | Owner verdict | Where |
|---|---|---|---|---|---|
| 2026-12-16 | DJ request app, ARCLAYER homepage | Opus/Sonnet | self-critic | Loved | `ux-samples/` |
| 2026-12-16 | Malco homepage v2 | Sonnet | self-critic | Disliked: template look, inspiration ignored | `ux-samples/malco-home-v2/` |
| 2026-12-17 | Grain dashboard | Sonnet | self-critic | 4/10: loop skipped | `ux-samples/grain-dashboard/` |
| 2026-12-17 | School dashboard | Sonnet | self-critic 82+ | "Improved, spot on", weak typography | `ux-samples/school-dashboard/` |
| 2026-12-17 | Bus app Njiani | Sonnet | self-critic 86 | 65 | `ux-samples/bus-tracker/` |
| 2026-12-17 | Njiani onboarding | Sonnet | self-critic 84 | 85 | `ux-samples/bus-tracker/onboarding/` |
| 2026-12-17 | Njiani IconScout rework | Sonnet | self-critic 78 | 50 | `ux-samples/njiani-iconscout/` |
| 2026-12-17 | Doctor booking A/B/C, quick version | Sonnet | self-critic | Rejected: the rules were not really run | `ux-samples/doctor-booking/` |
| 2026-12-17 | Doctor booking A/B/C, full loop | Sonnet | self-critic B 65→76→82, C 78→86 | Said the critic was too lenient; set target 95 | `ux-samples/doctor-booking/full-loop/` |
| 2026-12-17 | Strict `ux-critic` calibration | Sonnet | UMO 92, NEREIDA 91, Rayah 88; our A 45, B 62, C 70 | Owner: good designs deserve 90+, so the critic was recalibrated | PR #7 |
| 2026-12-20 | **Test 2**: doctor booking, clean full loop | Sonnet | 80 → 82 → 84 → 85 | Awaiting | see below |

## Test 2: doctor-appointment app, Sonnet, strict critic

- Brief: book a cardiologist at Riverside General (fictional) in five mobile screens, plus 5b Getting there. Seven states, 18-row control table, three short films with sound.
- Figma: file `CYeJ9Vp7a98qxXldN8L3RB`, pages `T2·0` to `T2·10` (Cover, Inspiration, Breakdown, Story & IA, Trace, Design system, Screens, Flows & states, Motion & sound, Critic, Resources).
- Exports: `/mnt/project-files/ux-samples/doctor-booking/test2/` (`png/`, three films as mp4 and gif, `reel_all.mp4`).
- Loop followed in full: inspiration (24 references, 3 sources), breakdown, story and IA, trace, design system (tokens, 7 text styles, about 25 components), screens built from instances, states, motion and sound, strict critic.

### Critic rounds

| Round | Score | Pages failing | What was fixed next |
|---|---|---|---|
| 1 | 80 | 5 of 10 | Floor plan and site map drawn, hero header, masters fixed, films re-rendered, Resources page |
| 2 | 82 | 6 of 10 | Cover rebuilt, maps labelled, Trace rows, old components retired, states C and D |
| 3 | 84 | 3 of 10 (Inspiration, Design system, Resources) | Maps redrawn with walls and routes, shadows, "turn right" everywhere, stat labels, screen 4 one title and one fee, inert toggle removed, states C and D facts, films re-rendered |
| 4 | 85 | 4 of 10 (Inspiration, Breakdown, Story & IA, Resources) | Stopped on purpose. Breakdown, Story and Flows text corrected afterwards (not re-scored) |

Target was 95 with every page PASS. It was not reached.

### What held the score at 85

- Maps are still labelled boxes, flatter than the best references (App Store hospital maps).
- No rich, image-led moment: one grey 3D calendar, no Lottie, one illustration. The Resources page failed because paid tools were not used to the maximum.
- The App Store reference crops cannot be recaptured (no browser in this session), so that source is unreadable. There is no Dribbble source.
- Process pages drifted from the built screens after each fix round (see ledger rows 12 and 13).

### Resource ledger

| Tool | Used |
|---|---|
| Figma AI | 7 image credits (3 gemini outputs wasted: illustrated style; 4 gpt-image-2.5-flare: Chen twice, Haddad, Fischer) |
| IconScout | 11 line icons (pack 247884 and a stethoscope), 5 specialty icons reused from pack 68556, 1 3D "Approved Schedule", 1 no-results illustration. 0 Lottie |
| Free | SND kit 02 (MIT, `snd-lib`), iOS UI kit, Google Fonts (Plus Jakarta Sans, Fraunces) |
| Drawn in file | maps, chevrons, tick, star |

### Honest limits

- Same model family designs and judges, so the scores are indicative, not proof. The owner is the only ground truth.
- Portraits are AI placeholders. Films are composed from Figma frames, not a prototype. Audio is not judged by the critic.

### Lessons logged from this test

- Regenerate the Cover from the final screens at the end of every round (it showed round-1 screens after round 2).
- Fix a fact once, then search every page for it (nearest times, turn left or right, "toggle"). Process pages drift.
- Figma API: copy signed upload URLs exactly; one page switch per call; `skipInvisibleInstanceChildren=false` to find hidden nodes; a vector's x and y are its bounding-box origin; absolute-positioned children are clipped by a hugging frame; screenshots cap near 1024 px, so clone and `rescale(2)` for film frames.
- IconScout `list_pack_assets` needs the pack slug (for example `tooth-icon-pack_311792`), not the numeric id.
