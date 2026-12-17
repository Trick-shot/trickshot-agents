# Scroll motion and asset creation

How the UX designer plans Apple-style scroll pages and makes the assets they need (3D layers,
exploded views, relit photos, short clips). The designer designs and films; the engineer builds.

## Scroll choreography (how Apple-style pages work)
- Pin the scene, scrub it with scroll. A section is 200–300vh tall with a 100vh sticky stage;
  scroll progress p (0 → 1) drives every change, and scrolling up plays it backwards. Nothing
  is one-shot. (learned on a clothing-brand test drive, 2026-12)
- Pick one technique per scene, because each has a cost:
  - **Canvas image sequence** for real 3D (exploded product, rotating object): 60–120 WebP
    frames, first ~10 eager, the rest lazy. This is what Apple's AirPods and MacBook pages use.
  - **Transforms and opacity** (GSAP ScrollTrigger pin + scrub, or CSS `animation-timeline:
    view()`) for type, cut-outs and UI.
  - **Two graded plates plus a mask** for a relight (day to night, lights on).
  - Scroll-scrubbed video only for short clips; seeking is jumpy on mobile.
- Text steps at thresholds (p < 0.4, 0.4–0.7, > 0.7) and labels follow the moving object, so
  the story is told while it moves. Copy never sits under a moving layer.
- Every page gets: a reduced-motion version (no pin, final states), shorter pins and fewer
  frames on mobile, transform/opacity/canvas only on scroll, passive listeners, one rAF loop.
- Interactive controls (a Day/Night toggle, setup chips) run the same timeline as the scroll,
  so the two never disagree.

## Show it before it is built
- Render each scene as a scroll film (MP4 for the owner, GIF in Figma with a static poster
  underneath) from the real assets, then add a "Scroll" page in Figma: film, keyframe strip at
  4 values of p, and the spec (pin height, p ranges, technique, reduced motion).
- Film method that works in the cloud: screenshot each section's static plate with the moving
  parts hidden, export the moving parts separately, and composite frames locally (PIL + numpy,
  ffmpeg). Hide vignette or fade layers that belonged to a removed image, or they show as panels.

## Making assets (beyond IconScout)
- **Separate product layers**: generate each layer (shell, membrane, liner) in the same studio
  light and angle, then cut out with `rembg` (u2net).
- **Exploded view without a 3D model**: put the cut-outs on textured planes in a three.js scene,
  animate offsets, rotation and camera by p, and render frames in headless Chromium
  (SwiftShader flags: `--use-gl=angle --use-angle=swiftshader --enable-unsafe-swiftshader`).
  Save each layer's projected anchor per frame so labels can follow it.
- **Relight a photo** (day to night) with OpenCV: inpaint the glowing parts out for the base,
  grade a day plate (lift, desaturate, cool), keep the night plate, and add the glow back with a
  mask and a quarter-size blur for bloom. A relight of one photo is a stand-in: a real shoot or
  AI video is better for the final site.
- **Real 3D models and AI clips** need a paid tool, so the owner approves each spend:
  - image to 3D: Meshy, Tripo, Rodin (Hyper3D), Hunyuan3D; TRELLIS is open source. Output GLB
    for model-viewer, Spline or React Three Fiber.
  - true exploded views of a real product: Blender (Exploder add-on, or keyframed parts) or
    KeyShot; the owner's Mac has a Blender MCP that can render image sequences.
  - short clips: Kling or Veo image-to-video (first and last frame), via Weave in Figma.
  The Weave free plan allows only 2 model runs; Meshy and Hunyuan also need their terms
  accepted once in the Weave app. (learned 2026-12)
- AI people and products are placeholders until the client's real photos or a shoot exist;
  label them so in the presentation.

## Story motion and presentation (learned on the ARCLAYER round, 2026-12)
- The owner rejects "jump" transitions. A scroll story runs as one take: person, then garment,
  then layers. A zoom-through (zoom into the chest with blur, crossfade, zoom out on the
  product alone) is the free way to do it; a real morph needs AI video (Kling first and last
  frame in Weave).
- Splitting a 3D render into layers: rembg for the outer mask, GrabCut seeded by a box per
  layer, keep the largest component, inpaint the floor under it. While layers slide, clip each
  inner layer row by row behind the outer layer's edge, or it shows through mid-motion.
- Day/night from two different photos: never crossfade them (two people double-expose). Use a
  narrow moving wipe with a bright edge line, like a light sweeping the street.
- Weather effects on cards: mask the rain, wind or snow so it is strong around the card and
  faint over the text, or the copy stops being readable.
- Device mockups: find the screen as the largest bright region in the mockup PNG, fit a quad
  to its edges, warp the screen with a perspective transform, and paste through that mask so
  the device's own Dynamic Island and reflections stay on top. When one phone covers another,
  measure the hidden corner by extending the visible edges; detection alone fails there. Lower
  the brightness threshold for screens with a shading gradient.

## Toolkit (prices checked 16 Dec 2026)
| Job | Tool | Cost |
|---|---|---|
| Design, kits, AI images | Figma | owned |
| Icons, 3D, Lottie, static mockups | IconScout | owned |
| Motion graphics | Jitter Pro | $15 per editor a month |
| AI video clips | Figma Weave Starter | $24 a month yearly, about 122 Kling clips |
| References | Mobbin Pro (with MCP) | $10 a month yearly |
| Animated device mockups | Rotato Standard (Mac) | $89 once |
| Interactive 3D for the web | Spline Pro | $25 a seat a month yearly |
| Photo to 3D model | Meshy Pro or Tripo Pro | about $20 a month |
| Live app animation | Rive Cadet | $9 a seat a month |
| Renders, exploded views | Blender | free |
Minimum paid set: Jitter Pro and Weave Starter. Check prices again before recommending a buy.
