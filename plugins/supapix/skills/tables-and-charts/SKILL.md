---
name: tables-and-charts
description: "Supapix: The person has DATA — a spreadsheet, a CSV, pasted numbers, a comparison — and wants it on a Supapix board as a table and/or a chart, or wants an existing table sorted, totalled, restyled or charted. For numbers on a slide, use design-data-slides as well."
---
# Skill: Tables and charts (from a spreadsheet to a board people can read)

## 1. Get the data in
- **A file on the person's computer** (.csv, .xlsx, .tsv): read it yourself if you can open it, then pass the rows to `add_table`. With the Supapix desktop app connected, `import_file { filePath }` drops it as if dragged in. Over the internet connection, ask the person to drag the file into Supapix, then work on the table it makes.
- **Pasted numbers or a list**: tidy them into headers + rows yourself.
- **A table already on the board**: `get_canvas` gives its id; `get_canvas { detail: "full" }` its cells.
Never invent or "round off" figures. If a value is missing, leave the cell empty and say so.

## 2. Is it really a table?
A table is for a true grid: several things compared across several attributes. A one- or two-column "table" is a list: use cards, a kanban (`make-a-task-board`) or a timeline (`launch-plan`) instead.

## 3. Build the table
`add_table { title, headers, rows, styles?, pageName }`: rows are arrays of cell text in header order. More than about 12 columns or 200 rows: split it into a summary table and a detail table.

Then shape it with `edit_table { id, ops }` (rows and columns are 0-based; row 0 is the header):
- **Types**: `set_column_type { columns, type }`: number, currency, date, progress, status, checkbox, link, tags. Typed numbers sort and total properly.
- **Totals and formulas**: `set_cell { row, col, value: "=SUM(B2:B9)" }`; formulas recompute when cells change.
- **Order**: `sort { column, direction }` (a view; `keep_order` makes it stick), `move_row`, `freeze { count }` keeps the first columns in view on a wide table.
- **Look**: `style_cells { range: "A1:F1", set: { bold, background, color, align, fontSize } }`: numbers right-aligned, one highlighted row at most, totals bold. `fit_columns` sizes columns to their text.
- **Structure**: `insert_rows`, `delete_rows`, `insert_columns`, `delete_columns`, `merge` for a group header.

## 4. Add a chart only when it shows something the table hides
`add_chart { title, chartType, categories, series: [{ label, data, color? }] }`
- change over time → `line` (or `area`);
- comparing categories → `bar`, sorted by value unless the order means something;
- parts of a whole, five parts or fewer → `pie`; more → a bar;
- several attributes per option → `radar` (sparingly).
Title the chart with the finding ("Sydney grew fastest"), not the metric ("Sales by city"). One accent colour for the series that matters, grey for the rest. If you chart numbers you worked out, say so in the title.

Place the chart beside its table (same top edge), or use `arrange` to tidy the canvas.

## 5. Check
`get_canvas_snapshot` (or `render_frame { itemIds: [tableId, chartId] }` to see them full size): every number legible, nothing cut off, totals right. Tell the person what you built and any rows or values you skipped.
