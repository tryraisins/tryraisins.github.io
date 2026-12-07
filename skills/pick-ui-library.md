# Pick a UI library

> Recommends the right library or inspectable source registry for a frontend need from a curated list, from accessible primitives to forms, tables, rich text, charts, toasts, drag and drop and programmatic video.

Canonical: https://tryraisins.dev/skills/pick-ui-library/
Source revision: ee9962d

Pick a frontend library or inspectable source registry from a curated list of accessible primitives, React components, forms, tables, rich text, node graphs, uploads, motion, programmatic video, charts, virtualization, drag and drop, toasts, and styling. Only runs when explicitly invoked.

## When to use

- You need a component library and don’t want to guess.
- You are choosing between options for charts, menus or virtualised lists.
- You need forms, a data table, a rich-text editor, a node graph, uploads or a way to render video from code.
- You want something accessible and actively maintained.

## When not to use

It only runs when you ask for it by name.

## Example

Ask: Which library should I use for an accessible command menu in React?

Outcome: It compares a few candidates from its list and recommends one with reasons and install notes.

## Install

```text
Install the Agent Skill "yeknal-pick-ui-library" for all my projects.

Source, pinned to a published revision (1 file):
https://github.com/tryraisins/MD_Files/tree/ee9962d8d25769041ac67d184eb3c3350f5b36f0/skills/yeknal-pick-ui-library
File list with SHA-256 hashes: https://tryraisins.dev/skills/pick-ui-library/files.json

1. Fetch that exact folder, including every supporting file and license notice. One way to do it:
   git clone -c core.autocrlf=false --filter=blob:none --no-checkout https://github.com/tryraisins/MD_Files.git yeknal-skill-src
   git -C yeknal-skill-src sparse-checkout set --no-cone /skills/yeknal-pick-ui-library/
   git -C yeknal-skill-src checkout ee9962d8d25769041ac67d184eb3c3350f5b36f0
2. Copy skills/yeknal-pick-ui-library into the user-level skills folder your agent reads, such as ~/.agents/skills/yeknal-pick-ui-library or ~/.claude/skills/yeknal-pick-ui-library, so it is available in every project.
3. If a yeknal-pick-ui-library folder already exists there and any file differs from the source, stop and show me the differences instead of overwriting it. Do not change or remove any other skill.
4. Check that the file matches its listed hash, then delete the temporary yeknal-skill-src checkout.
```

## Files

- `SKILL.md` (16341 bytes)

## Related

- [Frontend developer](https://tryraisins.dev/skills/frontend-developer/): Implements or repairs accessible web interfaces in React, Vue or Angular, covering components, state, styling and browser behaviour.

## Source

- [yeknal-pick-ui-library on GitHub](https://github.com/tryraisins/MD_Files/tree/ee9962d8d25769041ac67d184eb3c3350f5b36f0/skills/yeknal-pick-ui-library)
