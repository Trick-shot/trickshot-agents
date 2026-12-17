# Standout websites (function first, then motion)

Patterns from sites the owner picked as the bar to beat (Dec 2026): small-business sites
for a pool builder, a loft-conversion builder and a joinery workshop, plus a roundup of
award-level sites (era.world, the Heliotrope template, Details.so, ThreeUI). What makes them
feel premium is not decoration. A useful tool sits in the middle of the page, and calm,
precise motion sits around it.

## Structure that converts
- Build the hero from real photography or video of the client's work, with a short
  promise ("Still water, made for you.") and two buttons: the main action and "see our
  work". Add a strip of trust facts (reviews and rating, years in business, guarantee).
  It makes the site feel real, because the visitor sees the actual product in the first
  second. (2026-12)
- Put an **interactive tool** at the centre of the page. Examples:
  - a configurator: pool shape, water colour and surface → a 3D preview and a live price
  - "What are we making?" with swatches
  - a before/after drag slider
  - a paint or room visualiser

  End it with a lead action ("Send this to a designer", "Request a visit"). Playing with the
  tool is the sales pitch and also qualifies the lead. (2026-12)
- Show the process as a short timeline ("Seven weeks, start to keys"), with options in tabs
  or chips ("four ways to go up"). Use stat cards for proof. (2026-12)
- On mobile, keep a sticky bottom bar with call and the main action, and status chips such as
  "Booking spring builds" or "Open until 4pm". The phone is where people decide. (2026-12)

## Motion that feels expensive
- Use small, precise moves:
  - text and images reveal on scroll (opacity plus 12–24 px rise, 400–600 ms ease-out, staggered)
  - images inline in a sentence ("Every piece is [photo] measured…")
  - a slow parallax on one hero object
  - a tilted marquee ribbon of trust facts
  - pinned "drawn before it's built" sections where the image changes as the steps scroll by
  (2026-12)
- **Don't scroll-jack.** Never lock or hijack native scrolling: people complained that it
  "kills conversion". Pin and animate *with* normal scroll. (2026-12)
- **Stay SEO-safe.** Real HTML text, server-rendered or prerendered, and content readable with
  JS off. Motion is an enhancement, not the content. (2026-12)
- Every effect needs a `prefers-reduced-motion` fallback. Animate only transform and opacity.
  Lazy-load media and keep LCP under 2.5 s on 4G. (2026-12)

## Tools that fit our stack (React + TypeScript)
- Smooth scroll: Lenis. Scroll animations: GSAP ScrollTrigger, Motion (framer-motion) or CSS
  scroll-driven animations. Page transitions: the View Transitions API.
- Use Lottie or Rive for illustrated motion. Use React Three Fiber for a real 3D configurator,
  and only when the product needs it.
- Keep a **motion library** of tested pieces (reveal, pinned steps, marquee, before/after,
  counter, configurator shell) and reuse it. The tip from the owner's reference: give the
  build a designer, an animator and a library of ready animations, not a blank page. (2026-12)
