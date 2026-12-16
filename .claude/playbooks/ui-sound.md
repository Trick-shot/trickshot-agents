# UI sound

Read when designing any product: sound makes meaningful moments feel real (Duolingo's
lesson-complete chime, an exchange's payment ding). Learned on a grain-trader dashboard, 2026-12.

## Free kit to start with
- **snd-lib** (npm `snd-lib`, snd.dev): MIT code, audio free for commercial use (sound designers
  keep the copyright). Kits: SND01 "sine" (soft, best for business tools), SND02 "piano"
  (warmer, consumer apps), SND03 "industrial". Sounds: button, caution, celebration, disabled,
  notification, select, swipe, tap, toggle_on/off, transition_up/down, type, progress_loop.
- For React the engineer can use snd-lib directly or `use-sound` (Howler) with the same files.
- The audio sprite is in the package (`assets/sounds/sprite/01/audioSprite.mp3` + `.json` with
  start/end per sound), so a demo can be mixed with ffmpeg `atrim` + `adelay` + `amix`.
- Paid kits only when the brand needs a unique sound (owner approves).

## Rules
- Sound marks real events: money arrives (celebration, about 1 s), something finished
  (notification, 0.3 s), risk (caution, once, never looping), confirm (button, 0.1 s).
  Toggles and tabs get a very soft click at most. Silent for hover, typing, scrolling,
  page load and background refresh.
- Volume 20–45%, short (under 0.3 s except the money chime), one at a time with a priority:
  caution, then celebration, then notification, then UI.
- Always a visible "Sounds on/off" switch, saved per user; first sound only after a click
  (browsers require it); quiet hours keep only caution.
- Never the only signal: every sound has a visual change (toast, chip, ring).
- Mobile: pair with haptics and respect silent mode.

## How to present it
- A sound map table in Figma (event, sound, length, volume, rule) next to the screens.
- An MP4 demo with the sounds mixed in at the moments they fire, plus a silent GIF in Figma.
