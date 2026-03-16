# Visualise Integration

Do not copy the `visualise` skill into this one. Load it by reference only when the presentation needs stronger visual thinking.

## What to read

1. Read the sibling skill entry:
   [../visualise/SKILL.md](../visualise/SKILL.md)
2. Always read the design system:
   [../visualise/references/design-system.md](../visualise/references/design-system.md)
3. Then read only the needed module:
   - [../visualise/references/diagrams.md](../visualise/references/diagrams.md)
   - [../visualise/references/components.md](../visualise/references/components.md)
   - [../visualise/references/charts.md](../visualise/references/charts.md)

## When to use it

Use `visualise` when you need help with:

- stronger cover or section-divider ideas
- diagram structure
- comparison layouts
- chart presentation choices
- a more distinctive visual system before slide generation starts

## How to use it well

Treat `visualise` output as design direction, not as an automatic final slide source.

Extract:

- palette
- type hierarchy
- spacing rhythm
- shape language
- diagram geometry
- chart treatment

Then rebuild the final deck in the chosen PPT engine, usually `python-pptx`.

## When to keep HTML

Only keep the HTML/CSS composition itself when the slide is genuinely web-native and [engine-selection.md](engine-selection.md) says the `html2pptx` tradeoff is worth it.

In most cases:

- `visualise` helps you think
- the PPT engine builds the final artifact

That separation keeps the deck more stable and editable.
