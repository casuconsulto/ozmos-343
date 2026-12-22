# ozmos-343

Ozmos-343 is a browser-based glitch-art studio and sequencer, live
at https://343.casuconsulto.click/. it mixes three image "stems"
(like audio stems, but pictures) on a fullscreen WebGL canvas,
applies datamosh/glitch effects and ASCII-art palettes, and can
orchestrate the whole thing over time with a small scripting
language (a DSL). this repo holds the site's source: the page, the
engine, the styles, and the image manifest.

## what it does

- **three image stems** (bed/foundation, texture/harmony,
  glitch/lead), each with level, solo, mute, and next-image
  controls, drawn from a library of 271 glitch-art images listed in
  `manifest.json`.
- **glitch effects**: datamosh smearing, mouse-reactive brushes,
  mirror modes, LFO-driven parameters, and a bank of effect modules
  with intensity/decay controls.
- **ASCII palettes**: character ramps (katakana, math symbols,
  blocks, hex, braille, and more) used to render the image as text.
- **a sequencer with a DSL**: timed scripts load stems, ramp
  volumes, swap images, and toggle solos — for example
  `@ 00:04 stem2 ramp_vol=0.85 time=2s`. scene presets are built
  in, and a live performance can be recorded back into a DSL
  script for replay.
- **audio reactivity**: microphone or system-audio input can drive
  the visuals; auto-VJ and wallpaper modes run it hands-free.

## structure

- `index.html` — the page and studio UI.
- `engine.js` — everything else: WebGL renderer, stem mixer,
  effects, DSL parser, sequencer, recorder. plain JavaScript, no
  build step, no dependencies.
- `style.css` — styling.
- `manifest.json` — the image library index (271 images with
  dimensions/orientation); `engine.js` fetches it at runtime.
- `assets/` — site icons / social-preview image only.

## run it — read this first

**the images are not in this repo.** there is deliberately no
`images/` directory here; the 271 image files the manifest points
at live with the deployed site. serving this repo as-is gives you
the studio shell with no pictures to mix. to run it fully you need
an `images/` directory containing the files named in
`manifest.json`, then any static server:

```
python3 -m http.server 8000
# then open http://localhost:8000/
```

to just use the studio, go to https://343.casuconsulto.click/.

## provenance

these files were recovered from the original project folder and
verified byte-for-byte against both that original and the deployed
site; the checks, hashes, and deployment notes are in
[docs/history.md](docs/history.md).

## license

WTFPL v2 — see `LICENSE`.
