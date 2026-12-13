# Code film

> Builds films drawn entirely in code, from canvas and three.js to headless Blender, renders them frame by frame to MP4, and measures the result for freezes, loop seams, hero size and loudness instead of trusting stills.

Canonical: https://tryraisins.dev/skills/code-film/
Source revision: 933186d

Build and verify films drawn entirely in code (HTML canvas, three.js, Remotion, HyperFrames or headless Blender) and rendered frame by frame to MP4: a timing file as the master clock, every frame a pure function of time, numbers instead of adjectives, and motion measured rather than judged from stills. Use for animated loops, explainers, mascot films and launch clips made without a video editor.

## When to use

- You want an animated loop, explainer or mascot film made without a video editor.
- A generated animation looks right in stills but freezes, stutters or drifts when it plays.
- A clip needs to be exported for X with the right encoding and loudness.

## When not to use

For deciding whether a video should exist and how to pace it, start with Web animation's rendered-video guidance. For a single faux product still, use Product scenes.

## Example

Ask: Render this three.js mascot loop to MP4 for X and prove it doesn't freeze or stutter at the seam.

Outcome: It checks that any frame renders the same cold, renders frames 0 to N-1 into an H.264 file, and reports freezes, the loop seam, the mascot's smallest width and loudness as numbers.

## Requirements

Rendering needs Playwright and ffmpeg. Blender is optional.

## Install

```text
Install the Agent Skill "yeknal-code-film" for all my projects.

Source, pinned to a published revision (7 files):
https://github.com/tryraisins/MD_Files/tree/933186df29a52eeca971a31dfd95cf332c773bdb/skills/yeknal-code-film
File list with SHA-256 hashes: https://tryraisins.dev/skills/code-film/files.json

1. Fetch that exact folder, including every supporting file and license notice. One way to do it:
   git clone -c core.autocrlf=false --filter=blob:none --no-checkout https://github.com/tryraisins/MD_Files.git yeknal-skill-src
   git -C yeknal-skill-src sparse-checkout set --no-cone /skills/yeknal-code-film/
   git -C yeknal-skill-src checkout 933186df29a52eeca971a31dfd95cf332c773bdb
2. Copy skills/yeknal-code-film into the user-level skills folder your agent reads, such as ~/.agents/skills/yeknal-code-film or ~/.claude/skills/yeknal-code-film, so it is available in every project.
3. If a yeknal-code-film folder already exists there and any file differs from the source, stop and show me the differences instead of overwriting it. Do not change or remove any other skill.
4. Check that all 7 files match the listed hashes, then delete the temporary yeknal-skill-src checkout.
```

## Files

- `references/blender-by-script.md` (3475 bytes)
- `references/direction.md` (5345 bytes)
- `references/motion-qa.md` (5099 bytes)
- `references/render-pipeline.md` (5159 bytes)
- `scripts/motion-qa.mjs` (14460 bytes)
- `scripts/render-frames.mjs` (9450 bytes)
- `SKILL.md` (6709 bytes)

## Related

- [Web animation](https://tryraisins.dev/skills/animate/): Adds purposeful, accessible motion to components, pages, scrolling, gestures, SVG and canvas, with sensible timing and a reduced-motion fallback.
- [Product scenes](https://tryraisins.dev/skills/product-scenes/): Builds authored faux product UI for marketing and social surfaces, such as hero stills, feature cards, cursor demos and bento grids, derived from the real product and labelled so a picture is never mistaken for a live screenshot.
- [Free assets](https://tryraisins.dev/skills/free-assets/): Finds free-to-use images, archival media, 3D models, textures and HDRIs from sources that need no account, checks the license on each item's own page, and records every file in a ledger that drives the credits the product owes.

## Source

- [yeknal-code-film on GitHub](https://github.com/tryraisins/MD_Files/tree/933186df29a52eeca971a31dfd95cf332c773bdb/skills/yeknal-code-film)
