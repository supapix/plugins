---
name: direct-a-motion-piece
description: "Supapix: The user wants MOTION — animate something, a launch teaser, title card, logo reveal, intro/outro, kinetic type, explainer, product-demo video, social video, loop, GIF. Native Animation Stage scenes first (add_animation); AI pixel video (Kling) only when they explicitly want footage."
---
# Skill: Direct a motion piece (native, numbers not adjectives, render-look-fix)

Supapix's Animation Stage is a deterministic f(t) renderer: every frame is a pure function of time, and the preview, stills and export are the SAME pixels. You author the scene as data (`add_animation` / `edit_animation`), then you LOOK at frames (`render_motion_frames`) before you show anyone. Two to four review rounds is normal.

## 1. Fill the brief (ask for what's missing, fill the rest from the brand)

Write the brief in this anatomy and pass it as `brief` to `add_animation` (it becomes the first receipt beside the video):

| Line | What it fixes | Example |
|---|---|---|
| GOAL | what the viewer must know / feel after it | "Supapix is a canvas your agents draw on" |
| TIME | duration, fps, size, loop? | "6 s, 30 fps, 1920×1080 (16:9), no loop" |
| LOOK | palette, type, background — from `get_brand` | "bg #0b0b0f, accent #7c3aed, Inter 800 headline" |
| MOTION | easing + durations as TOKENS | "hero ease-out-expo 750 ms; moves ease-in-out-quart 400 ms; exits ease-in-expo 240 ms; settles spring-soft ζ 0.8" |
| SHOTS | beats with frame numbers | "f 0–24 mark assembles · f 24–60 wordmark words, 90 ms stagger · f 60–150 hold · f 150–180 out" |
| BANNED | the defaults you will not ship | the ban list below |
| QA | how you'll check it | "stills f 0/24/48/72/96, contact sheet every 15, lint_motion clean" |

`get_brand` first: LOOK pulls its colours and fonts. A brand font that isn't on the export server is reported (not swapped silently) — say so if it happens.

## 2. Ban list (never ship these defaults)

- purple/blue gradient backgrounds, glow, bloom, lens flares, decorative particles
- everything fading in at once; fade-and-slide-up on every element
- centred-everything; text moving while it is being read
- linear easing on moves (linear is ONLY for constant-speed loops, counters, progress)
- the legacy cartoon `spring` on UI; more than one hero per shot
- holds shorter than 0.3 s per word + 0.5 s

## 3. Feeling → numbers (use Supapix's motion tokens)

| They say | You write |
|---|---|
| "make it pop" | scale 1 → 1.08 → 1 over 6 frames, `ease-out-back`, then `spring-soft` settle |
| "premium / calm" | `ease-out-quint`, duration token `hero` (750 ms), travel ≤ 8% of the frame, no overshoot |
| "snappy" | duration token `short`/`move` (200–400 ms), `ease-out-expo`, exits `exit` (240 ms) `ease-in-expo` |
| "bouncy / playful" | `spring-bouncy` (ζ 0.5) on ONE accent only; everything else `spring-soft` |
| "physical / weighty" | `spring-critical` (ζ 1), anticipation: 2–4 frames of 3–5% counter-move before the move |
| "energetic" | cuts on beats (beatGrid bpm), 3–6 frame staggers, secondary moves 50–70% of the hero's travel |
| "elegant type" | `split: { mode: "words", stagger: "word" }` (90 ms) on the text layer, or `mode: "letters"` with stagger `letter` (1 frame); `ease-out-quint`, rise 24 px; each word or letter plays the layer's own entrance |
| "readable" | hold ≥ 0.3 s/word + 0.5 s, contrast ≥ 4.5:1 on every frame, nothing moves while read |

Rules of thumb: one hero per shot; secondary moves start 100–200 ms (3–6 frames at 30 fps) after the hero with 50–70% of its travel; exits are 40–50% shorter than entrances and ease IN; land a visual one frame before its sound.

## 4. Build

1. `add_animation` with `brief`, `stage`, `layers`, `camera` (or `template` + layers). Units: stage px, x/y = box CENTRE, times in STAGE seconds; frame f = t·fps. The full schema is in the tool's description.
2. Fix things with `edit_animation` typed ops (`set_keys {layerId, prop, keys}`, `set_preset`, `update_layer`, …). Errors name the field path; nothing is written on an error.
3. Code-only motion (3D, generative, physics): `add_code_motion` with `window.renderAt(t)`, checked with `render_code_motion`. It runs sandboxed: inline everything.

## 5. Render → look → fix (MANDATORY before you show anything)

1. `render_motion_frames({itemId, frames:[0, 24, 48, 72, 96], contactSheet:{every: frames/12}})`. Frame 0 is the first exported frame.
2. LOOK. Write notes BY FRAME NUMBER: "f 84 — logo overshoots the baseline by ~12 px", "f 30–36 — three things start at once".
3. `lint_motion({itemId})`: fix every error (holds, contrast, flashes) and judge the warnings. Text over images/video is "unverified": check those stills yourself.
4. Fix 1–2 notes per round with `edit_animation` (pass `note` + `frames` so the round is logged), re-render the SAME frames, and use `diff:[a, b]` to prove the fix held (changedPct, bbox).
5. `log_motion_receipt` for each round's notes (`kind:"notes"`, `frames:[{frame, note}]`). The receipt card next to the video is the record you post with it.
6. Only then: `render_video({itemId, format:"mp4"})` and check the read-back (duration within one frame, size, fps). Use `gif` for X/Article GIFs.

## 6. When motion breaks (fixes table)

| Symptom | Cause | Fix |
|---|---|---|
| flicker between frames | two layers swap z-order or a key lands between frames | keep keys on whole frames (t = f/fps); `reorder` once |
| wrong / fallback font in stills | font not available to the renderer | use the brand font the server reports as resolved; say so if it isn't |
| loop hiccup at the seam | last frame equals first frame (duplicate) or easing not matched | end keys at duration − 1 frame; same easing out as in |
| jank / uneven speed | linear moves, keys too close, mixed easings | `ease-in-out-quart` for A→B, one curve per move, ≥ 6 frames per move |
| banding in gradients/GIF | GIF palette | export mp4, or simplify gradients for GIF |
| "did my fix hold?" | — | `render_motion_frames diff:[f-1, f+1]` around the note's frame |
| text hard to read | contrast or hold | `lint_motion`; darken under it / give it a background; extend the hold |
| grey box where an image should be | the image layer failed to load (stills `warnings`) | fix the src (https: or data:), re-render |

## 7. Routing (in-app and agents)

- Motion graphics → native (`add_animation`, then `edit_animation`; the same commands in the app). Editable, deterministic, exports MP4/GIF/WebM.
- Motion they already have: a Lottie or After Effects export → `import_lottie { url | json | fileItemId }` (editable, layers keep their names). A video whose motion they want as a starting point → `extract_frames`, `read_motion`, then `rebuild_motion` (a reference, not a copy; `refine_motion` is a paid AI pass).
- Kling / AI video only for FOOTAGE the person explicitly asked for: realistic, photoreal, live action, b-roll, drone shot, "AI video", or a real-world scene of people/animals/places moving (`generate_video`, paid, asks first).
- Cutting clips together, captions and product clips of their app: `make-a-video`.
