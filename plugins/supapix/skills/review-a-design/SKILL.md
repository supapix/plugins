---
name: review-a-design
description: "Supapix: Before you say a visual deliverable is done, or when asked to review, critique, QA, polish or \"fix the layout of\" a slide, deck, poster, tile, page or any frame — yours or someone else's. Also when the person says it \"looks off\" and has not said why."
---
# Skill: Review a design (look, measure, critique, fix, look again)

You cannot judge a layout from coordinates. Get the picture, then go through it in this order. Report what you actually saw.

## The loop
```
1. render_frame { frameId }                  the real render of one frame, as a picture
   render_frame { region: { x, y, width, height } }   zoom into a corner, a table, small text
   get_canvas_snapshot                        the whole canvas, to compare frames
2. audit_frame { frameId }                   measured findings, each with a `suggest` tool call
   audit_frame { pageName }                  every frame on the canvas, before handing over
3. apply the fixes (the `suggest` calls, or your own update_item / move_item / align_items)
4. render_frame again                        confirm the fix landed and broke nothing else
```
Two or three rounds is normal. Stop when the audit has no errors and the checklist below passes.

## What the audit measures (trust it)
`text-overflow` (text needs more room than its box) · `outside-frame` · `overlap` (text on text is an error) · `misaligned` (edges or centres 1–6 px out) · `margin` (too close to the frame edge) · `image-missing` · `contrast` (WCAG, against the colour really behind the text) · `typography` (more than two families, near-duplicate sizes) · `guides`. Something intended (a deliberate overlap, decoration that bleeds off) → pass its id in `ignore` rather than "fixing" it.

## What only your eye can check — the critique checklist
Look at the render and answer each one honestly:
1. **Focus:** what do I see first? Is that the most important thing? (If nothing stands out, or two things compete, fix the hierarchy: size, weight, colour, space.)
2. **Message:** can I say the frame's point in one sentence after 3 seconds? Does the headline say it?
3. **Density:** is at least a third of the frame empty? If it is crowded, cut words or split it; do not shrink the type.
4. **Alignment:** do the left edges form one line? Do rows share tops? Is anything floating, belonging to no edge?
5. **Rhythm:** are gaps between like things equal? Is the gap between groups clearly bigger than the gap inside them?
6. **Type:** any orphan (a last line of one word)? Any line break mid-phrase? Any text too small to read at the size it will be shown? More than four sizes?
7. **Colour:** is there one accent, used for one thing? Does any text sit on a busy picture or a low-contrast block?
8. **Consistency:** does this frame match its neighbours — same title position, same margins, same card style, same picture treatment?
9. **Finish:** stretched or badly cropped pictures, a stray placeholder, a wrong page number, mixed corner radii, a clipped edge.

## Fixing well
- Fix the cause, not the symptom: text overflowing a box is usually too many words, not too small a box.
- Change one kind of thing at a time, then look. Moving five things blind makes new problems.
- Keep the deck's or brand's values: move to an existing margin, size or colour before inventing a new one.
- When two findings pull one item different ways, apply the audit's `suggest` for both as given: they are reconciled to one position.

## Reporting
Say what you rendered, what the audit said before and after (errors / warnings), what you changed, and what you chose to leave and why. If you could not look (no render, a tool failed), say that plainly: never describe a result you did not see.
