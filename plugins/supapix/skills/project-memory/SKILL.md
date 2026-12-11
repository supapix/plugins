---
name: project-memory
description: "Supapix: Use when starting or resuming work on an ongoing project in Supapix, answering \"what do we know about X / why did we decide Y\", recording a decision so the next session knows it, planning or logging work in the AGENT QUEUE (park, resume, hand off a thread), or working through the comments the person left for the AI on a board."
---
# Skill: Project memory and the Agent Queue

Supapix is the project's memory between sessions. Read it before you re-derive anything; write to it before you stop. A finding that lives only in chat is lost.

## 1. Start of a session (about 5k tokens, instead of re-reading files)
1. `get_workspace_digest { detail: "brief" }`: every board's purpose and the headline facts.
2. `get_worklines { basePath }`: where work stopped and WHY. Read `leftOnTable` (parked and blocked threads, each with its reason and exact next step). The first time for a repo it answers `pending` (about 5 minutes): carry on and ask again.
3. `get_timeline`: what people and agents did on this board lately.
Then say in two or three lines where things stand before you start.

## 2. Answer questions from what is known
| Question | Tool |
|---|---|
| a specific fact ("what's our pricing?") | `ask_workspace { question }` |
| how something works, on a token budget | `retrieve { query, tokenBudget }` |
| one thing and everything around it | `get_project_context { focus, depth }`, or `search_graph { q }` then `get_entity { id }` |
| one name across code, maps, wiki and to-dos | `resolve_entity { name }` |
| does this canvas contradict the rest? | `detect_drift { pageName }` |
Quote what the tools return; say when a fact is marked inferred or conflicting.

## 3. Record what you learn or decide
- A decision, intent, reason or risk: `add_intent { kind: "decision" | "intent" | "why" | "risk", text, source }`. One sentence with the reason ("We use X because Y").
- A document's facts and reasoning (a PRD, notes, a URL): `add_to_wiki { title, text }` or `{ url }`. Pass the source itself, not your summary. Safe to repeat: it updates, it doesn't duplicate.
- An option the person is weighing: `create_idea { title, note }`; when it is settled, `mark_actioned { id, summary, decision, futureOptions }`.
- A hint for the next agent tied to a file or function (desktop app, the repo on this computer): `annotate { repo, anchor, text, kind }`.

## 4. The Agent Queue (call it that with the person; the tools say "workline")
Each thread of work is keyed by `basePath`: the repo's absolute path on this computer (desktop app), or `github:owner/repo` for a GitHub repo.
- Future work: `plan_workline { basePath, intent, nextStep }`; one per slice of a plan.
- Progress, issues and loose ends while you work: `add_finding { basePath, thread, text, detail? }`. Never a canvas of "Round 3" notes.
- Stopping or switching mid-thread: `park_workline { basePath, thread, reason, nextStep }`. Always, before you switch.
- Picking it up: `resume_workline { basePath, thread }` returns the Resume Pack; `handoff: true` queues it for another agent.
- Finished: `complete_workline { basePath, thread, note }`. Withdrawn plans: `unplan_workline`.
- A serious bug: `plan_workline` with the issue as the intent, then one `add_finding` per step of the fix.
- `add_worklines` draws the queue as a diagram on a canvas when the person wants to see it.

## 5. Comments the person left for you
1. `work_queue`: their open comments assigned to an AI, oldest first, each with the item it is pinned to (and its source file on code maps). Calling it claims the board so two agents don't clash; if it answers `busy`, wait.
2. Do each one, then `resolve_comment { commentId }`. If you need an answer, `reply_comment { commentId, body }`: it stays open.
3. `release_queue` when you finish or pause.
`list_comments` reads every comment without claiming anything; `add_comment` leaves a note for the person on an item.

## 6. Before you stop
Close the loop: move the task cards, `add_intent` or `add_to_wiki` what was decided, `park_workline` or `complete_workline` the thread, and `update_item` anything on the board your work made out of date.
