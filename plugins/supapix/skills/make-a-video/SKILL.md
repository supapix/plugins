---
name: make-a-video
description: "Supapix: The person wants a VIDEO made or edited in Supapix — cut clips together, trim, add transitions, titles, music or captions, remove silences and filler words, cut a talk to 60 seconds, make a vertical 9:16 version, film a product clip of their app, put a screen recording on a device, or export an MP4. For animated titles and motion graphics use direct-a-motion-piece."
---
# Skill: Make a video (clips on the canvas, cut like an editor)

In Supapix a video edit is a SCENE: clips on the canvas joined in order by sequence links, with transitions on the joins. You build it with typed calls and watch the stills, never by guessing.

## 1. Get the clips on the board
- From the web: `add_media { type: "video", src: "https://….mp4" }`. Free stock footage: `add_stock_video { query }`.
- From the person's computer: with the desktop app connected, `add_media { filePath }` (≤ 25 MB) or `import_file`; over the internet connection, ask them to drag the files into Supapix.
- AI footage (paid, asks first, only when they want generated footage): `generate_video { prompt }` or `{ sourceItemId }` to animate a picture; `media_job_status { taskId }` until it lands.
Watch before you cut: `extract_video_frame { itemId, sheet: true }` gives a contact sheet; `transcribe_video { itemId }` (paid, about $0.006 a minute, asks first, stored for reuse) gives the words with times.

## 2. Cut
- Clips already on the board: `edit_sequence { ops: [{ op: "connect", from, to }] }` joins them into a scene in order.
- A new edit from URLs in one call: `build_sequence { title, clips: [{ src, sourceDuration, inSec?, outSec? }], transitions? }`.
- Then `edit_sequence` ops: `trim`, `split { id, at }`, `reorder { order }`, `set_transition { to, type: dissolve | dip | wipe | slide, duration }`, `remove`, `stage { groupId, stage: "9:16" }`, `set_audio { id, muted }`, upper tracks with `add_track` and `move_clip` (picture-in-picture).
- `export_sequence` reads the whole scene back (clips in cut order, timings, transitions).

## 3. Talking-head clean-up (from the transcript)
- `remove_silences { itemId, fillers: true }`: cuts pauses and "um"s. It lists `possibleFillers` it is unsure of: let the person decide, then pass the ones to cut as `alsoCut`.
- `cut_to_length { itemId, seconds: 60, instructions? }`: keeps the sentences that tell the story (paid, asks first). `apply: false` shows the plan without cutting.
- `caption_video { itemId, style: "clean" | "boldBox" | "karaoke" | "lowerThird" }`: captions from the transcript, plus SRT and VTT text.
- `ask_video { itemId, at, question }`: what is on screen or said at a moment (paid).

## 4. Titles, music, vertical cuts
- Words, arrows, shapes or a logo over a clip: `edit_item_layers { itemId, ops }` (drawn into the export).
- A title card between clips: a `still` clip in `build_sequence` (`{ kind: "still", text, clipDuration }`), or a motion title from `direct-a-motion-piece`.
- Music or voice-over: `add_media { type: "audio", src, onItem: <clip or scene video>, role: "music" | "vo" }`; music ducks under the voice.
- A 9:16, 1:1 or 4:5 version: `reframe_video { groupId, aspect: "9:16", follow: "subject" }` (subject-follow is paid; `"center"` is free). The original stays.
- A gap that needs B-roll: `fill_gap { afterItemId, prompt }` (paid).

## 5. A product clip of the person's app
- **Their app, filmed** (desktop app, with the board's Live App running): `record_app_video { scene: { name, steps: [{ do: "goto", path: "/" }, { do: "click", target: { text: "Sign up" } }, { do: "type", text }] }, frame: "16:9" }`. Run it once with `dryRun: true` to check every target is found; a `storyboard` makes a whole video with a title card and an end card. It answers a `jobId`: call again until done.
- **A screen recording they already have**: put it on the board, then `stage_video { itemId, frame, entrance: "tiltReveal" }` sets it on a tilted device with a shadow and an entrance.

## 6. Look, then export
1. `extract_video_frame { itemId, seconds: [0, 2, 5, …] }` at the cuts and titles: are captions readable, is anything black or frozen?
2. Export: one clip with its whole look → `export_clip { itemId }` (MP4, no AI cost); a cut scene → `render_sequence { groupId }` (paid render, asks first; a long one answers a `jobId` for `media_job_status`).
3. Tell the person the length, size and what you cut, with the file link.
