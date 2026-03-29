# Project

Mobile-first web app optimized for iPhone (WKWebView). This repo contains a static HTML/CSS/JS app designed for the Doufu iOS runtime.

## Requirements
- Any static web server (optional for local preview)
- Modern browser (Safari/Chrome)

## Run locally
You can open `index.html` directly, or serve it to avoid file URL restrictions.

### Option A: Open directly
1. Double‑click `index.html`.
2. The app will run as a static page in your browser.

### Option B: Serve with a local server
Using Python:
```bash
python3 -m http.server 8000
```
Then open: http://localhost:8000

Using Node:
```bash
npx serve .
```
Then open the URL shown in the terminal.

## Test Server
The **Test Server** section in the app is for local development only. It refers to running the generated MCP server on your own machine so you can validate tools with the MCP Inspector.

Typical flow:
1. Install dependencies and build the server (`npm install && npm run build`).
2. Run the MCP Inspector command (`npx @modelcontextprotocol/inspector node dist/index.js`).
3. The Inspector launches in your browser and connects to your local server.

In the Doufu iOS runtime you do not run a local server; the app is already served by the host. The Test Server steps are only for desktop/local testing of the generated server code.

## Export Server
The **Export Server** action creates the full MCP server project based on your inputs (config, tools, resources). It packages:
- The server source file (`index.ts` or `index.py`)
- Package/manifest files (e.g. `package.json` or `pyproject.toml`)
- Any resource/tool stubs you defined

How you use it:
1. Click **Export Server** in the app.
2. Save or unzip the exported project on your computer.
3. Install dependencies and run it locally (the Test Server flow above), or deploy it to your target environment.

On iPhone (Doufu), the export is for generating files — the server itself still runs on a desktop or hosted environment, not inside the mobile app.

## Project structure
- `index.html` — app shell and markup
- `style.css` — visual styles and layout rules
- `script.js` — interaction logic
- `AGENTS.md` — UX and editing constraints
- `DOUFU.MD` — project memory/notes

## Notes
- The app is designed for iPhone portrait-first layout with safe-area support.
- Zoom is disabled and horizontal overflow is prevented by design.
- Do not use blocked browser APIs (camera, mic, location, clipboard); use `doufu.*` APIs in the Doufu runtime.
