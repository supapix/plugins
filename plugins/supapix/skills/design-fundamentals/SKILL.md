---
name: design-fundamentals
description: "Supapix: You are placing type, shapes, pictures or tables on a frame (a slide, a poster, a social tile, a page, a screen mock-up) and it has to look designed — or the result looks amateur, cluttered, misaligned or \"off\" and you need the rules to fix it. Use alongside any build skill."
---
# Skill: Design fundamentals (the rules, with numbers)

Good layout is a small set of decisions made once and applied everywhere. Decide the grid, the type scale, the spacing steps and the palette BEFORE the first `add_*`, write them down in your plan, and use only those values.

## 1. Grid and margins
- **Margin:** 6–8% of the frame's shorter side on every edge (1920×1080 slide → 134 px; 1080×1080 tile → 72 px; A4 at 794×1123 → 64 px).
- **Columns:** divide the space inside the margins into 12 columns with a 24 px gutter (slides) and place every item on column edges. Common splits: 12 (full), 6 + 6, 8 + 4, 4 + 4 + 4.
- **Rows:** align tops. Items in a row share `y`; items in a column share `x`. "Nearly aligned" (1–6 px out) reads as a mistake: `align_items { ids, align: "left" | "top" | … }` makes it exact.
- `set_frame_guides` / `apply_grid_preset` draw the grid on the frame so you and the person can see it.

## 2. Type
- **Scale:** pick 4 sizes with a clear step between them (ratio ≥ 1.25) and use nothing else. Slide: 112 / 60 / 32 / 22. Poster: 160 / 64 / 28 / 18. Social tile: 96 / 44 / 28 / 20.
- **Families:** one, or two (a heading face and a body face). Weights: regular (400) and one bold (700 or 800). Not five weights.
- **Line height:** display type 0.95–1.1 · headings 1.1–1.2 · body 1.4–1.5.
- **Tracking:** large display type tightens (−1% to −3% of its size); small uppercase labels open up (+2 to +3 px).
- **Line length:** 45–75 characters for body text. A wider box makes text harder to read, not better.
- **Alignment:** left-align by default. Centre only short, standalone lines (a cover title, a quote). Never justify.
- **Hierarchy check:** squint at the render. You should see ONE thing first, then a second, then the rest. If two things fight, make one smaller or lighter.
- **Emphasis:** bold a few words (`markdown: true`, `**like this**`), not whole paragraphs. Never underline for emphasis. Never ALL CAPS for more than a short label.

## 3. Space
- **Steps:** use 8, 16, 24, 32, 48, 64, 96 px and nothing in between.
- **Proximity:** things that belong together sit closer (8–24) than things that do not (48+). A label sits nearer to its value than to the next label.
- **Whitespace is a design element:** aim for 30–50% of the frame empty. A full frame has no focus.
- **Padding inside a shape:** at least 24 px between a card's edge and its text; the same on all four sides.

## 4. Colour
- **60 / 30 / 10:** a base colour for most of the surface, a secondary for structure, an accent for the one thing that matters. Read the brand first: `get_brand`, then pass `brand.<name>` wherever a colour is taken.
- **Contrast (WCAG):** body text ≥ 4.5:1 against what is really behind it; large type (≥ 36 px, or bold ≥ 28 px) ≥ 3:1. Grey text on a coloured block usually fails: use the block's ink (white or near-black).
- **Meaning stays fixed:** if green means "up" on one slide it means "up" on all of them.
- **Text on a picture:** put a solid or 60%+ opaque block behind it, or put it on a calm area. Never straight onto detail.

## 5. Shapes, pictures, lines
- **One corner radius** for the whole piece (0, 8, 16 or 24). One stroke weight (1–2 px). Mixing them looks accidental.
- **Pictures:** crop to the subject, keep one aspect ratio for pictures that sit in a set, never stretch (`update_item` crop fields change the crop, not the proportions).
- **Shadows and gradients:** none, or one quiet one used the same way everywhere.
- **Icons:** one set, one weight, one size, optically the same height as the text beside them.

## 6. Repetition
The same kind of thing looks the same everywhere: every title at the same x / y / size / colour, every card the same width and padding, every caption the same style. Build one, then copy its values exactly (`item_action duplicate`, or reuse the numbers).

## 7. Check your work
`render_frame { frameId }` and look. Then `audit_frame { frameId }`: it measures overflow, items off the frame, overlaps, near-miss alignment, tight margins, weak contrast and too many fonts or sizes, and gives a fix for each. Rules 1–4 above are what it checks; rules 5–6 and taste are yours to check by eye (see `review-a-design`).
