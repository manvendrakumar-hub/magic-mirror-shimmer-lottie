# Magic Mirror — Screen Shimmer Lottie

Hand-built Lottie for the Lenskart **Magic Mirror** kiosk *start screen*. The
deliverable is an **overlay** animation (transparent 810 × 1080) meant to sit on
top of the static Figma **Main Frame**. It contains only the two moving pieces:

1. **Screen shimmer** — a white, 50 px-blurred bar tilted **17.79°** sweeps left→
   right at constant speed (one pass every **3 s**), then loops (Figma
   *"Nearest store shimmer"*, node `1:43`).
2. **CTA zoom in / zoom out** — *"TAP TO / FIND YOUR PERFECT FRAME"* (node `1:49`)
   does a smooth **100 % → 110 %** breath every **1.3 s** (no bounce), carrying
   its baked text-shadow. *Magic Mirror* and the rest stay on the Main Frame.

| | |
|---|---|
| Canvas | 810 × 1080, transparent (overlay) |
| FPS / loop | 30 fps · 1170 frames (**39 s**) — `lcm(1.3 s, 3 s)` so both cycles loop seamlessly |
| Output | [`Magic Mirror Shimmer Animation.json`](Magic%20Mirror%20Shimmer%20Animation.json) (= [`lottie/magic-mirror-shimmer.json`](lottie/magic-mirror-shimmer.json), ~150 KB) |
| Preview | [`preview/tuner.html`](preview/tuner.html) — **Tuner** tab (live sliders) + **Final Lottie** tab |

![Tuner — live sliders](preview/tuner-screenshot.png)

> 🎥 A screen recording of the build / tuning process is attached to the
> [latest GitHub Release](../../releases/latest) (`screen recording-process.mov`).

## Final approved values (locked)

```js
posX: 405, posY: 824,          // CTA centre
tapToSize: 32, titleSize: 74,  // Figma originals — unchanged
zoomMin: 100, zoomMax: 110, zoomSeconds: 1.3,
shimmerSeconds: 3.0, shimmerOpacity: 0.8
```

## Composition

This Lottie is an **overlay** — place it over the static **Main Frame** (Figma
node `11:8`: photo + frosted-glass overlays + glow ellipses + Lenskart logo +
static *Magic Mirror* + terms footer). The Main Frame is the reference plate; it
is **not** baked into the JSON. The CTA (`source/figma/cta.png`, node `1:49`) is
the Figma render at the original 32/74 px sizes, so nothing is re-typeset.

## Build

```bash
python3 scripts/build_shimmer.py     # needs Pillow
```

Writes `lottie/magic-mirror-shimmer.json`, `preview/lottie-data.js` (data for the
tuner's Lottie tab), and `preview/preview-shimmer.html`. Tune the locked values at
the top of [`scripts/build_shimmer.py`](scripts/build_shimmer.py).

## Tuner

[`preview/tuner.html`](preview/tuner.html) has two tabs:
- **Tuner** — live CSS preview with sliders for position, font size, zoom
  amount/speed and shimmer cadence/opacity (over the Main Frame). Copy-config
  button + value persistence.
- **Final Lottie** — the exported `magic-mirror-shimmer.json` rendered over the
  Main Frame, so you see the actual deliverable.

## Layout

```
source/figma/   main-frame.png (static plate, node 11:8) · cta.png (node 1:49)
source/fonts/   Plus Jakarta Sans
source/generated/  shimmer-bar.png
scripts/        build_shimmer.py
lottie/         magic-mirror-shimmer.json   ← deliverable (overlay)
preview/        tuner.html · lottie-data.js · preview-shimmer.html
```
