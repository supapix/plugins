---
name: make-3d-objects
description: "Supapix: The person wants something in 3D on a Supapix board — a 3D object, 3D text or an extruded logo, a product shot or turnaround renders, a .glb model placed and styled, a model made from a photo, or a GLB / web embed exported."
---
# Skill: Make 3D objects (build, stage, render)

## 1. Built or generated? Ask when unclear
- **Built in the editor (free)**: `add_3d` makes a primitive, 3D text, a shape or logo extruded in place, or places a .glb model from a URL.
- **Generated from a photo (paid)**: `set_3d_references` → `generate_3d_model`. Costs come from the person's monthly AI allowance; it asks first.
Skip the question when their words say it ("model this photo" = generated; "make our logo 3D" = built).

## 2. Build
- A primitive: `add_3d { primitive: "box" | "sphere" | "torus" | "cylinder" | "cone" | "capsule" | "plane", color, metalness, roughness }`.
- 3D text: `add_3d { text: "LAUNCH", font: "sans-bold", depth, bevel }`.
- A logo or shape already on the board: `add_3d { fromItemId }`: extruded where it sits; the flat original is hidden.
- A model file: `add_3d { modelUrl: "https://….glb" }` (a .gltf must embed its buffers).
- A ready-lit scene to drop a model into: `add_3d { starter: "product-mockup" | "character-turnaround" | "hero-3d" }`.
Change it after with `edit_3d { itemId, … }` (colour, rotation, camera, spin) or `edit_3d { itemId, ops }` for several objects, materials, lights and effects in one scene.

## 3. From a photo (paid)
1. `set_3d_references { front, side?, back?, subject }`: front is required (an image item id or an https image). To isolate one person from a group photo, `edit_image` it first (also paid).
2. `generate_3d_model { itemId, tier: "draft" }`: quick and cheap, to check the likeness. Answers `needsConfirmation`: tell the person the cost, wait for yes, call again with the `confirmToken`.
3. `get_3d_job { jobId }` until done, then `inspect_3d_model { itemId }`: look at it from every side against the references.
4. When the draft is right: `generate_3d_model { itemId, tier: "final" }` (asks again), inspect, then `place_3d_version { itemId, approve: true }`.
The unseen sides are invented; there is no rigging or animation. Every version is kept.

## 4. Stage it like a product photo
`stage_3d { itemId, lighting, backdrop, backdropColor, finish, color, framing }`:
- "product shot on white" = `{ lighting: "product", backdrop: "solid", backdropColor: "#ffffff" }`;
- "make it matte black" = `{ finish: "matte", color: "#111111" }`;
- framing: front, three-quarter, side, back, top, hero, close-up; `turn: 30` rotates it 30°.
Looks are stored on the item; the model file never changes (`resetLook: true` clears them).

## 5. Render and export
- `render_3d { itemId, quality: "2x", transparent?, angles: 1 | 4 }`: a PNG placed beside the item; `angles: 4` gives front, ¾, side and back in a row.
- `export_3d { itemId, format: "embed" }`: a GLB with the look baked in, plus a `<model-viewer>` snippet for a web page.
Look at every render with `read_image` before you hand it over.
