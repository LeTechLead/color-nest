# Color Nest

An infinite grid of algorithmically unique, colorful nested animations. Pure HTML/CSS/JS — one file, no dependencies, no build step.

**Live:** https://letechlead.github.io/color-nest/

## What it does

- Every tile is generated from its own random seed: 11 animation families (concentric rings, orbiting satellites, rotating square tunnels, counter-rotating frames, dot lattices, equalizer bars, morphing blobs, radar sweeps, sonar ripples, sunbursts, phyllotaxis spirals) crossed with seeded parameters — element counts, geometry, stroke widths, speeds, directions, easing curves, color schemes (analogous / complementary / triadic / split / scatter), speed multipliers, and background tints.
- No two tiles come out the same: uniqueness is verified by markup hash across thousands of generated tiles.
- Scroll forever: new tiles stream in ahead of you; tiles far off-screen have their animations paused and are re-randomized when revisited, so the page stays light no matter how long you scroll.
- Light / dark theme toggle in the top-right corner — follows your system preference on first visit and remembers your choice.
- Hover a tile to energize it; click to re-tint its whole palette.
- Respects `prefers-reduced-motion`.

## Run it

Open `index.html` in any modern browser, or:

```
python3 -m http.server 8080
```

## Structure

Everything lives in `index.html`:

- CSS — mosaic grid, tile shapes, 12 keyframe animations
- JS — seeded PRNG (mulberry32), 11 family builders, infinite-scroll engine (IntersectionObserver + scroll backstop + in-place recycling)

## License

MIT — see [LICENSE](LICENSE).
