# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A single self-contained static web page: the **Ethos SOP** — a Standard Operating Procedure
site for UpShift Collective's "Ethos" career-asset product (one discovery interview → six
deployed deliverables). The entire application is `index.html`. There is no build system,
package manager, dependencies, tests, or linting.

## Running it

Open `index.html` directly in a browser, or serve the directory statically (e.g.
`python3 -m http.server`). There is nothing to build or compile.

## Architecture

`index.html` has three parts:

- **Inline CSS** (`<style>`, ~lines 7–239) — all styling, driven by CSS custom properties
  in `:root` (brand palette, fonts, sidebar/topbar dimensions).
- **HTML shell** (~lines 240–267) — `#sidebar`, `#topbar`, and `#main` are empty containers;
  their contents are generated at runtime by JavaScript.
- **JavaScript** (`<script>`, ~lines 268–885) — a data model plus a render engine.

### Content is data, not markup

All page content lives in the **`SOP.sections` array** (the "DATA MODEL" block, starting
~line 272). To add, edit, reorder, or remove content, **edit this array** — do not hand-write
DOM. Each section object has this shape:

- `id` — used for the section's DOM id (`sec-<id>`).
- `nav` — label shown in the sidebar and topbar title.
- `navSection` — optional group heading in the sidebar (e.g. `THE SYSTEM`, `PIPELINE`,
  `SITE BUILD`, `REFERENCE`). A section inherits the previous group until a new one is set.
- `step` — badge text (a number or `★`).
- `title` / `subtitle` — heading content.
- `isHero` — if true, renders the gradient hero banner instead of the standard step header.
- `meta` — optional array of `{l, v}` tag pairs. A tag with `l === "Skill"` gets sage styling.
- `content` — an HTML string injected verbatim into the section body.

### Render engine

`buildSidebar()` and `buildSections()` iterate `SOP.sections` to generate the nav and section
DOM, then run once at the bottom of the script (`INIT`). Navigation is single-page: exactly one
`.nav-item` and one `.section` carry the `active` class at a time, swapped by `goTo(idx)`.
Arrow Up/Down keys also navigate between sections.

### Interactivity

`content` HTML strings reference global helper functions via inline `onclick`:
`toggleCollapse` (expandable panels), `toggleCheck` (checklist boxes), and `toggleSidebar`.
The topbar buttons call `expandAll`, `collapseAll`, and `resetChecks`. When adding interactive
elements inside a section's `content`, reuse these existing handlers and their CSS classes
(`collapse-group`/`collapse-trigger`/`collapse-body`, `checklist`/`check-box`, `card`, etc.)
rather than introducing new patterns.

## Deployment

`.github/workflows/deploy-pages.yml` publishes the repo root to GitHub Pages. Note the trigger:
it runs **only on push to branch `claude/build-ethos-sop-site-FUCjp`** (or via manual
`workflow_dispatch`). Pushing changes to other branches will not deploy.
