# Mirror note

This repository is a verbatim copy of [`21ar/open-ui`](https://github.com/21ar/open-ui) as it stood on 2026-12-27 (upstream commit `9cb21bde`, "Add Upstar badge to README").

All credit for the recordings, guides, index and tooling belongs to [@AR1111](https://x.com/AR1111). Upstream declares no license, so treat this as a reference mirror rather than an official fork — for anything current, go to the source repo.

## What the content actually is

`design.opusleak.com` is a landing page for this collection; its "unlock" gate asks you to follow `@leopardracer` on X, but every link it hands out after the gate points at `github.com/21ar/open-ui` and `openui.lol` (which was down for maintenance at the time of copying). The page's own payload decodes to that repo, so no follow or login is required to get here.

- `library/` — 2,475 recorded interactions (mp4 + poster frames) from 503 apps, grouped by app
- `guides/` — per-app `DESIGN.md` and per-recording guides with timings, easing, spring values, state and layout notes, plus `index.json` for machine lookup
- `browse/` — flat app and tag entry points used by the site
- `AI.md`, `APPS.md`, `index.html`, `design/`, `tools/` — agent instructions, catalogue, gallery shell and build scripts

The `mp4` payload is ~5.2 GB; a blobless clone (`git clone --filter=blob:none`) is the cheap way to browse the text.
