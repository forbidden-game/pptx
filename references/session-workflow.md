# Session Workflow

This skill packages the generation loop that worked best in the original session:

1. shape the visual language
2. choose the engine
3. build the first full deck
4. render thumbnails
5. inspect the entire deck at once
6. make targeted fixes
7. repeat until the deck looks intentional, not merely complete

## 1. Shape the visual language first

Before writing slide code, decide:

- the mood and audience
- one primary background treatment
- one accent strategy
- one type hierarchy
- two to four reusable slide archetypes

Typical archetypes:

- cover
- section divider
- narrative content
- comparison or metrics
- chart or diagram
- closing slide

If the design direction is weak, use the sibling `visualise` skill by reference. Ask it for layout or diagram ideas, then translate the result into PPT-native tokens.

## 2. Reduce the design into tokens

Lock down a small system that can survive across the whole deck:

- background colors
- accent colors
- type sizes and weights
- padding and gutters
- divider or shape motifs
- chart styling rules

This is what keeps later slide edits from drifting.

## 3. Build the first full pass quickly

Do not over-polish slide 1 while slide 8 has no layout yet. Build the whole deck once, then review it as a system.

For that first pass:

- keep text native where possible
- keep diagrams simple
- prefer direct labels over legends
- avoid dense paragraphs
- avoid switching layout logic every slide

## 4. Review with thumbnails, not only slide-by-slide

The deck needs a grid review because local slide quality can hide deck-level inconsistency.

Use:

`python scripts/thumbnail.py output.pptx workspace/thumbnails --cols 4`

Read the grid and ask:

- does the deck have a coherent rhythm
- are there too many layout styles
- do titles sit at consistent heights
- are any slides obviously denser than the others
- does one slide have a weaker color system or spacing system

## 5. Fix root causes, not just symptoms

Typical fixes:

- shorten copy instead of shrinking type indefinitely
- change a crowded slide to a two-slide sequence
- replace a fragile custom composition with a cleaner archetype
- simplify a chart instead of forcing more labels into it
- move from browser-rendered layout to native PPT shapes if editability is slipping

## 6. Reserve low-level editing for the end

Use `replace.py` when the layout is right and text needs disciplined replacement.

Use OOXML only when native APIs are not enough:

- comments
- speaker notes
- masters or layouts
- theme details
- validation-sensitive XML edits

Low-level editing is powerful, but it should be the targeted repair layer, not the default creative layer.
