# Repository Guidelines

## Project Overview
This repository contains a small static tree + ornaments advent-calendar site. Treat the app files and content JSON as the source of truth for behavior, and keep planning notes aligned when implementation details change.

## Project Structure & Module Organization
- `index.html`: App shell, modal markup, and static script/style includes.
- `app.js`: Unlock flow, ornament rendering, admin mode, and content loading.
- `styles.css`: Visual styling for the tree, ornaments, modal, and responsive layout.
- `content/days.json`: Ornament dates, titles, body copy, media references, and hints.
- `content/passphrases.json`: Unlock passphrases indexed to `content/days.json`.
- `media/`: Referenced GIF/image assets.
- `Plan.txt` and `Writeup.txt`: Planning/context documents; update them when product direction changes.

## Build, Test, and Development Commands
No build tooling is configured; the site is plain HTML/CSS/JavaScript.
- `python -m http.server 8000`: serve the repo locally so `fetch()` can load JSON files.
- `node --check app.js`: verify JavaScript syntax after behavior changes.
- `git diff --check`: catch whitespace errors before committing.

## Coding Style & Naming Conventions
- Prefer clear, descriptive names aligned with the domain: `ornaments`, `unlockDate`, `days.json`.
- Use `camelCase` for JavaScript variables and functions, and keep content keys stable across JSON and DOM state.
- Keep JSON arrays aligned by index where the app expects it, especially `days.json` and `passphrases.json`.

## Testing Guidelines
No automated test suite is present. For small edits, run `node --check app.js` and `git diff --check`. For UI/content changes, serve locally and smoke-test at least the first ornament, locked ornament state, passphrase failure state, and admin toggle path.

## Commit & Pull Request Guidelines
There is no commit convention established yet. Until one is chosen:
- Use short, imperative commit messages (e.g., `Add date-based unlock logic`).
- PRs should include a concise description, linked issues (if any), and screenshots for UI changes.

## Agent-Specific Notes
- Keep `Plan.txt` in sync with any implementation decisions.
- Do not add external network calls or analytics without explicit approval.
- When adding content data, prefer a single source of truth (e.g., `content/days.json`).
