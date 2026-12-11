---
name: launch-plan
description: "Supapix: The person wants a project plan, roadmap, launch schedule or timeline on a Supapix board — anything with phases, milestones and dates (a Gantt chart), with the work board and risks that go with it."
---
# Skill: Launch Plan

Produce a plan a manager can read at a glance: a timeline they can see, a work board they can track, and the risks called out.

## Sequence (build live, one canvas at a time)

1. **House it.** `create_board` (or use the active one if the user already has a project board).

2. **Timeline** (canvas: "Timeline") — `add_gantt_chart`, one bar per phase/milestone with real start + duration. If the user gave concrete dates, pass them as ISO `startDate`/`endDate`; otherwise use day-offset `start`/`duration`. Colour bars by workstream (`color`), show progress with `percent`, and link a task to the ones that must finish first with `dependsOn` (task names). Set `viewMode` to match the horizon (week for a quarter, month for a year).

3. **Milestones** (same or "Milestones" canvas) — the hard dates (launch day, cap triggers, go/no-go) as a FEW `add_note`s or a small `add_table` (Milestone | Date | Owner | Status).

4. **Work board** (canvas: "Build Plan") — `add_kanban` with columns by phase or by status. Cards = the actual deliverables, one short title each (set priority). Follow `make-a-task-board` for the details.

5. **Risks & dependencies** (canvas: "Risks") — the things that could slip → a FEW `add_card`s (`severity` and an `icon` on each) or a table (Risk | Impact | Mitigation). One line each.

## Rules
- The gantt is the hero — make it accurate and readable before anything else.
- Dates matter: if the brief has real dates, use them; don't invent a generic 1-2-3.
- Keep cards/notes to a line; put anything structured in a table.

## Check, then done
`get_canvas_snapshot` each canvas and LOOK: bar labels readable, nothing overlapping, the dates you were given. Optionally `add_crosslink` each gantt task to the part of the product it concerns.

Done when there's a real gantt, a trackable kanban, the key milestone dates, and the top risks — each on a named canvas.
