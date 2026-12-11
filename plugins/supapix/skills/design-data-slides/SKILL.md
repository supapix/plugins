---
name: design-data-slides
description: "Supapix: A slide, page or frame has to show NUMBERS — a table, a chart, KPIs, a comparison of options, a financial summary, a timeline of results — or an existing table or chart is hard to read and needs designing."
---
# Skill: Design data slides (tables, charts, big numbers)

A data slide answers one question. Say the answer in the headline, then show only the numbers that prove it.

## 1. Choose the form
| The point is… | Use | Not |
|---|---|---|
| one figure | a big number (`create_artifact` / `edit_deck` layout `big-number`, or `add_text` at 160–220 px) with a one-line caption | a chart with one bar |
| a few figures side by side | 2–4 stat blocks in a row (number 96–120 px, label 24 px under it) | a table |
| change over time | a line chart (`add_chart`) | a pie |
| ranking / comparing categories | a bar chart (`add_chart` chartType `bar`), sorted by value | a 3D or stacked chart |
| parts of a whole (≤ 5 parts) | the numbers as stat blocks, or a pie of at most 5 slices | a pie with 9 slices |
| exact values across several attributes | a table (`add_table`) | a paragraph |
| options against criteria | a table with one row per option, the recommended one highlighted | three text columns |

## 2. Tables that read at slide size
Build with `add_table { headers, rows, styles?: [{ range, set }] }`; restyle with `edit_table { id, ops: [{ op: "style_cells", range: "B2:D4", set: { … } }] }`. `set` takes bold, italic, underline, color, background, align, fontSize.

- **Size for the room:** on a 1920×1080 slide give cells `fontSize` 24–28 (a table's default text is far too small for a slide) and make the table span the slide's content width (`update_item { id, set: { width } }`, or `edit_table` `set_column_width` / `fit_columns`). Set the size for the body cells: `style_cells { range: "A2:<last>", set: { fontSize: 24 } }` (the header row keeps its own look; only `align` shows on it).
- **At most 6 columns and 8 rows** on a slide. More than that: cut columns, group rows, or move the detail to an appendix slide.
- **Align by type:** text left, numbers RIGHT (so digits line up), headers the same as their column. A whole row is a range: `"A1:F1"`.
- **Numbers:** same decimals down a column, thousands separators, units in the header ("Revenue, A$m") not in every cell.
- **Header row:** the table draws its own header look. Body rows plain: no heavy grid, no zebra stripes unless there are 6+ rows.
- **One highlight:** tint the single row or cell the headline is about (`background` in the accent at low strength, or bold + accent `color`). Highlighting three things highlights none.
- **Totals:** bold, last row, with a rule above.

## 3. Charts
- Title the chart with the finding, not the metric. Label the axes with units.
- Sort bars by value unless the order has meaning (time, a funnel).
- One accent colour for the series the point is about; grey for the rest.
- Start bar axes at zero. Label values directly on bars or line ends and drop the legend when you can.
- Charts draw on the canvas; if you need the chart in an exported file, `render_frame` the slide and check the chart is in the picture before relying on it.

## 4. Layout
- Headline (the answer) at the top, 56–64 px, on the deck's left edge.
- The data takes 60–70% of the slide. A one-line "so what" or source note in 22–24 px under it.
- Table or chart edges sit on the slide's margins and line up with the headline's left edge.
- Source and date of the data go in the foot, small. If the user gave no figures, do not invent any: use the layout with their real numbers or leave it out.

## 5. Check
`render_frame { frameId }` and read every number in the picture: is it legible, is anything cut off, does the highlighted cell match the headline? Then `audit_frame { frameId }` for overflow, margin, contrast and alignment, and apply each `suggest`.
