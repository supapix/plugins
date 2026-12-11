---
name: design-a-slide-deck
description: "Supapix: The user wants a presentation — a deck, slides, a pitch, a strategy or board pack, a report as slides — built, extended, restyled or fixed. Also when a deck exists and \"looks off\", or you are asked to add, reorder or redesign slides."
---
# Skill: Design a slide deck (native slides, checked by eye)

A slide in Supapix is a FRAME (1920×1080 by default) holding real text, shapes, pictures and tables. A deck is those frames in order, one after the other DOWN the canvas. You build it, you LOOK at it, you fix what you see. Never report a deck done from the tool answers alone.

## 1. Plan before you draw
1. **One message per slide.** Write each slide's headline as a full sentence that states the point ("China drives 62% of revenue", not "Revenue"). If a slide needs two headlines, it is two slides.
2. **Shape the story:** the answer first, then the 3–5 reasons, then what happens next. Long decks get a `section` slide between parts.
3. **Pick the layout per slide** from what the content IS, not for variety: a claim with reasons → `bullets`; a comparison → `two-column`; one striking figure → `big-number`; someone's words → `quote`; a picture that carries the point → `image`; numbers in rows → a table (see `design-data-slides`).
4. **Words:** at most 6 bullets, at most ~12 words each. Detail goes in speaker `notes`, not on the slide.
5. Read `get_brand` first: use the brand's colours and fonts when there are any.

## 2. Build
| Job | Call |
|---|---|
| New deck | `create_artifact { type: "deck", title, slides: [{ layout, title, … , notes }] }` — one call, the workspace brand applied |
| See what exists | `edit_deck` with no ops → slides in order (slideId, index, layout, title, notes), the layouts, and loose frames |
| Add / duplicate / move / reorder / delete a slide | `edit_deck { ops: [{ op: "add", layout, …, after: slideId }] }` — atomic, the deck is re-numbered and re-laid out |
| Frames made with `add_frame` → slides | `edit_deck { ops: [{ op: "adopt", frameIds }] }` |
| Put a deck back in one column | `edit_deck { ops: [{ op: "arrange", as: "column" }] }` |
| Change what is ON a slide | `update_item`, `apply_changes`, `add_text`, `add_shape`, `add_image`, `add_table` with explicit x / y inside the slide's frame |
| Emphasis inside one text box | `add_text` / `update_item` with `markdown: true` (`**bold**`, `*italic*`, `- ` bullets, `1. ` numbers) or `runs` |

Slides layouts take: cover (title, subtitle?, kicker?, image?) · section (title, kicker?, subtitle?) · bullets (title, bullets[], image?) · two-column (title, left {heading, body}, right {heading, body}) · big-number (number, caption) · quote (quote, attribution?) · image (image, title?, subtitle?) · closing (title, subtitle?, cta?).

## 3. Design rules for a 1920×1080 slide
- **Margins:** keep everything at least 134 px (7%) from every edge. Nothing touches the edge unless it bleeds off it on purpose.
- **Type scale — use these sizes and no others on one deck:** cover title 96–120 · slide title 56–64 · body / bullets 28–36 · labels and captions 22–24 · foot 20. Nothing under 20. Two font families at most (one heading, one body).
- **Left edges line up.** The title, the body and the foot share one left edge (x = 134). Columns share top edges. If two things nearly line up, make them line up exactly.
- **Space:** related things 16–24 px apart, groups 48–64 px apart, title to body 48–72 px. Leave at least a third of the slide empty.
- **Colour:** a base (the background and ink) plus ONE accent. The accent marks the single thing to look at. Text needs 4.5:1 contrast against what is really behind it (3:1 for type 36 px and up).
- **Pictures:** fill a clear region (half the slide, or full-bleed with text on a solid block), never a small floating thumbnail. Text never sits on a busy part of a picture.
- **Same thing, same place:** titles, page numbers and logos sit at identical x / y on every slide.

## 4. Look, check, fix — every slide
```
render_frame { frameId: slideId }        → the real picture: read it as the audience would
audit_frame  { frameId: slideId }        → findings: text-overflow, outside-frame, overlap, misaligned, margin, contrast, typography
apply each finding's `suggest` (it is a ready tool call), then render_frame again
audit_frame  { pageName }                → the whole deck in one call before you hand over
```
Stop when the audit has no errors AND the picture reads well. The audit cannot see taste: after it passes, check the picture yourself for a weak headline, a crowded slide, a last line of one word, a slide that looks unlike its neighbours. Follow `review-a-design` for the critique.

## 5. Hand over
`deliver_artifact` → PPTX + PDF + PNG + the editable link. Say plainly what you checked (which slides you rendered, the audit result) and anything you could not fix.

## Never
- Never put a deck in `add_webpage` / HTML, cards or stickies: those are not slides.
- Never shrink text to make it fit: cut words, or split the slide.
- Never claim a slide looks right without a `render_frame` of it in this session.
