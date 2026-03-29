# DOUFU.MD

## Project Identity
- Entry: index.html
- Created At: 2026-03-28T21:21:12.106Z

## Architecture
- Runtime: Static web app (html/css/js) served via localhost HTTP server in WKWebView.
- Directory layout: `App/` (code + git) | `AppData/` (user data) | `preview.jpg`
- All code lives in `App/`. This file and all editable files are inside `App/`.
- Default device target: iPhone portrait.
- Key constraints are defined in AGENTS.md.
- fetch() is CORS-free (proxied through host app).
- localStorage and IndexedDB are natively persisted. IndexedDB: no transaction isolation, snapshot cursors.

## Core Files
- index.html: App shell and semantic structure.
- style.css: Visual system and layout behavior.
- script.js: Interaction logic and state updates.
- AGENTS.md: Coding/UX constraints for AI edits.
- DOUFU.MD: Long-lived project memory and architecture notes.

## Product Intent
- This project should feel like a polished mobile app — not a desktop webpage, and not a crude imitation of native iOS controls.
- Prefer simple, maintainable structure over heavy frameworks.

## Important Notes
- Keep safe-area support and touch ergonomics as first-class requirements.
- When introducing new features, update this file with architecture changes.