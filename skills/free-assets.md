# Free assets

> Finds free-to-use images, archival media, 3D models, textures and HDRIs from sources that need no account, checks the license on each item's own page, and records every file in a ledger that drives the credits the product owes.

Canonical: https://tryraisins.dev/skills/free-assets/
Source revision: ee9962d

Source free-to-use images, archival media, 3D models, textures, HDRIs and game assets from sources that need no account or payment, verify each item's license, and keep a per-asset ledger with the attribution it owes. Use when a build, scene or video needs real assets that are not bought, generated or scraped.

## When to use

- A page, scene or video needs real photos, archival images, 3D models or textures.
- You want public-domain or CC0 material instead of buying or generating it.
- A project already uses assets and nobody can say where they came from.

## When not to use

Not for typefaces, icon families or UI components, which have their own skills, and not for generated media.

## Example

Ask: Find free CC0 textures and an HDRI for this product scene, and record where they came from.

Outcome: It searches CC0 sources first, confirms each file's license on its own page, keeps the originals in the project, and writes an ASSETS.md row per file with the attribution any of them requires.

## Install

```text
Install the Agent Skill "yeknal-free-assets" for all my projects.

Source, pinned to a published revision (1 file):
https://github.com/tryraisins/MD_Files/tree/ee9962d8d25769041ac67d184eb3c3350f5b36f0/skills/yeknal-free-assets
File list with SHA-256 hashes: https://tryraisins.dev/skills/free-assets/files.json

1. Fetch that exact folder, including every supporting file and license notice. One way to do it:
   git clone -c core.autocrlf=false --filter=blob:none --no-checkout https://github.com/tryraisins/MD_Files.git yeknal-skill-src
   git -C yeknal-skill-src sparse-checkout set --no-cone /skills/yeknal-free-assets/
   git -C yeknal-skill-src checkout ee9962d8d25769041ac67d184eb3c3350f5b36f0
2. Copy skills/yeknal-free-assets into the user-level skills folder your agent reads, such as ~/.agents/skills/yeknal-free-assets or ~/.claude/skills/yeknal-free-assets, so it is available in every project.
3. If a yeknal-free-assets folder already exists there and any file differs from the source, stop and show me the differences instead of overwriting it. Do not change or remove any other skill.
4. Check that the file matches its listed hash, then delete the temporary yeknal-skill-src checkout.
```

## Files

- `SKILL.md` (7921 bytes)

## Related

- [Product scenes](https://tryraisins.dev/skills/product-scenes/): Builds authored faux product UI for marketing and social surfaces, such as hero stills, feature cards, cursor demos and bento grids, derived from the real product and labelled so a picture is never mistaken for a live screenshot.
- [Web animation](https://tryraisins.dev/skills/animate/): Adds purposeful, accessible motion to components, pages, scrolling, gestures, SVG and canvas, with sensible timing and a reduced-motion fallback.
- [UI quality baseline](https://tryraisins.dev/skills/ui-quality-baseline/): Applies a shared set of visual, responsive, accessibility, state, motion and copy checks whenever an agent creates or changes visible UI, including where the visual richness belongs.

## Source

- [yeknal-free-assets on GitHub](https://github.com/tryraisins/MD_Files/tree/ee9962d8d25769041ac67d184eb3c3350f5b36f0/skills/yeknal-free-assets)
