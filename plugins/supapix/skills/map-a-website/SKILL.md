---
name: map-a-website
description: "Supapix: The person wants a SITEMAP or the pages of a website on a Supapix board — \"build a sitemap from our website\", plan the pages of a new site, show a site's key pages live side by side (desktop and mobile), or audit a site's structure."
---
# Skill: Map a website (a sitemap, then the real pages)

## 1. Find the pages
Say which source you are using:
- **A live website**: read it with your own web tools. Start with `/sitemap.xml` (and `/robots.txt` for where the sitemap lives), then the main navigation and footer links. Keep one entry per page TYPE: 200 blog posts are one "/blog/:post" page, not 200 cards. Stay on the person's own domain.
- **The person's own code** (with the Supapix desktop app connected): `generate_lens { lens: "sitemap", path }` reads the routes, grouped by who can see them (public, signed-in, admin), each card naming the file that decides it. Prefer this for an app: it is grounded in the code. See `map-a-codebase`.
- **A site that doesn't exist yet**: plan it with the person; mark unbuilt pages `planned: true`.

## 2. Draw the sitemap
`add_sitemap { name, pages: [{ path, label?, parent?, planned? }], pageName: "Sitemap" }`
- `path` is the route ("/pricing/teams"); the parent is worked out from the path (the nearest page whose path starts it) unless you pass `parent`.
- `label` is the page's real name ("Team plans"); it defaults from the path.
- Keep it to the pages that matter: about 40 at most. Group the rest under their section page and say so.
For a very large site, draw the top two levels here and nest a deeper `add_tree` outline for one section.

## 3. Show the real pages (optional, when it helps)
`add_webpage { url, viewports: ["desktop", "mobile"], title, pageName: "Pages" }` places the live page, one card per viewport side by side. Do it for the 3–8 pages that matter (home, pricing, sign-up, a typical article), not every page.
- A slow page answers `{ pending: true, operationId }`: check it with `webpage_status`.
- Pages behind a sign-in show their sign-in screen. Never type credentials; the person signs in themselves.
- `refresh_webpage { itemId }` fetches a page again later and keeps the old render as a version to compare.
- Local addresses (http://localhost:…) only work in the desktop app.

## 4. Flows through the site
A path a visitor takes (sign up, checkout, onboarding) is a flow, not a sitemap: use `lay-out-a-flow` (`add_screenflow` with `url` screens).

## 5. Check and report
`get_canvas_snapshot { pageName: "Sitemap" }`: no orphan pages, labels readable, the tree not lopsided. Then tell the person how many pages you mapped, which you grouped or left out, and what looks wrong in the structure (orphans, dead ends, pages buried more than three levels deep, two pages doing one job).
