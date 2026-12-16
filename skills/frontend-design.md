# Frontend design

> Sets a distinctive visual direction for new or heavily reshaped UI, from product screens to landing pages, portfolios and showcase art direction, covering typography, composition, palette, interface copy and where the visual richness goes.

Canonical: https://tryraisins.dev/skills/frontend-design/
Source revision: d12dfa4

Set a distinctive visual direction for new or heavily reshaped UI, from product screens to landing and launch pages, portfolios, and art-directed showcase or editorial work. Use for typography, composition, palette, interface copy, and anti-generic design. For an existing product use `yeknal-redesign-existing-projects`.

## When to use

- You are designing a new screen, product surface or landing page.
- A design looks generic and needs a clear point of view.
- The brief asks for showcase-level art direction for a launch or portfolio piece.
- Typography, colour and layout need to work as one system.

## When not to use

For an existing product, use Redesign an existing product instead. It does not raise everyday screens to showcase ambition unless the brief asks.

## Example

Ask: Design the pricing page so it doesn’t look like every other SaaS template.

Outcome: It sets a visual direction from the product’s content, picks type and colour roles and builds the page with real copy.

## Install

```text
Install the Agent Skill "yeknal-frontend-design" for all my projects.

Source, pinned to a published revision (8 files):
https://github.com/tryraisins/MD_Files/tree/d12dfa4d0d50907c5c9e329806833b5fc685719e/skills/yeknal-frontend-design
File list with SHA-256 hashes: https://tryraisins.dev/skills/frontend-design/files.json

1. Fetch that exact folder, including every supporting file and license notice. One way to do it:
   git clone -c core.autocrlf=false --filter=blob:none --no-checkout https://github.com/tryraisins/MD_Files.git yeknal-skill-src
   git -C yeknal-skill-src sparse-checkout set --no-cone /skills/yeknal-frontend-design/
   git -C yeknal-skill-src checkout d12dfa4d0d50907c5c9e329806833b5fc685719e
2. Copy skills/yeknal-frontend-design into the user-level skills folder your agent reads, such as ~/.agents/skills/yeknal-frontend-design or ~/.claude/skills/yeknal-frontend-design, so it is available in every project.
3. If a yeknal-frontend-design folder already exists there and any file differs from the source, stop and show me the differences instead of overwriting it. Do not change or remove any other skill.
4. Check that all 8 files match the listed hashes, then delete the temporary yeknal-skill-src checkout.
```

## Files

- `agents/openai.yaml` (326 bytes)
- `LICENSE-taste-skill.txt` (1065 bytes)
- `LICENSE.txt` (10775 bytes)
- `references/advanced-techniques.md` (6715 bytes)
- `references/dials-and-arsenal.md` (7270 bytes)
- `references/marketing-pages.md` (4943 bytes)
- `references/showcase-direction.md` (4053 bytes)
- `SKILL.md` (10457 bytes)

## Related

- [UI quality baseline](https://tryraisins.dev/skills/ui-quality-baseline/): Applies a shared set of visual, responsive, accessibility, state, motion and copy checks whenever an agent creates or changes visible UI, including where the visual richness belongs.
- [Design reference research](https://tryraisins.dev/skills/design-reference-research/): Researches comparable products and collects references into an evidence ledger and brief, so design decisions come from what works rather than what’s fashionable.
- [Redesign an existing product](https://tryraisins.dev/skills/redesign-existing-projects/): Refreshes the look or flow of a working site or app without breaking its behaviour or the data behind it, after deciding whether the screen needs a redesign or a targeted repair.
- [Product scenes](https://tryraisins.dev/skills/product-scenes/): Builds authored faux product UI for marketing and social surfaces, such as hero stills, feature cards, cursor demos and bento grids, derived from the real product and labelled so a picture is never mistaken for a live screenshot.

## Source

- [yeknal-frontend-design on GitHub](https://github.com/tryraisins/MD_Files/tree/d12dfa4d0d50907c5c9e329806833b5fc685719e/skills/yeknal-frontend-design)
