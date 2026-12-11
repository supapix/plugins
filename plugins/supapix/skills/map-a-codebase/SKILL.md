---
name: map-a-codebase
description: "Supapix: You have a path to a real code repository (the user is vibe-coding in it, or points you at a folder) and wants its architecture / health / structure documented in Supapix."
---
# Skill: Map a Codebase

Don't hand-draw a codebase — Supapix can generate the real, code-grounded architecture from source. Use this whenever you have an absolute repo path.

## Sequence (the user watches it build live)

1. **House it.** `where_am_i`, then `create_board` named for the repo (e.g. the folder name). 

2. **Generate the architecture.** `generate_lens` with `{ lens: "architecture", path: "<absolute repo path>" }`. This walks the folder locally (source never leaves the machine), runs the analyzer, and draws the real System Architecture map onto its own canvas — components, layers, and dependencies. Takes ~30–60s on a big repo; tell the user it's analysing.

3. **Run a health/security scan.** `run_scan` with `{ scan: "secret-exposure", path: "<repo path>" }` and/or `{ scan: "stride-threat-model", path }`. Results feed the Health/Scans view; summarise the top findings for the user.

4. **Tour the graph.** Use the read tools to explain what you drew — `get_architecture` (components, top hubs, edge count), `explain_node` for the biggest hub, `get_clusters` for the module structure, `get_health` for the scan rollup. Turn these into a plain-English summary the user can act on.

5. **Layer intent on top.** Add a "Notes" canvas with a FEW short cards: the riskiest module, the biggest coupling hotspot, one refactor worth doing. Keep each to a line (cards crop).

## Rules
- Always prefer `generate_lens` over hand-drawing `add_node`s for a real codebase — it's grounded in the actual imports, not guessed.
- The path must be ABSOLUTE and on the same machine as the desktop app.
- If `generate_lens` only supports `architecture` today, draw data-model / flows by hand with `add_node`/`connect_nodes` from what the graph read tools tell you.

## Done when
The board has a real code-derived architecture canvas, a scan result reflected in Health, and a short written tour of the hubs, clusters, and risks.
