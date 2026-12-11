---
name: draw-a-diagram
description: "Supapix: The person wants a DIAGRAM on a Supapix board — a flowchart, process, decision tree, system or architecture diagram, ER / data model, state machine, org chart or hierarchy, or a strategy canvas (SWOT, business model canvas, customer journey, service blueprint, Wardley map, retro) — or has Mermaid text to bring in or take out."
---
# Skill: Draw a diagram (topology in, layout done for you)

Never place boxes and arrows one at a time. Describe WHAT connects to WHAT; Supapix lays it out, binds every arrow to its shapes and keeps it all editable.

## 1. Pick the vocabulary first
Name two or three options and say why the winner fits. A generic box diagram is the fallback, not the default.

| The content is | Use |
|---|---|
| steps, decisions, a process | `add_diagram` (type: start, end, process, decision, data, doc, io) |
| services, apps, databases, outside systems | `build_canvas { kind: "architecture" }` (or `add_diagram` with node types service, ui, client, external, queue) |
| entities with fields | `build_canvas { kind: "erd" }` |
| a status lifecycle ("draft → review → live") | `build_canvas { kind: "states" }` |
| a feature deep-dive: records, journey, edge cases, risks | `build_canvas { kind: "prdsub" }` |
| a hierarchy, outline, org chart | `add_tree` (an outline) or `add_diagram` direction TB (boxes) |
| strengths / weaknesses / opportunities / threats | `add_swot` |
| a business model | `add_bmc` |
| how a customer feels at each stage | `add_journey` (emotion 0–1 per phase) |
| front-stage and back-stage of a service | `add_blueprint` |
| strategy: what to build or buy | `add_wardley` |
| a sprint retrospective | `add_retro` |
| Mermaid text the person already has | `import_mermaid { text }` |

Put each diagram on a typed canvas: `list_canvas_types`, then `create_canvas { name, type }` (architecture, userflows, datamodel …), and pass the same `pageName` to the drawing call.

## 2. Build it in one call
`add_diagram { title, pageName, direction, nodes, edges }`
- `nodes: [{ key, label, subtitle?, type?, swimlane? }]`: a short label, the detail in `subtitle`.
- `edges: [{ from, to, label, dashed?, tone? }]`: from / to are node keys. **Label every edge** with what flows or what causes the move ("payment token", "Approve"). `dashed: true` for async or optional; `tone` (danger, success, warning…) for error and happy paths.
- `direction`: "TB" when there are decisions, "LR" for a pipeline.
- `swimlane`: nodes with the same name share a labelled band (who does what).
- `template: "service-blueprint" | "journey" | "swot"` switch the layout (give `lane` 1–4 or `quadrant`).

Aim for 6–15 nodes. More than that: split into two diagrams, or nest a deeper canvas.

## 3. Check it
1. `validate_canvas { pageName }`: dead ends, unreachable nodes, a decision with one branch, overlaps.
2. `get_canvas_snapshot { pageName }` and LOOK: crossing lines, clipped labels, boxes off on their own.
3. Fix: `tidy_layout` re-lays a messy diagram; `add_node` + `connect_nodes` add to it; `edit_connector` re-attaches, re-routes or relabels one arrow; `update_item` changes a box's words.
4. Look again before you say it is done.

## 4. Afterwards
- `export_mermaid { pageName }` gives Mermaid text for a README or another tool.
- On an architecture diagram, `add_system_journey` traces one user action ("Sign up") through the boxes as a step-by-step tour. Read the canvas first: every box it names must exist.
- Strategy canvases read back cheaply: `get_canvas` returns each one's `template` (the SWOT lists, the journey's phases), so you can answer questions about them without a picture.

## Never
- Never hand-place a diagram with `add_shape` / `add_note` and loose arrows.
- Never leave an arrow without a label.
- Never draw a real codebase by hand when it can be scanned: use `map-a-codebase`.
