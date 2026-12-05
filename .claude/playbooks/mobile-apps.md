# Mobile apps (iOS and Android)

## Platform and kit
- Follow Apple's Human Interface Guidelines closely, because App Store review is the stricter
  gate and blocks apps that break them. (learned on a rental app, 2026-12)
- Build every system part (status bar, toolbars, tab bar, sheets, alerts, keyboard) from Apple's
  current UI kit in Figma ("iOS and iPadOS 27" in 2026-12), because hand-drawn copies drift from
  what the phone shows. (learned on a rental app, 2026-12)
- Design once for both platforms: Android keeps the same screens, copy and flows, swaps the
  phone's own parts for their Material 3 equivalents, uses 48dp touch targets, and the mapping
  is written down as Android build notes. One design keeps both apps the same and halves the
  review work. (learned on a rental app, 2026-12)

## Layout, type and icons
- Make touch targets at least 44 × 44 pt on iPhone and 48 × 48 dp on Android, and keep text at
  11 pt or larger and following the phone's text size, because those are the platforms' own
  minimums. (learned on a rental app, 2026-12)
- Use the phone's own font for app text and keep the brand font for headings and amounts,
  because the system font follows the phone's text size setting and reads best at small sizes.
  (learned on a rental app, 2026-12)
- Give every tab an icon and a one-word label, because icons alone make people guess.
  (learned on a rental app, 2026-12)
- Use one icon size and line weight across the app, and name each icon component after its SF
  Symbol, with the matching Material Symbol for Android, so engineers use each platform's own
  icons. (learned on a rental app, 2026-12)
- With the keyboard up, keep the main button 12 pt above it, because a hidden button stalls the
  form. (learned on a rental app, 2026-12)
- Give every result screen (paid, sent, verified, failed) one pattern: a symbol in a tinted
  circle, a short title, one line on what happens next, and the next step as the main button,
  because people learn it once. (learned on a rental app, 2026-12)
- Give empty and offline screens one pattern: one icon, one sentence, one next step, because it
  says what happened and what to do about it. (learned on a rental app, 2026-12)

## Navigation and actions
- Screens inside a tab keep the tab bar. A task that stands on its own, like paying or linking
  an account, opens as a sheet over it, because Apple's guidelines keep the tab bar visible and
  a sheet reads as "finish or close this". (learned on a rental app, 2026-12)
- Confirm a step that's hard to undo (remove, withdraw, log out) with the red action anchored to
  what was tapped, because the question then appears where the person is looking.
  (learned on a rental app, 2026-12)
- Before something goes to another person, show what they will see and name them on the button
  ("Send to <name>"), because people should know who gets what before it's sent.
  (learned on a rental app, 2026-12)
- Don't ask for location when people already said where: open the map on the area they
  searched, because the search already answers the question. (learned on a rental app, 2026-12)

## Sign-up and sign-in
- Let people browse before signing up and ask for an account only when they save, message or
  apply, because Apple's guidelines ask apps to delay sign-in as long as possible.
  (learned on a rental app, 2026-12)
- Keep sign-up the shortest path, with uncluttered screens and no masked placeholder in the
  phone field, because a mask reads like text already typed. (learned on a rental app, 2026-12)
- Sign people in with a phone number or an email and a one-time code, never a password. Every
  account has both, and an email signs in only once it's confirmed, because codes remove
  forgotten passwords and a confirmed email is a second way back in.
  (learned on a rental app, 2026-12)
- Fill SMS codes in automatically: iOS one-time-code autofill, and Android's SMS Retriever or
  SMS User Consent API, because typing a code by hand is the slowest step of signing in.
  (learned on a rental app, 2026-12)
- Teach in context with a short tip the first time someone reaches a feature (TipKit on iOS),
  not a tour up front, because a tour delays people before they get anything done.
  (learned on a rental app, 2026-12)
- Ask how people heard about the app once, right after the name step: one tap, the button says
  Skip until they pick, answers shuffled with Other last, so marketing gets an answer without
  blocking anyone. (learned on a rental app, 2026-12)
- Measure where installs come from without asking anyone, with App Store Connect campaign links
  and Google Play's Install Referrer, because it also covers the people who skip the question.
  (learned on a rental app, 2026-12)

## Payments
- Before anyone pays, show the full amount with the fee, and name the number or account on the
  pay button ("Pay with M-Pesa"), because people should know exactly what leaves which account.
  (learned on a rental app, 2026-12)
- After a payment, say plainly whether money left the account, and give every payment a receipt
  that can be shared, because an unclear result leaves people unsure whether to pay again.
  (learned on a rental app, 2026-12)
