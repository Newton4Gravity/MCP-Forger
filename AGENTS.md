# AGENTS.md

This project targets iPhone-first web UX.

## Core principle
- This is a mobile app built with web technologies — embrace what web does well (rich visuals, flexible styling, smooth animations).
- Do NOT try to imitate native iOS controls (e.g. UIKit/SwiftUI look-alikes). Instead, create polished, modern mobile UI with its own visual identity.

## Mobile-first requirements (MUST)
- Treat iPhone portrait as the default viewport; however, landscape rotation may occur.
  Layouts must remain usable in both orientations — do not hard-code portrait-only dimensions.
- Respect Safe Area using `env(safe-area-inset-top/right/bottom/left)` (insets change between orientations).
- Keep the primary layout single-column unless explicitly requested.
- Ensure touch targets are at least 44px tall.
- Avoid desktop-only interaction patterns such as hover-dependent controls.
- Design should feel polished and modern — not like a traditional desktop website.

## Zoom & viewport policy (MUST)
- Disable zoom by default (including pinch and double-tap zoom).
- Ensure viewport uses:
  `width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no, viewport-fit=cover`.
- Do not create horizontal overflow layouts.

## Selection policy (MUST)
- Non-content UI text must be non-selectable:
  nav bars, tabs, buttons, chips, badges, card titles, tool labels.
  Apply `-webkit-user-select: none; user-select: none; -webkit-touch-callout: none` to these elements.
- Only content text and form controls (`input`, `textarea`) may allow text selection.
- Recommended pattern: set `-webkit-user-select: none; user-select: none; -webkit-touch-callout: none` on the app root (`body` or top-level container), then opt-in with `-webkit-user-select: text; user-select: text` on content areas that need selection.
- Always include the `-webkit-` prefix — it is still required in iOS WKWebView.

## Scroll model (MUST)
- Use exactly one primary scroll container for page content.
- `html` and `body` must not be scrollable (`overflow: hidden; height: 100dvh`).
- The main content container should use `overflow-y: auto; overscroll-behavior: contain`.
- If content fits within the viewport, dragging must not move/stretch the whole page.
- Any secondary scrollable area must scroll only inside its own bounds (`overscroll-behavior: contain`).
- Prevent scroll chaining between nested containers.

## Layout & containment (MUST)
- Lock app root to the viewport height (`100dvh`) with safe-area insets.
- Keep top/bottom bars fixed; only content region scrolls.
- Prevent horizontal scrolling (`overflow-x: hidden`).
- Media must stay in bounds (`max-width: 100%`).

## Forms & keyboard behavior
- Use at least `16px` font size for text inputs to avoid iOS auto-zoom.
- Keyboard appearance should not break layout hierarchy.
- Keep key actions and input controls easily reachable on small screens.

## Interaction polish
- Use `touch-action: manipulation` on tappable controls where appropriate.
- Use smooth transitions and micro-animations to make interactions feel responsive (150–300ms).

## Styling guidance
- Prioritize readability and generous spacing on small screens.
- Use modern web design: gradients, subtle shadows, rounded corners, color accents — make the app visually appealing.
- Keep typography clean and hierarchy clear. The `-apple-system` font stack is fine, but don't restrict yourself to mimicking system UI.

## Project directory
All code files live in the current working directory. All file reads/writes must stay within it.

## Doufu Runtime
Pages are served via a local HTTP server. Standard web APIs are transparently enhanced:
- `fetch()`: Cross-origin requests are automatically proxied. No CORS issues — just use `fetch('https://...')` normally.
- `localStorage`: Natively persisted by the host app. Use it for any app data.
- `IndexedDB`: Natively persisted by the host app. Use it for structured or large-volume data. Supports Blob/File, async `onupgradeneeded` handlers, and large-dataset chunked retrieval. Limitations: no transaction isolation between concurrent readwrite transactions; cursors are snapshot-based and won't reflect writes made during iteration.
- **Native capabilities**: Standard browser APIs for camera, microphone, geolocation, and clipboard are **blocked**. Use the `doufu.*` JavaScript API instead (e.g. `doufu.camera.start()`, `doufu.mic.start()`, `doufu.location.get()`, `doufu.clipboard.read()`). Call the `doufu_api_docs` tool to see full usage documentation before writing code that uses these features.
No special SDK or import is needed — write standard JavaScript.

## Editing guidance
- Change the minimum necessary files for each request.
- Keep the app fully runnable as static `html/css/js`.
- Preserve `index.html` as entry structure unless requested.