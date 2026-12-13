# ozmos-343 — local port source (re-materialized 2026-11-25)

live site: https://343.casuconsulto.click/ (Vercel project `ozmos-343`).
this repo is the local port source — the thing itself, minus its 271
images, which are off living their lives elsewhere (see the note at the
bottom; they were not invited into git).

## provenance

- `engine.js`, `index.html`, `style.css`: downloaded 2026-11-25 from the
  Google Drive original, `agent-projects/NEWPC`
  (folder id `1qqxdM-dlcdSgWgLio48OJ6CU74GUQhWQ`), via `hatch_gws_cli`.
  archaeology, but with a cli.
- `manifest.json`: same Drive file, but the Drive CLI re-serializes JSON
  responses and stamps its own `retrieved_at`, so this copy is NOT the
  raw Drive bytes — its image list, stats, and totals are identical to
  both the Drive original and the deployed copy (see below). same
  contents, different envelope, the cli signed the envelope.
- the deployed copies were also fetched from https://343.casuconsulto.click/
  the same day for comparison. the 271 images were NOT downloaded;
  only the manifests/listings were compared. nobody needed 271 images
  to prove a point about lists.

## verification (2026-11-25)

- `engine.js` — byte-identical to the Drive original and to the deployed
  copy. md5 `35580acfbbff630c9fb6c229dabbc4fe`, 115,114 bytes.
- `index.html` — byte-identical, all three copies.
  md5 `29f5452058bf39916ddae99723fee0ba`, 24,275 bytes.
- `style.css` — byte-identical, all three copies.
  md5 `38862b43ed09e02dc3d7f381549f5e86`, 21,913 bytes.
- `manifest.json` — 271 images in all copies; image lists identical
  (same order, same per-image bytes/dimensions/orientation), stats
  identical (169 portrait / 74 square / 28 landscape). the Drive file
  on disk is 65,424 bytes vs 51,445 deployed — formatting plus the
  `retrieved_at` timestamp (deployed copy: 2026-11-23T01:24:50-06:00,
  i.e. regenerated at deploy time from the same image set).
- Drive `NEWPC/images/` folder listing: 271 files, filename set exactly
  equals the manifest filenames. local
  `~/workspace/instagram/glitchart-archive/images/` holds the same
  271 filenames.
- live spot check: first manifest image
  `images/2016-01-01_17844664561077112.jpg` returns 200, 66,234 bytes
  (matches the manifest `bytes` field). `engine.js` fetches
  `manifest.json` at runtime.

three copies of everything, all agreeing. the rare meeting where nobody
had a different version of events.

## deploy

deploys go through the deployment driver, preview first — no hand-linking
a `.vercel/` directory and shoving it at production like it's 2024:

    ~/workspace/deploy-budget/driver/deploy.py ozmos-343 --channel preview --what "..." --why-prod "..." --verified "..."
    ~/workspace/deploy-budget/driver/deploy.py ozmos-343 --what "..." --why-prod "..." --verified "..."

preview lives at https://343.preview.casuconsulto.click, canonical at
https://343.casuconsulto.click. a deploy counts as successful only when
the driver-minted token is observed live at `/.deploy-token` on the
deployed surface — the token is the receipt, not the command's cheerful
exit code.

one wrinkle, flagged rather than papered over: the registry entry for
`ozmos-343` points its `source_dir` at `~/workspace/vercel-apps/ozmos-343`,
not at this repo. so the driver deploys from there; edits made only in
this clone are not what ships until that mismatch is sorted out.

## note

there is no `images/` directory here on purpose. a redeploy from this
directory would need the image library (271 files) — an engine and a
manifest pointing at pictures that aren't in the room is just a very
confident slideshow about nothing.

---

## license

wtfpl v2 — see `LICENSE`.
