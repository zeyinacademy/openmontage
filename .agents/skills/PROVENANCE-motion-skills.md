# Motion Skills added to this fork (2026-12-26)

Copied unchanged from github.com/iart-ai/motion-skills @ `eaa7341` (MIT; `LICENSE` kept in each folder), only the `skills/` folders.
Claude Code sees them, and the GSAP skills already vendored in `.agents/skills/gsap-*`, through symlinks in `.claude/skills/`.

| Skill | Use it for |
|---|---|
| `motion-art-direction` | motion language, tone, pacing, hierarchy and restraint above any single technique |
| `animation-principles` | timing, easing, overshoot, stagger: why motion feels stiff or floaty and how to fix it |
| `explainer-video` | script → storyboard → scenes → narration and caption sync for a 30–90 s explainer |
| `animated-infographic` | infographic layout with staged reveals, icons, counters and connectors |
| `chart-animation` | data-driven video: bar chart race, counters, CSV → video, batch per dataset |
| `javascript-animation` | every frame drawn on an HTML canvas, deterministic and seekable, rendered to MP4 |
| `lower-thirds` | name straps and overlays as transparent WebM or ProRes 4444 |
| `remotion-video` | React compositions rendered with Remotion |
| `talking-head-b-roll` | b-roll motion graphics over a talking-head recording from word-timed transcript |
| `repo-launch-video` | a 15–30 s launch video built from a repository's own facts |

Script that reaches the network: `talking-head-b-roll/scripts/transcribe.mjs` (uses local whisper.cpp, otherwise the ElevenLabs API with a key).
The GSAP skills (`greensock/gsap-skills`) were already here and are identical to upstream `aed9cfd`; this change only links them.
To update: clone the source, copy the same folders again, and change the commit here.
