---
name: edit-images
description: "Supapix: The person wants to work on a PICTURE in Supapix — edit a photo (remove or replace the background, colour-correct, warm it up, crop to the face, upscale), redraw part of an image, make an image or a few variations with AI, or find a free stock photo."
---
# Skill: Edit images (cheapest tool that does the job first)

## 1. Get the picture
- Already on the board: `get_canvas` for its id; `where_am_i` shows what the person selected. "This photo" usually means the selection.
- From the web: `add_image { src: "https://…" }`. A file on the person's computer: with the desktop app connected, `add_image { filePath }`; over the internet connection, ask them to drag it into Supapix.
- A free stock photo: `add_stock_photo { query, orientation? }`; the credit and licence come with it. `pick: n` takes another result.
Look at it before you change it: `read_image { itemId }`.

## 2. Pick the right tool
| The person says | Use | Cost |
|---|---|---|
| remove / replace / blur the background, crop to the face, make it bigger | `photo_job { itemId, job }` (remove_background, replace_background with `background`, blur_background, crop_to_face, upscale) | well under 1¢, runs straight away |
| brighter, warmer, more contrast, black and white, punchier, film grain | `adjust_image { id, ops: [{ op: "add", type, edit }] }` | free, never changes the file |
| the same look over a whole frame, or one photo inside a frame | `add_adjustment_layer { frameId, edits, clipped?, aboveId? }` | free |
| change WHAT is in it ("remove the car", "make it a watercolour") | `edit_image { itemId, prompt, maskPng? }` | paid, asks first |
| a new picture from words | `generate_image { prompt, width, height }` | paid, asks first |
| a few options to choose from | `image_variants { prompt, count, referenceItemIds? }` | paid, asks first |
| an illustration, icon or logo | build it as vectors instead: `add_vector` (editable, free) | free |

Photographers' order for `adjust_image`: whiteBalance, tone, vibrance and colorMixer first, then creative steps (hueSaturation, curves, gradientMap, grain). Examples: "warm it up" = `{ op: "add", edit: { type: "whiteBalance", temperature: 25 } }`; "black and white" = `{ op: "add", edit: { type: "hueSaturation", saturation: -100 } }`. Change a step later with `update` and its `editId`, or `clear` to start over.

## 3. Paid steps
`edit_image`, `generate_image` and `image_variants` answer `needsConfirmation`. Tell the person what you will make and the cost, wait for yes, then call again with the `confirmToken`. A redraw is placed BESIDE the original, never over it. For an image ask, never use `generate_video`.

## 4. Look, then report
`read_image { itemId }` on the result (or `render_frame { itemIds: [before, after] }` to compare). Check edges of a cut-out, skin tones, and that nothing important was lost. Tell the person what you changed; every non-AI step can be undone or adjusted in the photo editor.

## Tips
- Text over a photo: put the text on a calm area, or a solid block behind it (`design-fundamentals`).
- To use a picture as a brand logo or asset: `brand-and-design-system`.
- To turn a photo of an object into a 3D model: `make-3d-objects`.
