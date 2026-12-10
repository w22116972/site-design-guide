# AGENTS.md — site-design-guide

Instructions for AI coding agents (Claude Code, Codex, Cursor, …) working in this repository.

## What this repo is

The **single source of truth for the UI/UX of all static learning sites**. Each site copies the token files and follows the documents:

| Consumer | Uses |
|---|---|
| [interview-prep](https://github.com/w22116972/interview-prep) | `tokens.css` (light only for now) |
| [k8s-handbook](https://github.com/w22116972/k8s-handbook) | `tokens.css` + `starlight.css` (Astro Starlight) |
| [linux-troubleshooting](https://github.com/w22116972/linux-troubleshooting) | `tokens.css` (Astro) |

There is no build, no package and no CI. Sites copy the files verbatim; they do not depend on this repo at build time.

## Files and what each one owns

| File | Owns |
|---|---|
| `DESIGN.md` | The rules: principles, colors, domain roles (§3), type, layout, components, motion, a11y, content labels. Written for people and agents. |
| `VISUALIZATION.md` | Which visualization tool for which learning goal (Mermaid / Chart.js / D3 / hand SVG), pinned library versions, per-figure requirements. |
| `tokens/tokens.css` | All CSS variables, light and dark. **The values here are canonical.** |
| `tokens/starlight.css` | Maps Starlight's `--sl-*` variables onto the tokens. |
| `tokens/viz-theme.mjs` | The same palette as JS for Mermaid / Chart.js / D3 (static maps + runtime CSS-variable helpers). |
| `preview.html` | Visual check of tokens and components; open directly in a browser. |
| `README.md` | How a site adopts the guide, the `AGENTS.md` snippet for sites, per-site migration notes. |
| `CHANGELOG.md` | Every released version. |

## Rules for changing anything

1. **Keep the copies in sync.** A color lives in several places; change all of them in the same commit:
   - `tokens.css`: the light `:root` block **and both dark blocks** (`[data-theme="dark"]` and the `prefers-color-scheme` media query hold the same values).
   - `viz-theme.mjs` `palette` (light and dark).
   - `starlight.css` if it is a gray, the accent or the background.
   - The tables in `DESIGN.md` §2–§3 that quote hex values.
2. **Contrast.** Text colors must reach 4.5:1 on the backgrounds they are used on, in both themes. Status colors used as text go through the `--*-ink` tokens. Check new pairs with a contrast calculation before committing.
3. **Material first.** Pick colors from the Google Material palette; the base is Material blue `#1A73E8`. Don't introduce colors outside it without saying why in DESIGN.md.
4. **Semantics are cross-site.** Domain roles (control blue, state purple, node green, network orange, storage yellow, external gray, failure red) mean the same thing on every site. Changing one is a breaking change for all three sites.
5. **No runtime dependencies in the tokens.** No web fonts, no CDN, no `@import` of remote files.
6. **Versioning (SemVer).** New token: minor. Changed value: minor. Renamed or removed token, or changed role meaning: major. Bump the version in the header comment of every file under `tokens/`, the title of `DESIGN.md` and `VISUALIZATION.md`, the README snippet, and add a `CHANGELOG.md` entry.
7. **Library versions** in VISUALIZATION.md are exact and must have zero `npm audit` findings when installed together; record the audit date.

## Verify before committing

- Open `preview.html` (or screenshot it with `playwright-core` + system Chrome) in **light and dark**: no unreadable text, no layout break at 375px.
- `node --input-type=module -e "import('./tokens/viz-theme.mjs').then(m => console.log(m.mermaidClassDefs('dark')))"` runs without errors.
- Re-read the DESIGN.md tables against `tokens.css` for any value you changed.

## Releasing to the sites

After a release, each site needs: copy the changed `tokens/*` files into it unchanged, update the version in that site's `AGENTS.md` UI section, run that site's own quality gates, and check light/dark screenshots. Do this only when the user asks; the sites deploy on push to `main`.

## Agent instruction files

- `AGENTS.md` (this file) is the single source of instructions for every agent; `CLAUDE.md` imports it with `@AGENTS.md` and adds only Claude Code specifics.
- When a rule changes, edit `AGENTS.md`; don't copy it into `CLAUDE.md`.
