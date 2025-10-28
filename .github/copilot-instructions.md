<!--
This file gives concise, repository-specific guidance for AI coding assistants (Copilot-style)
Target length: ~20-50 lines. Keep edits conservative and reference actual files.
-->

# Copilot instructions for "my first web page"

- Project type: single-page static website. Primary file: `index.html` at repo root.
- No build system, package manager, or tests are present. Changes should keep the site runnable by opening `index.html` in a browser.

## Big picture
- Simple static bio / contact page. The HTML contains content, inline references to images, and a basic contact form (no backend). Aim to preserve the single-file, zero-build approach unless the user asks to modernize.

## Files and patterns to reference
- `index.html` — the canonical source of truth. Edit this for content, markup, and structure.
- `assests/` — note the directory name is spelled `assests` (not `assets`). Use this exact folder name when updating or referencing images.
- Example image reference: `<img src="assests/my picture.jfif" ...>` — filenames may contain spaces and uncommon extensions (`.jfif`). When changing filenames, update all references in `index.html`.

## Guidance for suggested edits
- Keep changes minimal and local: prefer modifying `index.html` and files under `assests/` only.
- Do NOT introduce a build tool, bundler, or new dependency without explicit user approval. This repo is intentionally simple.
- If adding images, avoid spaces in filenames and update `index.html` to match; but do not rename existing files without confirming with the user.
- For the contact form: it currently has no `action`. When asked to wire it to a backend, propose options (static form service, simple server endpoint) and present a migration plan.

## Example actionable edits (safe defaults)
- Fix minor HTML issues (semantic tags, accessibility attributes) but keep structure intact.
- Replace broken or missing image references with placeholders only after checking `assests/` contents.

## What *not* to do
- Don’t scaffold a new framework (React/Vite/etc.) or add node modules unless requested.
- Don’t assume a backend exists; the form is static. Ask before adding server-side code.

## Quick checks before committing
1. Open `index.html` in a browser to verify visuals and links.
2. Confirm all `assests/*` references resolve (watch for spaces and the `assests` folder name).
3. If adding files, ensure names are cross-platform friendly (no leading/trailing spaces; prefer dashes/underscores).

## When to ask the user
- If you plan to rename `assests/` to `assets/` (breaking change) or to add any build/test tooling.
- If images referenced in `index.html` are missing and you propose replacing them.

If any section is unclear or you want a different level of change (site redesign, tests, or CI), tell me and I will update this file.
