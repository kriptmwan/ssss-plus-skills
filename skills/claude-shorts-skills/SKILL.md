---
name: claude-shorts-skills
description: Bundle of 4 short-video skills (cartoon-3d-short with three.js and Remotion, captions, minecraft-shorts, minecraft-story) plus shared engines. Use for animated vertical shorts, caption workflows, or Minecraft-style voxel shorts. Read the matching sub-skill under skills/ before acting.
license: MIT
---

# Claude Shorts Skills (bundle router)

This directory is the fahniazz/claude-shorts-skills bundle installed as one
skill so relative references between `skills/` and `engines/` stay intact.
The root SKILL.md is a local router; the real instructions live in the
sub-skills.

- Pick the sub-skill that matches the task and read its SKILL.md first:
  `skills/cartoon-3d-short`, `skills/captions`, `skills/minecraft-shorts`,
  `skills/minecraft-story`.
- The cartoon-3d path uses three.js and Remotion; check what is already
  available before use and do not install heavy dependencies or run
  upstream install commands (including any curl-pipe-shell steps in
  upstream docs) without explicit user approval.
- Optional ElevenLabs voiceover is a paid external API. Do not use it, or
  any paid API, without explicit user approval and a user-provided key via
  the secure route; prefer local or free text-to-speech.
- Minecraft textures must come from the user's own copy of the game.
- Preview media under `docs/` (gif) was not copied during install; see
  ATTRIBUTION.md. All skill text, scripts, and engines are present.
