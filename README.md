# RTV CRM Hero Section Animation

A pure-CSS animated carousel of three CRM dashboard screens. Designed to drop into a WordPress hero section via a **Custom HTML block** — no JavaScript, no plugins, no build step.

## What's in this repo

| File | Purpose |
|---|---|
| [`hero-embed.html`](hero-embed.html) | The self-contained embed snippet. Copy the whole file into a WordPress Custom HTML block. Currently points at the local `images/` folder — see step 3 below to switch to WP Media Library URLs. |
| [`images/screen-a.png`](images/screen-a.png) | Dashboard screenshot 1 — Calendars & scheduling |
| [`images/screen-b.png`](images/screen-b.png) | Dashboard screenshot 2 — Automation workflows |
| [`images/screen-c.png`](images/screen-c.png) | Dashboard screenshot 3 — Opportunities pipeline |

To **preview locally**, just open `hero-embed.html` in a browser — the animation runs immediately using the images from the `images/` folder.

## How the animation works

Three dashboard cards share a single 12-second CSS keyframe track, offset by 4 seconds each. At any moment one card is held at center-front (large, on top) while the other two sit smaller in the back-left and back-right. Every ~4 seconds the composition rotates: center card slides right and shrinks, right card slides across the back to the left, left card rises up and grows into center. The loop is seamless because the animation is `linear infinite` and starts/ends in the same state.

## Deploying to WordPress

**1. Upload the images to the WP Media Library.**
In WP admin: **Media → Add New**. Drop in all three PNGs from `images/`. For each, click the item and copy its **File URL** (looks like `https://your-site.com/wp-content/uploads/2026/07/screen-c.png`).

**2. Add a Custom HTML block to the page.**
Open the page in the editor → click **+** → search for "Custom HTML" → insert. Paste the entire contents of [`hero-embed.html`](hero-embed.html) into the block. The `<style>` tag and all three `<div class="rtv-hero__card">` elements need to stay together.

**3. Swap the image sources.**
Find the three `<img class="rtv-hero__img" src="...">` lines in the block. Replace each `src` with the matching WP Media URL from step 1:

| In the file | Replace with |
|---|---|
| `src="images/screen-c.png"` | your Media URL for `screen-c.png` |
| `src="images/screen-a.png"` | your Media URL for `screen-a.png` |
| `src="images/screen-b.png"` | your Media URL for `screen-b.png` |

**4. Save/publish.** That's it.

## Tuning knobs

All values live at the top of the `<style>` block inside `hero-embed.html`.

| To change… | Edit this |
|---|---|
| **Cycle speed** (currently 12 s) | `animation: rtv-hero-orbit 12s linear infinite;` — increase for slower, decrease for faster |
| **Container height** | `.rtv-hero { height: clamp(320px, 32vw, 560px); }` — three values are: min height, preferred (% of viewport width), max height |
| **Card size** | `.rtv-hero__card { width: clamp(440px, 52vw, 900px); }` — same syntax |
| **Center vs. side size ratio** | The `scale(1.25)` (center) and `scale(0.80)` (sides) inside `@keyframes rtv-hero-orbit` |
| **How far side screens sit** | The `translate(-2%, 45%)` (right) and `translate(-98%, 45%)` (left) values |
| **How long screens hold at center / sides** | The `21.667%`, `55%`, `88.333%` keyframe stops — each represents ~2.6 s of hold at 12 s cycle |

## Technical notes

- **Everything is scoped to `.rtv-hero*`** to avoid collisions with WordPress theme CSS (themes love to redefine `.hero` and `.card`).
- **No JavaScript** — 100% CSS animation. No jQuery, no plugin, no build step.
- **Respects `prefers-reduced-motion`** — the animation pauses (frozen composition) for users who've opted out in their OS accessibility settings.
- **Images are `loading="lazy"`** so they don't block above-the-fold paint if placed lower on a long page.
- **Responsive** via `clamp()` — heights and widths scale smoothly from mobile to 4K.

## Preview in the reference site

The animation is currently live on the design reference (running locally). If you need a video reference of the intended motion, see the accompanying `hero-animation.gif` in the design handoff — same 12 s cycle, transparent background, ready for embedding.

## License

Copyright © Real Tour Vision. All rights reserved. Dashboard screenshots contain proprietary RTV CRM imagery.
