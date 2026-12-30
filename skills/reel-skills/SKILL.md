---
name: reel-skills
description: Bundle of 66 vertical short-video style packs plus core rules, QA gate, captions, and a style router for rendering 9:16 reels/shorts with a local JS kit (Node, Chrome, ffmpeg). Use when making YouTube Shorts or other vertical videos and choosing a visual style. Start with router/choose-style, then read the chosen style pack.
license: MIT
---

# Reel Skills (bundle router)

This directory is the satyaxbt/reel-skills bundle installed as one skill so
relative references between `styles/`, `core/`, `kit/`, and `router/` stay
intact. The root SKILL.md is a local router; the real instructions live in
the sub-skills.

- Start with `router/choose-style/SKILL.md` to pick a style, and read
  `core/house-rules/SKILL.md` and `core/qa-gate/SKILL.md` before rendering.
- Style packs live under `styles/` in seven families: `3d-and-cinematic`,
  `data-and-charts`, `flat-and-sticker`, `game-and-retro`,
  `paper-and-print`, `pixel-dot-ascii`, and `ui-type-abstract`. Each pack has
  SKILL.md, story.js, pack.json, and preview images.
- Core helpers: `core/word-highlight-caption`, `core/host-corner`,
  `core/failure-log`.
- Rendering needs Node 22+, Chrome, and ffmpeg per upstream docs. Check what
  is already available before use; do not install heavy dependencies or run
  upstream install scripts without explicit user approval.
- Preview media under `showcase/`, `studies/`, and `docs/` (mp4/webp/gif and
  study images) was not copied during install; see ATTRIBUTION.md. All
  skill text, scripts, style packs, and preview thumbnails in `styles/` are
  present.
