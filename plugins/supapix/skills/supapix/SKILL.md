---
name: supapix
description: "Use Supapix as the project's visual brain from inside your IDE/agent. Pull the knowledge graph, architecture, health, route map and clusters for any codebase Supapix has open, query dependencies, run runtime QA, export the graph, and log ideas/todos back onto the canvas. Invoke whenever you need cross-file project context (\"the why\"), an architecture/dependency answer, a security/health read, or want to record a decision where the human will see it."
---
# Supapix — visual project brain (in-IDE)

Supapix ingests a codebase / repo / website and renders it as an infinite canvas
of **lenses** (System Architecture, Dependency Map, System Map, User Flows,
System Health, Scans, User Interface, Knowledge Graph, …). It also *runs* the
user's app and scans it. This skill lets you read and write that brain over MCP
so your answers are grounded in the project's real structure and decisions — not
just the files in front of you.

## Connection

This plugin adds Supapix's MCP server, `supapix`, at https://app.supapix.ai/mcp. The first time you use it, the person signs in to Supapix in their browser and clicks **Allow**. Nothing to copy, no keys. If the tools are missing or say "not signed in", tell the person to connect it: in Claude Code, `/mcp` → plugin:supapix:supapix → Authenticate; in Claude.ai or Claude Desktop, Connect under the plugin's Connectors; in Codex, type `/mcp login supapix` in a session (the Codex app: Connect on the plugin's page).

Tools that read files on the person's computer (codebase scans, running their app, `show_states`) need the Supapix desktop app. Everything else works from the cloud.

Start a session with `list_boards` → `open_board` (or `create_board` for a new project). For a design job, load the matching Supapix skill first (`list_skills` / `get_skill`).

## When to use which tool

**Before starting a task — get oriented:**
- `get_project_context` — the most influential entities + relationships + the
  *rationale* behind them (the "why" that isn't in the code). Start here.
- `get_architecture` — component counts, types, the most-connected ("god")
  components, edge count.
- `get_clusters` — the modules/communities the system partitions into
  (label-propagation), with each cluster's hubs. Use to scope a change.

**Answering a structural question:**
- `search_graph` → `get_entity` — find a node, then expand its neighbours +
  relationships.
- `explain_node {node}` — one-call "tell me about X": role (hub/entry/leaf/
  orphan/intermediary), dependencies both ways, blast radius, and cluster.
- `get_neighbors {node}` — what a component depends on / what depends on it.
- `shortest_path {from,to}` — how two components are connected (blast-radius,
  refactor impact).

**Quality / risk:**
- `get_health` — overall grade, per-domain scores (security/perf/reliability/…),
  top open findings with file locations. The Security domain includes a
  **STRIDE × OWASP** threat model.

**Seeing the running app (desktop app only):**
- `show_states {query}` — when the person asks to SEE a flow, feature, section
  or screen of their running app ("show me onboarding"), bring it up as live
  frames on the Live App canvas. No query = the index (from the repo's
  `supapix.states.json` and the User Flows lens). A `choose` answer means two
  entries fit: ask, then call again with `entryId`. `app_not_running` means
  Live App → Run app first.

**Hand off / export:**
- `export_graph {format}` — `json` | `mermaid` | `cypher` | `dot` (Graphviz) |
  `graphml` (Gephi/yEd/Cytoscape) | `obsidian` (one note per component).

**Write back so the human sees it on the canvas:**
- `create_idea` / `add_thought` / `mark_actioned` — log ideas + decisions onto
  the Ideas board (mark_actioned turns the card green with a summary + parked
  alternatives).
- `create_todo` / `complete_todo` — manage to-do cards.
- `create_canvas` / `list_canvases` — manage pages.

## Working rules

- **Ground every claim in the graph.** If you assert a dependency or a risk,
  it should come from `get_neighbors` / `get_health`, not a guess. Edges in the
  architecture graph are AI-*inferred* (tagged `confidence:"inferred"` in
  exports) — say so when it matters.
- **Record decisions where they'll be seen.** When you finish something the user
  was weighing, `mark_actioned` the relevant idea with what you built, the
  option chosen, and the parked alternatives — don't let it live only in chat.
- **Never write code silently on the user's behalf from a scan finding.** Health
  findings ship a paste-ready fix prompt; surface it, let the human apply it.
