---
name: lay-out-a-flow
description: "Supapix: The person wants screens laid out as a FLOW — onboarding, sign-up, checkout, \"lay out these screens\", \"show the journey\", a set of captured or live screens that follow one another. One add_screenflow call draws it the way a designer would."
---
# Skill: Lay out a flow (numbered, branching, labelled — one call)

A flow is not a row of cards. It is screens on a main path, the branches off it, and the ACTION that moves the person between them, written on the arrow. `add_screenflow` draws exactly that: you describe the flow, Supapix does the layout.

## 1. Decide what each screen IS — out loud

Tell the person which you are using before you place anything:
- **Live** — `url`: the running app on this computer (`http://localhost:…`, desktop app) or a deployed copy. Its menus and forms work. A site behind a sign-in needs the person to sign in themselves; never type credentials.
- **Snapshot** — `html` (or `filePath` with the desktop app): saved markup. Frozen: dropdowns and dialogs don't respond, and the card is labelled Snapshot. Right for pinning comments and for a real customer's data (live clicks there are real writes — ask before pointing a live card at production).
- **Already on the board** — `itemId`: a copy of a card that is there now (its original stays put).
- **Not built yet** — a wireframe: `template` + `slots`, or your own `blocks`. It is a low-fi screen in the flow's viewport device (browser window, tablet, phone) that SHOWS your words, so give them: `slots: { title, subtitle, body, fields[], button, secondaryButton, items[], image, nav[] }` — the same names for every template (login, form, list, detail, confirmation, empty, dashboard, settings, paywall, custom). "Check your email" is `{ template: "confirmation", slots: { title: "Check your email", body: "We sent a link to …", button: "Open email app" } }`. For anything the templates don't fit, `blocks: [{ type: "nav" }, { type: "tabs", items: [...] }, { type: "table", columns: [...], rows: [[...]] }, …]` (add_screen lists every block). Wrong names come back in `problems[]`.

## 2. Describe the flow

- `title`: the flow's name ("Onboarding"). It is drawn above the flow and names its canvas.
- `screens[]`: `key`, `title`, the source from step 1, and a one-line `description` of what the person sees or does there. Leave `step` out — numbers are worked out from the transitions (main path 1, 2, 3…; branches 2a, 2b in their parent's column). Pass `place: "above"` for a detour that sits above its parent (a first-time path).
- `transitions[]`: `from` → `to` with a `label` that names the action ("Connect", "Select", "Create"), and a `path`:
  - `happy` — the main way through (solid);
  - `alt` — an optional route (grey dashed);
  - `error` — a failure or rejection (red dashed);
  - `approval` — waiting on someone else (amber dashed).
  Label EVERY transition. An unlabelled arrow is the failure this skill exists to prevent.

## 3. Look, then report

The answer carries the steps (with each screen's `liveness`), `problems[]`, a `warning` when screens are snapshots, and a snapshot image. LOOK at the image: the main path is one row, the branches sit under their column, and every arrow has its label. Calling again with the same `title` replaces the flow in place. Fix wording or order and call again; never hand-move the cards into a row instead.

Tell the person what you drew: how many screens, which are live and which are snapshots, and the branches.

## Done when
One canvas holds the flow: a numbered main row, its branches, a caption under every screen and a label on every arrow. The person knows which screens are live and which are snapshots.
