---
name: pptx
description: Create, revise, and analyze PowerPoint presentations (.pptx). Use when an agent needs to generate a deck from an outline or template, restyle an existing presentation, replace slide text while preserving layout, inspect notes/comments/masters/theme XML, or iterate visually with thumbnail QA. Default to python-pptx for stable editable output, use PptxGenJS for JS-native layout and chart workflows, and reserve html2pptx for HTML/CSS-first slides. Pull in the sibling visualise skill by reference when the deck needs stronger visual direction, diagrams, or layout ideation.
---

# PPTX

Use the same loop that worked in the original presentation session:

1. Lock visual direction.
2. Lock the rendering toolchain.
3. Generate a complete first pass.
4. Render thumbnails and inspect the whole deck.
5. Apply targeted fixes instead of ad hoc rewrites.

The priority order is `editable -> stable -> visually strong`. Do not choose a flashier pipeline if it makes the deck harder to patch, validate, or hand off.

## First move

1. Classify the job as `analyze`, `new-from-scratch`, `new-from-template`, or `edit-existing`.
2. Read [references/engine-selection.md](references/engine-selection.md).
3. If the deck needs stronger art direction, diagrams, or layout ideation, read [references/visualise-integration.md](references/visualise-integration.md) and then load only the needed sibling `visualise` files.
4. Decide the engine before writing code. Do not drift between `python-pptx`, `PptxGenJS`, and `html2pptx` mid-deck unless there is a concrete blocker.

## Default stance

- `python-pptx` is the default.
  Use it for most business, product, research, and template-aware decks. It keeps text and shapes native, is easier to patch later, and fits the replacement/edit flows in this skill.
- `PptxGenJS` is the secondary engine.
  Use it when the job is already in Node/JS, when JS-based chart/table generation is the natural path, or when one-pass absolute layout in JavaScript is materially simpler.
- `html2pptx` is the exception path.
  Use it only when HTML/CSS is genuinely the source of truth, or when a web-like composition is the core requirement and browser rendering is worth the extra QA cost.

Do not start with `html2pptx` just because it feels visually flexible. In practice it is the highest-friction path for maintenance and polish.

## Job-specific workflows

### Analyze a presentation

- Fast text extraction:
  `python -m markitdown path-to-file.pptx`
- Use raw OOXML only when you need speaker notes, comments, masters, layouts, theme details, or animation-adjacent inspection.
- For deep inspection or low-level edits, read [references/ooxml.md](references/ooxml.md) in full and use:
  - `python ooxml/scripts/unpack.py <office_file> <output_dir>`
  - `python ooxml/scripts/validate.py <dir> --original <file>`
  - `python ooxml/scripts/pack.py <input_directory> <office_file>`

### Create a new deck from scratch

1. Read [references/session-workflow.md](references/session-workflow.md).
2. If the visual system is not obvious, use the sibling `visualise` skill by reference to explore cover slides, section dividers, comparison layouts, charts, or diagrams.
3. Reduce the design to reusable slide archetypes and tokens:
   - palette
   - type scale
   - spacing grid
   - recurring shapes or dividers
   - chart and diagram treatment
4. Implement in `python-pptx` unless [references/engine-selection.md](references/engine-selection.md) gives a concrete reason to choose another engine.
5. If you choose the HTML path, read [references/html2pptx.md](references/html2pptx.md) in full before writing any HTML.

Prefer rebuilding the design in native PowerPoint text and shapes. Treat HTML or SVG output from `visualise` as art direction unless the user explicitly wants an HTML-first pipeline.

### Create a new deck from an existing template

Use the stable template-preserving chain:

1. Extract text:
   `python -m markitdown template.pptx > template-content.md`
2. Create thumbnail grids:
   `python scripts/thumbnail.py template.pptx`
3. Inspect the whole template visually and save a per-slide inventory.
4. Duplicate and reorder template slides with:
   `python scripts/rearrange.py template.pptx working.pptx 0,4,4,9`
5. Extract text-shape inventory:
   `python scripts/inventory.py working.pptx text-inventory.json`
6. Prepare replacement JSON that only references shapes that actually exist.
7. Apply replacements:
   `python scripts/replace.py working.pptx replacement-text.json output.pptx`
8. Re-render thumbnails and keep iterating until the deck is visually clean.

This path is better than rebuilding a branded template from scratch.

### Edit an existing deck

- For structured text and layout edits, prefer `python-pptx` or the `inventory.py` + `replace.py` path.
- For masters, layouts, theme XML, comments, speaker notes, or validation-sensitive surgery, use the OOXML workflow from [references/ooxml.md](references/ooxml.md).
- Validate immediately after each OOXML edit. Do not batch many XML edits before checking.

## Visual QA and polish

Always inspect the generated deck visually before handing it off:

- `python scripts/thumbnail.py output.pptx workspace/thumbnails --cols 4`

Look for:

- overflow or clipped text
- weak hierarchy
- inconsistent margins
- crowded charts and tables
- misaligned callouts
- low contrast
- orphan bullets
- one slide that clearly belongs to a different design system

When a slide fails review, fix the smallest underlying cause:

- reduce content density
- change the layout archetype
- adjust spacing or font scale
- swap a complex diagram for a clearer one
- move from `html2pptx` back to native shapes if editability is suffering

## Files in this skill

- [references/engine-selection.md](references/engine-selection.md)
  Read first for every generation job.
- [references/session-workflow.md](references/session-workflow.md)
  Encodes the full generate-review-refine loop from the original session.
- [references/visualise-integration.md](references/visualise-integration.md)
  Shows how to borrow the sibling `visualise` skill without copying it into this one.
- [references/html2pptx.md](references/html2pptx.md)
  Full HTML/CSS-first workflow. Read the entire file before using that path.
- [references/ooxml.md](references/ooxml.md)
  Full low-level OOXML workflow. Read the entire file before editing XML.
- [scripts/thumbnail.py](scripts/thumbnail.py)
  Deck-wide visual QA.
- [scripts/rearrange.py](scripts/rearrange.py)
  Template slide duplication and reordering.
- [scripts/inventory.py](scripts/inventory.py)
  Shape and text inventory extraction.
- [scripts/replace.py](scripts/replace.py)
  Validated text replacement while preserving layout.
- [scripts/html2pptx.js](scripts/html2pptx.js)
  HTML-to-PPT helper for the exception path.
- [ooxml/scripts/unpack.py](ooxml/scripts/unpack.py), [ooxml/scripts/validate.py](ooxml/scripts/validate.py), [ooxml/scripts/pack.py](ooxml/scripts/pack.py)
  Low-level PPTX surgery and validation.
