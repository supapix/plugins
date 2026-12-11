---
name: import-files
description: "Supapix: The person wants to BRING SOMETHING INTO Supapix — \"import my Figma file\", a Lottie or After Effects animation, Mermaid diagram text, a PDF, Word or Markdown document, a spreadsheet, Photoshop or Illustrator files, images, videos, or a whole folder — and have it land as editable items on a board."
---
# Skill: Import files (each format through its own door)

First ask: where is the file? A file on the person's computer can only be read by the Supapix desktop app (connected to this AI) or by the person dragging it into Supapix. Over the internet connection, use https URLs, text you can read yourself, or items already on the board. Never paste large files as base64.

## Pick the door
| The file | Do this |
|---|---|
| Figma design (.fig) | Desktop: `import_figma_file { filePath, name? }`: a NEW project, one canvas per Figma page, with styles, variables and components in a Design library. Otherwise the person saves a local copy in Figma (File → Save local copy) and drags the .fig into Supapix. |
| one Figma frame, by link | `add_screen { title, figmaUrl }` (the real frame as a screen body) |
| Lottie / After Effects (Bodymovin .json, .lottie) | `import_lottie { url }`, `{ json }`, or `{ fileItemId }` for a file already on the board: an editable animation; read its report for anything approximated |
| Mermaid text | `import_mermaid { text, pageName }` (flowcharts and erDiagram; other Mermaid kinds aren't read yet) |
| a PRD, spec, notes (.pdf, .docx, .md, .txt) | `ingest_document { text, filename, kinds? }` (or `{ filePath }` on the desktop): it extracts the spec and builds canvases; poll with `{ jobId }`. To keep the words as a readable page, `add_document { markdown, title }`. See `document-a-prd`. |
| a PDF to show as it is | `add_media { type: "pdf", src: "https://…" }`; then `pdf_summary { itemId }` for a short summary |
| a spreadsheet (.csv, .xlsx) | read it and `add_table` (see `tables-and-charts`), or `import_file` on the desktop |
| images | `add_image { src }` (desktop: `{ filePath }`, up to 25 MB) |
| video, audio, social embeds | `add_media { type, src }` (see `make-a-video`) |
| a 3D model (.glb) | `add_3d { modelUrl }` (see `make-3d-objects`) |
| Photoshop, Illustrator, .eps, .heic and RAW photos, .zip, a folder | desktop: `import_file { filePath | filePaths | folderPath }` (exactly like a drag-in); otherwise the person drags them in |
| a website page | `add_webpage { url }` (see `map-a-website`) |

## After it lands
1. `get_canvas` (or `list_canvases` for a new project) to find what was made; big imports keep uploading after the answer.
2. LOOK: `get_canvas_snapshot`, or `render_frame` a frame. Compare with the original if you can.
3. Report plainly: what came in, what was approximated or held back (import reports list it by layer or item), and where it is (`list_canvases` gives each canvas's link).

## Never
- Never retype a document onto cards: ingest it, or place it as a document.
- Never try to get round a refused file: `import_file` refuses hidden folders, ~/Library, keys and credential files on purpose.
