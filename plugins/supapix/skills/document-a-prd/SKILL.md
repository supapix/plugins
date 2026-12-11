---
name: document-a-prd
description: "Supapix: The user hands you a brief, PRD, spec, feature doc, client email, or product idea and wants it documented / planned / visualised in Supapix."
---
# Skill: Document a PRD

Turn a written brief into a rich, multi-canvas Supapix board the user can show a client or manager. The golden rule is **TRANSFORM, don't transcribe** — a PRD becomes a diagram + a timeline + a plan + tables, never paragraphs pasted into cards.

## A long document or a suite of PRDs
For a big file or several PRDs at once, `ingest_document { text, filename }` (desktop: `{ filePath }`) runs the same pipeline as a drag-in: it extracts the spec and builds the canvases, one deep-dive per feature PRD. It answers a `jobId`: call again with `{ jobId }` every ~30 s until done, then check and extend what it built with the steps below. For a single brief, build by hand as below.

## Sequence (build for a live audience — the user WATCHES each step land)

Do these one canvas at a time, in order, so the board visibly evolves on screen. Each artefact call switches the app to its canvas and pans the camera — that real-time progress is the point, so don't batch silently.

1. **House it.** `where_am_i` to orient, then `create_board` named for the project (e.g. "Acme — Member Portal"). Check `list_canvas_types` — each artefact below belongs on a TYPED canvas: create it with `create_canvas(name, type)` FIRST, then pass the same `pageName` to the drawing tools. Mapping: component diagram → `architecture` · state machine / journey / process flow → `userflows` · ERD/schema → `datamodel` · site map / screens → `sitemap`. Plans, gantt, kanban, pricing go on plain canvases.

2. **System Architecture** — `create_canvas("System Architecture", type: "architecture")`, the centerpiece. Read the brief for every component, service, integration, database, and external platform, then draw it in ONE call: `build_canvas { kind: "architecture", spec: { title, components, connections } }` or `add_diagram { nodes, edges }` (node `type`: service/ui/client/data/queue/external/actor), each connection LABELLED with what flows ("member status", "payment token", "webhook: activate access"). Aim for a real diagram, 6–15 nodes; never an `add_node` loop. If the brief has a state machine or user journey (e.g. a presales token flow), give it its own `userflows` canvas (`build_canvas { kind: "states" }` or `add_diagram`); an entity model gets a `datamodel` canvas (`build_canvas { kind: "erd" }`). `draw-a-diagram` has the details.

3. **Timeline** (canvas: "Timeline") — if the brief has ANY dates, phases, milestones, or a launch schedule → `add_gantt_chart`, one bar per phase with real start/duration. Almost every project brief warrants this.

4. **Build Plan** (canvas: "Build Plan") — break "what needs building" into a `add_kanban` (columns: Backlog / In Progress / Done, or by phase) OR a `create_todo` checklist on the Todos canvas. Give the user something trackable.

5. **Structured data** (canvas: "Pricing" / "Options") — pricing tiers, plans, packs, comparison matrices → `add_table` (headers + rows). NEVER prose.

6. **Key Decisions** (canvas: "Decisions") — genuine forks in the brief (Option A vs B, native app vs PWA, build vs buy) → a FEW `add_card`s or `create_idea`s, ONE short line each. Note the recommendation.

7. **Open Questions** (canvas: "Open Questions") — unresolved engineering questions from the brief → `create_todo`s or a kanban "Questions" column.

8. **Overview LAST — it's the board's FRONT DOOR, not a leftovers bucket.** Build it deliberately as a cover page, one screen, no scroll, no crop, in this order top-to-bottom:
   - Title note (project name, big) + one-line positioning under it.
   - A stat strip: the 3–6 numbers that define the project as a compact `add_table` or a row of short cards — NEVER stats as prose.
   - A deliberate ROW of 2–3 context cards (client, goal, constraint), all at the SAME y.
   - A "What's here" table of contents: one line per canvas ("System Architecture — components + integrations").
   - Next actions (2–3 bullets max).
   Place items explicitly (x/y) on the Overview — don't trust auto-placement for a cover page. When done, `get_canvas` and CHECK: no item beyond x≈1600 or y≈1000, no diagonal card cascade, nothing overlapping.

9. **Capture the durable knowledge — `add_to_wiki`.** The canvases are the *visual* deliverable; the Wiki is the *persistent, readable memory* a future session (yours or a teammate's) reads instead of re-deriving. As a FINAL step, call `add_to_wiki({ title: "<PRD name>", text: <the PRD's own text> })` — pass the source brief itself, not a re-summary, so the AI extracts entity/concept pages carrying the FACTS and the RATIONALE (the "why" behind each decision), merges them with what's already there, and flags contradictions. This is what makes the board *answerable* later via `ask_workspace` / `get_project_context`. Cheap and idempotent — re-ingesting the same PRD updates pages, never duplicates. (Distinct from `mine_prose`, which mines notes already ON the board into the entity graph; `add_to_wiki` captures the source doc into the readable wiki.)

## Pick the vocabulary BEFORE building
Name 2-3 candidate vocabularies for the document and say why the winner fits (the classic failure is pattern-matching straight to a generic box diagram). The routing: experience business (gym, hospitality, retail, onboarding) → `add_diagram(template:'service-blueprint')` with lanes Customer Journey / Front-stage / Back-stage / Support · linear flow → `template:'journey'` · competitive claims → `template:'swot'` · systems/components → default layered diagram. Composition rule: labelled edges need 260px+ gaps or the labels clip.

## Multi-agent delegation (hosts with subagents)
Parallelise THINKING, serialise WRITING: fan out one subagent per canvas to PLAN its content (returned as JSON nodes/edges/rows), but write canvases ONE AT A TIME — board-level versioning makes concurrent writers reject each other. Each canvas write ends with the snapshot loop before the next begins. Worth it above ~6 canvases or ~150 items; below that a single agent is faster than the coordination overhead.

## Charts — only when the visual earns it
A chart must expose a RELATIONSHIP a table hides — otherwise use the table.
- YES: unit-price/discount decay across pack sizes (line), marginal rates across tiers (bar), scenario floor/ceiling bounds (bar, labelled as derived).
- NO: 3 flat numbers as a bar chart, pies of invented mixes, any chart that decorates rather than reveals.
If you chart derived numbers, say so in the title ("Revenue range — derived from cap × price").

## Rules
- **Review with your eyes, not counts:** after finishing each canvas, call `get_canvas_snapshot` and LOOK at it — dead space, overlaps, cascades, items off in the distance are all visible at a glance. Fix with `move_item` / `update_item(width, height)` before moving on.
- Cards/notes AUTO-GROW to fit their text — nothing crops. Still keep them concise by choice: a card is a summary surface, and anything long or structured reads far better as a diagram, table, or gantt.
- Name every canvas clearly via `pageName`.
- Fewer, richer artefacts > many tiny cards. The "wow" is: an architecture diagram, a gantt, a kanban, and a couple of tables.
- Use `get_canvas` to check what landed; `update_item` / `move_item` / `delete_item` to refine.
- If the brief references a real codebase you have a path to, run the `map-a-codebase` skill first to auto-draw the true architecture.

## Done when
The board has, at minimum: a labelled architecture diagram, a timeline (if any dates), a build plan, and any pricing/options as tables — each on its own named canvas, and NOTHING is a cropped wall of text. Then the PRD's facts + rationale are captured in the Wiki via `add_to_wiki`, so the board is answerable in future sessions.
