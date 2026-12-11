---
name: brand-and-design-system
description: "Supapix: The person wants Supapix to know their BRAND or build a DESIGN SYSTEM — \"use our brand from our website\", set colours, fonts and logos, save a template, set up colour and type styles, light and dark mode variables, or make reusable components (a button with variants) and place instances."
---
# Skill: Brand and design system (teach it once, use it everywhere)

The workspace brand (colours, fonts, logos, templates, rules) styles every deck, post and poster Supapix makes. The design library (styles, variables with modes, components) keeps designs consistent and lets one change repaint everything linked to it.

## 1. Read what exists first
`get_brand` (colours, fonts, logos with roles, templates, rules) and `get_library` (styles, variable collections and modes, components). Never overwrite what the person set without asking.

## 2. Set up the brand
- **From their website**: `read_brand_from_url { url }` makes a DRAFT (nothing saved). Show the person the colours, fonts and logos it found; then `apply_brand_draft { draftId, selection? }` adds only what they keep.
- **By hand**: `set_brand { brand: { colors: [{ name, value }], fonts: [{ name, role }], rules: [...] } }` merges over what is saved; the answer carries the old values so you can put them back.
- **From the canvas**: `add_to_brand { role, itemId | value | src | svg }`: a colour (role "colour"), a font ("font" with fontRole display or body), a logo ("main-logo", "logo-mark" …) or an asset, or a frame as an editable template ("template").
- Using it: colours by name anywhere a colour is taken (`fill: "brand.signal"`), `add_image { brandLogo: "main-logo" }`, `place_brand_template { template }`.
Limits: 24 colours, 8 fonts, files up to 10 MB; the board must be in a workspace (not Drafts).

## 3. Tokens: styles and variables
`edit_library { ops }`, one batch:
- colour style: `{ op: "style.upsert", style: { name: "Brand/Primary", color: "#5762ff" } }`;
- text style: `{ op: "style.upsert", style: { name: "Type/H1", type: "text", fontFamily, fontSize, fontWeight, lineHeight } }`;
- light and dark: `{ op: "collection.upsert", collection: { name: "Theme", modes: ["Light", "Dark"] } }`, then `variable.upsert` with a value per mode (`{ alias: "color/ink" }` to point at another variable).
Then LINK items so they follow: `bind_library { itemIds, style }` or `{ itemIds, variable, field }`. `set_variable_mode { collection: "Theme", mode: "Dark", frameId }` shows a frame in dark mode. Deleting is `delete_from_library` (linked items keep their look).

## 4. Components
1. Build the part once (a frame with its shapes and text), then `create_component { itemIds, name: "Buttons/Primary" }`.
2. Variants: make each state a component, then `create_component_set { name, variants: { "Buttons/Primary": { State: "Default" }, "Buttons/Hover": { State: "Hover" } } }`.
3. Place copies: `add_instance { component, x, y, variant?, overrides: { text: { content: "Buy now" } } }`.
4. Change copies without detaching: `set_instance_overrides`, `set_variant`, `swap_instance`, `reset_overrides`; `detach_instance` only when the person wants it standalone.
5. After editing the main component's layers, `sync_instances` updates every copy and keeps their overrides.

## 5. Check
`render_frame` a frame that uses the styles in each mode; `audit_frame` flags too many fonts or near-duplicate sizes. Tell the person what you saved to the brand and the library, by name.
