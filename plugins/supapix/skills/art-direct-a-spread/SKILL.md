---
name: art-direct-a-spread
description: "Supapix: The user wants something DESIGNED — a brand book, identity system, poster, landing-page hero, campaign visual, logo/mark, presentation spread, or says \"make it look good / premium / like a real brand\". Anything where composition, type and colour ARE the deliverable."
---
# Skill: Art-direct a spread (natively — never HTML tiles)

Supapix has real design primitives. Compose with them so the result is editable on the canvas (every anchor, fill, type setting and layer stays live). Do NOT fall back to `add_webpage`/HTML renders — they look polished but are dead pixels.

## The grammar

| Need | Tool | Notes |
|---|---|---|
| Artboard / page | `add_frame` | presetId (`a4-portrait`, `slide-16-9`, `ig-post-square`, …) or width/height; `fill` or `gradient {from,to,angle}`; `clipContent:true` |
| Colour field, block, badge, background | `add_shape` | `z:'back'` for a full-bleed field; `fill`/`gradient`, `borderRadius`, `opacity`, `blendMode`, optional centred `text` |
| Headline / display type | `add_text` | `style:'display'` (96px) or `fontSize`; `fontFamily` (any Google Font — Space Grotesk, Inter Tight, Instrument Serif, Bricolage Grotesque…); `fontWeight` 100–900; `letterSpacing` (−4 for tight display); `lineHeight` 0.9; `textTransform:'uppercase'`; `color`; `width`/`height` |
| Body / caption | `add_text` | `style:'body'` / `'caption'`; `letterSpacing` 2 + uppercase for eyebrows |
| Logo, mark, icon, custom form | `add_vector` | `subpaths[{points:[{x,y,hIn?,hOut?}],closed}]`; several subpaths cut holes (ring = outer + inner circle); `fill`/`gradient`, `stroke:'none'` for fill-only |
| Photo / texture | `add_image` | `maskShape` circle/ellipse/rounded/pill/diamond/hexagon/triangle; `opacity`; `blendMode` multiply/screen/overlay; auto-chromeless |
| Check the result | `render_frame {frameId}` | The REAL render of the spread, returned as a picture: LOOK, then fix with `move_item` / `update_item` / `apply_changes` and render again (`get_canvas_snapshot` = the whole-canvas wireframe) |

## Rules that make it read as design
1. **Everything inside ONE frame** per spread; `x/y` are exact canvas coordinates — put the colour field at the frame's own x/y and size, put type ON it. Overlap is intentional.
2. **Two type sizes max per spread**: one display (≥ 72px, tight tracking, leading 0.9–1.0) and one small (12–16px, tracked-out uppercase eyebrow or plain body). Big confidence, microscopic precision.
3. **Restrained palette**: a base (black/warm white/graphite) + ONE signal colour. Use the signal as a full-bleed field or a single object, not as accents everywhere.
4. **Asymmetry over grids**: a 60/40 split, type anchored to a margin, one element breaking the field edge.
5. **Never decorate when you can demonstrate**: the product's own UI language (status chips `SEARCHING… / FOUND. / FIXED ✓`), the mark itself, a before/after — as shapes and text, not illustration.
6. **No card chrome**: never use `add_card` / `add_sticky` / `add_node` for design surfaces — those are workspace artefacts with titles and borders.

## Worked example (one spread, 1600×900)
```
add_frame  {name:"Spread 01", x:100,y:100,width:1600,height:900, gradient:{from:"#0b0b0f",to:"#1a1533",angle:160}}
add_shape  {shapeType:"rectangle", x:1060,y:100,width:640,height:900, fill:"#c8ff3d", stroke:"none"}
add_text   {body:"Make complexity visible.", style:"display", x:160,y:200,width:860,height:330, fontSize:112, fontFamily:"Space Grotesk", fontWeight:700, letterSpacing:-4, lineHeight:0.9, textTransform:"uppercase", color:"#ffffff"}
add_text   {body:"One canvas. Every discipline.", x:160,y:640,width:700,height:44, fontSize:30, fontFamily:"Space Grotesk", fontWeight:500, color:"#c8ff3d"}
add_text   {body:"BRAND BOOK · 01 · POSITIONING", style:"caption", x:160,y:920,width:600, fontSize:12, letterSpacing:2, textTransform:"uppercase", color:"rgba(255,255,255,0.55)"}
add_vector {name:"Lens mark", subpaths:[circle(150), circle(105), circle(40)], x:1220,y:330,width:320,height:320, fill:"#0b0b0f", stroke:"none"}
add_image  {src:"…", x:1420,y:140,width:220,height:220, maskShape:"circle", blendMode:"multiply"}
render_frame {frameId} → judge → adjust → render_frame again
```
A brand book = one canvas per section (cover, positioning, identity, type, colour, voice, applications), each built this way. Name canvases like chapters.

## Start fast, then art-direct
- Read `get_brand` first and use its colours (`fill: "brand.<name>"`) and fonts; `add_image { brandLogo: "main-logo" }` places the logo.
- For social posts, a poster or a brand book, `create_artifact { type: "social" | "poster" | "brand_book", … }` gives editable frames in the brand in one call; then art-direct them with the grammar above.
- Same design, other sizes (the story version of a post, A4 from a slide): `adapt_frame { frameId, presetId }` reflows it; pin footers and logos first with `update_item { id, constraints }`.
- Before you say it is done, follow `review-a-design`.
