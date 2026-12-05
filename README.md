# Color Nest

An infinite grid of eyes — every tile is an eye, and every pupil tracks your cursor. Pure HTML/CSS/JS — one file, no dependencies, no build step.

**Live:** https://letechlead.github.io/color-nest/

## What it does

- Move your mouse: every eye on the page follows the pointer, near and far, in real time. One `requestAnimationFrame` loop aims all visible eyes at the cursor; tile centers are cached so scrolling costs nothing.
- No cursor for a few seconds (or on touch devices)? The eyes wander on their own with a gentle per-eye drift, so the wall never freezes.
- No two eyes come out the same: each tile is generated from its own random seed — 4 eye shapes (round, almond, tilted cat, box) × 4 pupil types (round, slit, square, diamond) × iris decorations (solid, inset ring, spinning dashed ring) × size, iris hue, blink rhythm, and background tint. Uniqueness is verified by markup hash across thousands of generated tiles.
- Eyes blink on independent timers; lids match each eye's shape and the tile background, so the blink is seamless.
- Scroll forever: new tiles stream in ahead of you; tiles far off-screen pause their animations and are re-randomized when revisited, so the page stays light no matter how long you scroll.
- Light / dark theme toggle in the top-right corner — follows your system preference on first visit and remembers your choice. Dark is jewel tones, light is candy pastels; flat fills only, no gradients anywhere.
- Hover a tile to energize it; click to re-tint its whole palette.
- Respects `prefers-reduced-motion` (eyes hold still, blinking off).
- Demo hook: append `?gaze=1` to the URL for a virtual cursor that sweeps the page — handy for screenshots or hands-off displays.

## Run it

Open `index.html` in any modern browser, or:

```
python3 -m http.server 8080
```

## Structure

Everything lives in `index.html`:

- CSS — mosaic grid, eye shapes (sclera / gaze / iris / lid), 3 keyframe animations (spin, blink, pop)
- JS — seeded PRNG (mulberry32), the eye builder, the cursor-tracking gaze engine, infinite-scroll engine (IntersectionObserver + scroll backstop + in-place recycling)

## License

MIT — see [LICENSE](LICENSE).