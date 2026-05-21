# AGENTS.md — Portfolio Site Architecture

## Overview

Single-file static portfolio website. No framework, no build pipeline, no server-side logic. Everything lives in `index.html`.

## Key files

| Path | Purpose |
|------|---------|
| `index.html` | Entire site: markup, embedded CSS, embedded JS |
| `netlify.toml` | Publish directory (`.`) and security headers |
| `projects/` | Portfolio assets — images, videos, eLearning packages (not in repo by default) |
| `cv/` | CV PDF download |

## Architecture decisions

- **No framework**: The site is intentionally a single `.html` file. All CSS is in a `<style>` block; all JS is in a `<script>` block at the bottom. This keeps deployment trivially simple.
- **Static hosting**: `netlify.toml` sets `publish = "."` so the repo root is served directly.
- **Lightbox system**: Clicking a portfolio card opens a fullscreen overlay (`#lightbox`). The JS reads `data-*` attributes from the card element to determine display mode (`image`, `video`, `iframe`, `pdf`, `gallery`).
- **Filter bar**: The `.filter-btn` buttons filter cards by `data-type` attribute (`web`, `video`, `elearning`, `print`).

## Coding conventions

- CSS custom properties (variables) are defined in `:root` at the top of the `<style>` block.
- Color palette: `--purple` (#5B3FA8) is the primary brand color. Do not introduce additional brand colors without updating the palette.
- Portfolio cards are HTML comment-delimited blocks in the `#projects-grid` div. Commented-out cards (`<!-- … -->`) are placeholders awaiting real assets.
- Card `data-kind` values: `image` | `video` | `iframe` | `pdf` | `gallery`
- Badge color classes: `badge-web` | `badge-video` | `badge-elearn` | `badge-print`

## Adding portfolio items

Add a new `<div class="card" data-type="…" …>` block inside `#projects-grid`. Required `data-*` attributes: `type`, `url` (or `gallery`), `kind`, `badge`, `badge-class`, `title`, `desc`, `role`, `tools`.

## Security headers

Set in `netlify.toml`. `X-Frame-Options: SAMEORIGIN` is applied globally and also specifically to the eLearning sub-path to allow embedded Storyline/Moodle modules to iframe correctly within the lightbox.
