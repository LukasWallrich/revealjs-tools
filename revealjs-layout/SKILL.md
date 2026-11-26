---
name: revealjs-layout
description: Check Reveal.js slides for overflow or clipping, capture a slide at a chosen fragment state, or inspect element positions to diagnose a layout issue.
---

# Reveal.js layout

Use the overflow checker to find slides that need attention. Use screenshots or
element inspection to verify a visual change or locate the cause on a specific
slide. Both tools use Node.js and Puppeteer, with a fallback to Decktape's bundled
Puppeteer. The checker also needs Python 3.

Set `SKILL_DIR` to the directory containing this skill. Resolve the symlink to
locate the other tool directories in the same checkout.

```sh
TOOLS_DIR="$(cd -P "$SKILL_DIR/.." && pwd -P)"
```

## Check fit and clipping

```sh
python3 "$TOOLS_DIR/check-overflow/scripts/check_overflow.py" path/to/deck.html --bg '#faf6f1'
```

Match `--bg` to the slide background and use `--width` and `--height` if the
deck changes the default 1280 × 800 viewport. For a narrow edit, use
`--slides 3,5-8` to check the affected slides and nearby slides. The geometry
tolerance defaults to 7 px and the edge margin to 6 px. Use `--no-screenshot`
for geometry checks alone.

- `OVERFLOW` identifies an element extending beyond the Reveal viewport.
- `CLIPPED CONTENT` identifies hidden scrollable content in an overflow container.
- `EDGE PIXELS` flags non-background pixels touching an edge. Inspect near-threshold
  findings, full-bleed art, and intentional clipping visually.
- `h2 wraps` is an advisory warning.

Compare elements with the actual Reveal viewport. The slide section itself can
grow beyond that viewport. Report the affected slide numbers and selectors.

## Capture or inspect a slide

```sh
node "$TOOLS_DIR/slide-screenshot/scripts/slide_screenshot.js" path/to/deck.html --slides 6,10,14
node "$TOOLS_DIR/slide-screenshot/scripts/slide_screenshot.js" path/to/deck.html --slides 24 --inspect '.task-split,.candidate-grid,.cand-card'
```

- `--slides` takes 1-based slide numbers and ranges. The screenshot defaults
  to all slides, so pass the requested slides when possible.
- Screenshots advance fragments to the deck's real final visible state. Use
  `--no-fragments` for the initial state. Match the deck's custom dimensions
  with `--width` and `--height` where needed.
- Screenshots default to `/tmp/slide_<N>.png`. Use `--out` and `--prefix` to
  choose the output location and basename.
- Inspect mode takes one slide and comma-separated CSS selectors. It outputs
  element bounds and `data-cid` values as JSON. Pass `--screenshot` to also
  capture the slide. Speaker-note elements can have bounds during initialization
  even though notes are hidden in the rendered slide.

The screenshot tool serves local paths from the deck directory so relative
assets resolve. It also accepts URLs directly. Use the checker again after a
layout fix and capture the affected slide when visual confirmation is needed.
