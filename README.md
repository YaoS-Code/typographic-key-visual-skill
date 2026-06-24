# Typographic Key Visual

`typographic-key-visual` is a Codex skill for creating typography-first AI image prompts.

It is built for prompts where the word itself must be the strongest visual subject: campaign key visuals, social covers, cultural posters, concept typography, sports-news hooks, course thumbnails, and brand/editorial images.

## What It Does

- researches current events when the visual is news-driven
- extracts a short, high-impact keyword
- analyzes the keyword's deeper metaphor
- chooses an aspect ratio that fits the idea
- writes an image prompt where the text dominates the composition
- enforces exact readable characters or spelling
- avoids background-first posters, pseudo-glyphs, cheap neon, random AI texture, and template layouts

## Install

Copy the skill folder into your Codex skills directory:

```bash
mkdir -p ~/.codex/skills
cp -R typographic-key-visual ~/.codex/skills/
```

Then invoke it in Codex:

```text
Use $typographic-key-visual to create a typography-first key visual prompt for "六届破门".
```

## Example Keywords

`第18球`

Used for a World Cup record story where the eighteenth goal becomes the visual monument.

`六届破门`

Used for a World Cup longevity story where six scoring tournaments become a horizontal timeline.

## Design Principle

The text is not a caption. The text is the architecture.

Every supporting element must frame, point to, pressure, release, carve, or explain the text. Nothing in the image should outrank the keyword.

## Public Demo Assets

- Website: https://nextagent.ca/zh/resources/typographic-key-visual
- Messi example: https://nextagent.ca/downloads/typographic-key-visual/messi-18-goal-key-visual.png
- Ronaldo example: https://nextagent.ca/downloads/typographic-key-visual/ronaldo-six-world-cups-key-visual.png
