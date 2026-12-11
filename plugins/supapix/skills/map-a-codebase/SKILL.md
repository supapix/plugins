---
name: map-a-codebase
description: "Supapix: The person has a code repository (they are building in it, or point at a folder) and wants it mapped in Supapix — architecture, app map, data model, API, routes, security and health — or asks a structural question about it (\"what depends on X\", \"what breaks if I change Y\", \"where does Z live\") on a board that already has a code map."
---
# Skill: Map a codebase (generated from the code, then questioned)

Never hand-draw a codebase: Supapix reads the real imports, routes and schemas. Reading the code itself needs the Supapix DESKTOP APP connected to this AI (the code never leaves the person's computer). Over the internet connection you can still question and extend maps that were already made.

## 1. House it
`where_am_i`, then `create_board { name: <repo folder name> }` (or `open_board` if the project has one). The path must be ABSOLUTE and on the computer running the desktop app.

## 2. Generate the maps (desktop app)
`generate_lens { lens, path }`, one lens at a time, telling the person what is being read (30–60 s on a big repo; a longer build answers `{ status: "running", jobId }`: call `generate_lens { jobId }` later).

| The person wants to see | lens |
|---|---|
| the parts of the app and how they connect (start here) | `appmap` (no AI; `open: "<part>"` opens a deeper canvas) |
| components, services, stores and dependencies | `architecture` |
| the database tables and links | `datamodel` |
| every API endpoint | `api` |
| pages and routes, by who can see them | `sitemap` |
| what the product does, as features | `capabilities` |
| routes ↔ stores ↔ outside services | `dataflow` |
| the project's own docs as documents (also fills the wiki) | `docs` |
| the running app's home screen, live | `liveapp` (installs and runs it: asks first) |
| the as-built colours, type and spacing | `designsystem` |

Board lenses (no path; they read what is on the board): `health`, `roadmap`, `erd`, `journey`.

## 3. Scan for risks (desktop app)
`run_scan { scan: "secret-exposure", path }` and `{ scan: "stride-threat-model", path }`. Results land in Health; `get_health` gives the grade, per-area scores and the top findings with file locations. Each finding carries a fix prompt: show it to the person; don't change their code from a finding unless they ask.

## 4. Question the map (works over either connection)

| Question | Tool |
|---|---|
| overview: how many components, the most-connected ones | `get_architecture` |
| the modules it falls into | `get_clusters` |
| "tell me about X" | `explain_node { node }` |
| what X depends on, and what depends on X | `get_neighbors { node }` |
| what breaks if X changes | `impact_of { target }` (component level) |
| how A reaches B | `shortest_path { from, to }` |
| a fact or "how does auth work" across maps and wiki | `retrieve { query }`, `resolve_entity { name }` |

Code-level detail needs the repo on this computer (desktop): `code_impact { repo, target }` gives the real blast radius of changing a file or function (`change: "removeField:name"` says whether an edit breaks callers); `resolve_ui { repo, q }` finds the source of a UI element; after uncommitted edits, `rescan_code { repo }`.
Architecture edges are partly INFERRED: say so when it matters (`export_graph` marks them).

## 5. Tell the person what you found
A short plain summary: the main parts, the riskiest module, the biggest coupling hotspot, the top scan findings, one refactor worth doing. Put it on a "Notes" canvas as a short document or a few cards, one line each.

## 6. Hand off
`export_graph { format: "mermaid" | "json" | "dot" | "graphml" | "cypher" | "obsidian" }` for other tools. To carry what you learned to the next session, use `project-memory`.
