---
name: make-a-task-board
description: "Supapix: The person wants their work TRACKED on a Supapix board — \"make a kanban board from my notes\", a to-do list, a sprint board, action items from a meeting, a backlog — or wants cards moved, added, re-prioritised or ticked off on a board that exists."
---
# Skill: Make a task board (from notes to cards people can move)

Turn a pile of notes into tasks a person can drag. One clear task per card, never a paragraph.

## 1. Pull the tasks out
Read the notes and write each action as a short verb-first title ("Book the venue", not "Venue"). Keep the detail for the card's description. Note:
- **status**: what is done, in progress, waiting, or not started;
- **priority**: high / medium / low, only when the notes say so;
- **blocked by**: tasks that must finish first;
- **subtasks**: steps that belong under one bigger task;
- **owner** and **due date** when the notes name them.
Don't invent tasks, owners or dates. Show the person the list if the notes are ambiguous.

## 2. Pick the board
| The work is | Use |
|---|---|
| a simple flow of cards through stages | `add_kanban { title, columns: [{ title, cards: [{ title, description?, priority?, dependsOn?, parent? }] }] }` |
| tasks with owners, dates, effort, several fields | `add_taskboard { name, fields?, rows, viewMode }`: a table the person can switch to kanban |
| a quick personal checklist | `create_todo { todos: [{ title, detail? }] }` (one call for all of them) |
| dated phases and milestones | a timeline instead: use `launch-plan` |

Columns are statuses: To Do / In Progress / Done by default; add Blocked or Review only when the work needs them. `dependsOn` lists the titles of the cards that block a card; `parent` makes a card a subtask. A task board's default fields are Task Name, Status, Priority, Assignee, Effort and Notes; rows are objects keyed by field name.

Put it on its own canvas (`pageName: "Build Plan"` or similar) and say where it is.

## 3. Keep it current
Change a board that exists with `edit_kanban { id, ops }`, never by rebuilding it (card ids and history are kept):
- `{ op: "move_card", card, to }` when work moves on ("mark the copy as done");
- `{ op: "add_card", column, title }`, `{ op: "set_card", card, fields: { priority, dueDate, owners, description } }`, `{ op: "remove_card", card }`;
- `{ op: "add_subtask", parent, title }`, and the column ops `add_column`, `rename_column`, `move_column`, `remove_column` (with `moveCardsTo`);
- task boards also take `{ op: "add_field", name, type }`, `rename_field` and `remove_field`.
Cards and columns go by id or exact title: `get_canvas` lists them. To-do cards: `list_todos`, `complete_todo { id }`.

## 4. Check
`get_canvas_snapshot` and look: every card readable, nothing in the wrong column, no duplicate cards. Then tell the person how many tasks went in, per column, and anything you left out and why.

## Tips
- From meeting notes, UPDATE the existing board (move and add cards); don't make a new board per meeting.
- Link a to-do to the part of the product it touches with `entities` on `create_todo`; `work_on { entity }` then answers "what is in flight on X?".
- A board of progress notes ("Round 3 — fixed…") is a log, not a task board: use the Agent Queue (`project-memory`).
