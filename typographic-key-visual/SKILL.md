---
name: typographic-key-visual
description: Generate typography-first key visual image prompts from a word, name, concept, or current-news hook. Use when the user asks for a high-end concept poster, AI image prompt, social cover, campaign key visual, or “make this word the absolute visual protagonist”; especially for workflows that require research, keyword extraction, semantic metaphor design, exact readable text, and strict avoidance of background-first poster composition.
---

# Typographic Key Visual

## Overview

Use this skill to turn a target word or researched event into a typography-led image prompt where the text is the dominant subject. The output may be a final prompt for an image model, a chosen keyword plus prompt, or a generated image when image generation tools are available.

## Workflow

1. Identify the true text that should appear in the image.
   - If the user gives a target word, preserve it exactly unless it is unsafe or likely to fail generation.
   - If the user asks for a current-news visual, browse for recent reliable sources, then extract a short, high-impact keyword from the event.
   - For public figures, prefer event-based keywords over names or portraits when generation systems may refuse identity-based prompts.

2. Analyze the word before writing the prompt.
   - Classify it as emotion, concept, person/event hook, object, institution, movement, conflict, or record.
   - Define the deeper metaphor: force, pressure, absence, expansion, recursion, record, rupture, continuity, control, faith, speed, time, etc.
   - Decide the first feeling the viewer should get.
   - Choose the aspect ratio by spatial meaning, not habit:
     - Square: core, monument, icon, control, order, belief.
     - Vertical: ascent, fall, pressure, solitude, worship, judgment.
     - Horizontal: timeline, expansion, journey, connection, speed.
     - Ultrawide: epic scale, civilization, migration, cosmic/systemic stories.

3. Make the text visually sovereign.
   - Text must be the first thing seen and read.
   - Text should occupy at least 50% of the image area; use 60%+ for social key visuals.
   - Put text in the center, golden zone, or strongest visual field.
   - Never allow background, people, objects, glow, symbols, or scenery to outrank the text.
   - Add supporting elements only to frame, point to, pressure, release, carve, or explain the text.

4. Build the metaphor into the letterforms.
   - Use custom title typography, not default fonts.
   - Modify stroke weight, compression, spacing, internal negative space, cuts, growth, embossing, or trajectory only when readability remains strong.
   - For Chinese, preserve correct character structure and avoid pseudo-glyphs, missing strokes, or extra strokes.
   - For English, preserve exact spelling, capitalization, letter order, baseline rhythm, and negative-space clarity.

5. Write the image prompt with this compact structure:

```text
Use case: stylized-concept
Asset type: <poster/social cover/key visual/etc>
Primary request: Generate a top-tier typographic concept image centered on the exact text "<TEXT>". The text must be the first, largest, clearest visual subject and occupy more than <50-65>% of the image area.
Text (verbatim): "<TEXT>"
Meaning: <semantic interpretation and deeper metaphor>
Format: <aspect ratio and why>
Composition/framing: <text scale, placement, letterform behavior, 1-3 supporting metaphor elements>
Style/medium: <design tradition matched to meaning>
Color palette: <mature palette with contrast>
Lighting/mood: <mood that reinforces text>
Materials/textures: <letter and background materials that serve the metaphor>
Constraints: The only readable text must be "<TEXT>". Text must be huge, centered, and instantly readable. <other invariants>
Avoid: malformed text, pseudo-glyphs, small title text, generic font, background-first poster, crowded scene, cheap 3D chrome, vulgar neon, random AI texture, template feeling.
```

## Research And Keyword Extraction

For current events, keep a short research note with:

- source URL and publish date
- exact claim being used
- uncertainty or conflicting reports
- chosen keyword and why it is stronger than a generic name

Good keywords are short, concrete, visual, and event-specific. Prefer words like `第18球`, `六届破门`, `最后一舞`, `两分钟逆转`, or `封王一刻` over generic subject names when the event hook is the story.

## Prompt Quality Bar

The finished prompt must enforce:

- text as the absolute first visual layer
- exact readable spelling or characters
- custom typography with semantic deformation
- controlled supporting elements
- mature color and material choices
- aspect ratio that serves meaning
- no extra readable words unless explicitly requested
- no logos, watermarks, QR codes, signatures, or irrelevant decoration

If the final image is generated, inspect the output for text accuracy first. If the text is malformed, regenerate with stronger constraints or switch to a simpler keyword.
