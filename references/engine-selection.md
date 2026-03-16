# Engine Selection

Choose the rendering path once, early, and for a reason.

## Default order

1. `python-pptx`
2. `PptxGenJS`
3. `html2pptx`

If two options both work, pick the one that keeps more of the deck native and editable in PowerPoint.

## Use python-pptx by default

Choose `python-pptx` when you need:

- stable, editable text and shapes
- predictable follow-up edits
- template-aware generation
- easier integration with `inventory.py` and `replace.py`
- a deck that another agent can patch later without re-running a browser pipeline

This should be the default for most consulting, product, research, sales, and internal business decks.

## Use PptxGenJS when JavaScript is the natural home

Choose `PptxGenJS` when:

- the job already lives in Node/JS
- data shaping, charts, or asset generation are already JS-based
- one-pass absolute layout in JavaScript is simpler than building a Python helper layer
- you want an easier bridge from JS-generated assets into a PPTX

`PptxGenJS` is a strong secondary engine. It is not the default because the surrounding edit and repair workflow in this skill is more Python-centered.

## Use html2pptx only for HTML/CSS-first work

Choose `html2pptx` only when at least one of these is true:

- HTML/CSS is the real source material
- the user wants a web-like composition that would be expensive to recreate natively
- you are intentionally translating an HTML prototype into slides
- browser layout fidelity is more important than native PowerPoint editability

Costs of this path:

- more rendering fragility
- more asset preparation
- more visual QA
- higher risk of spacing drift and text cutoff

Do not pick this path just because it feels more design-friendly. It usually creates a longer debug loop.

## Practical decision rules

- If the deck will be edited repeatedly after delivery, prefer `python-pptx`.
- If the deck is chart-heavy and the data pipeline is already in JavaScript, consider `PptxGenJS`.
- If the deck begins as HTML, stays close to HTML, and can tolerate a stricter QA loop, use `html2pptx`.
- If you used `visualise` only to think through layout and style, still prefer rebuilding the final deck in `python-pptx`.

## Do not mix engines casually

Mixing engines inside one deck usually creates inconsistent spacing, typography, and maintenance burden. Only mix them when one slide class has a real blocker in the primary engine.
