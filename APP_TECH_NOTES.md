## Architecture and Developer Notes

### Overview
This project is a cross-browser WebExtension that injects a content script to:
- scan the current page for elements annotated with `data-source-file` and `data-source-line`,
- fetch source content from a server, and
- render a bottom-left source viewer with a right-side panel for file tree and AI tools.

Chrome/Edge/Arc builds are Manifest V3 (service worker background); Firefox uses a Manifest V2 variant.

### Build System
- Bundler: Webpack 5 with Babel (`@babel/preset-env`).
- Entry points: `src/content-script/main.js`, `src/background.js`, `src/popup.js`.
- Outputs: `dist/` (V3). Firefox artifacts are mirrored into `dist-firefox/` with a Manifest V2.
- Static assets: `src/manifest.json`, `src/popup.html`, `src/icons/`, `src/images/` copied via `copy-webpack-plugin`.

Package scripts (package.json):
- `dev`: `webpack --mode development`
- `build`: `webpack --mode production`
- `watch`: `webpack --mode development --watch`

#### Dev vs Build vs Watch
- `dev` (development mode):
  - One-off build, faster compile, includes source maps (`cheap-module-source-map`).
  - Unminified and easier to debug.
  - Use when you want a quick debug build without continuous watching.
- `watch` (development mode + file watching):
  - Same output characteristics as `dev`, but automatically rebuilds on file changes.
  - Use during active development for rapid feedback.
- `build` (production mode):
  - Optimized and minified bundles, no source maps (per webpack config).
  - Use for shipping the extension or testing the final, optimized output.

### Manifests
- `src/manifest.json` (MV3) is copied into `dist/`.
- `dist/manifest.json` is MV3: uses `background.service_worker`.
- `dist-firefox/manifest.json` is MV2: uses `background.scripts` and `browser_action`.

### Runtime Components
- Background script: `src/background.js`
  - Tracks `extensionEnabled` in `chrome.storage.local`.
  - Broadcasts enable/disable state to tabs.
  - Responds to `toggleExtensionPlugin` and `cleanup` messages.

- Popup UI: `src/popup.js` / `src/popup.html`
  - Toggle extension enabled state.
  - Open JIRA (`OCMUI-<id>`) and GitHub PRs by ID; persists last 10 IDs in `localStorage`.

- Content script entry: `src/content-script/main.js`
  - Sets log level, schedules initialization.
  - Resets right-panel default tab and AI context per navigation.

- Content script core: `src/content-script/core/initializer.js`
  - Injects core styles, initializes panels (`panelController`),
  - loads state from storage via `browserCompat` helper,
  - sets up SPA navigation detection (popstate + MutationObserver),
  - wires message listeners to toggle enable/disable,
  - calls source scanning when enabled.

- Event handling: `src/content-script/core/eventManager.js`
  - Mouseover: when enabled and not locked, reads `data-source-file`/`data-source-line`, fetches code, updates source panel, highlights page element, and syncs file tree selection.
  - Keybinding: `L` toggles lock state of the currently hovered element.
  - Resizing: vertical and horizontal resize handles update panel dimensions and persist them in state.

- Source discovery: `src/content-script/core/sourceDiscovery.js`
  - `scanForSourceFilesOnPage()`: builds a file map from DOM `data-source-*` attributes; updates the file tree and re-renders.
  - `fetchSourceCode(path)`: uses `CONSTANTS.URLS.BASE_API_URL` to GET file text.

- Panels and UI: `src/content-script/ui/panelController.js`
  - Constructs the left source pane and right panel with tab header and content area.
  - Tabs: `fileTree`, `aiChat`, `aiAnalysis`.
  - Source pane includes a title and Find bar (search with next/prev and an active-match indicator).
  - AI Chat: requires a user-provided API key and model API URL; can optionally include the current file content in prompts; persists chat history and settings in `localStorage`.
  - AI Analysis: summarizes the currently viewed file; caches rendered HTML in `localStorage` per file path.

- File tree: `src/content-script/features/fileTree/*`
  - `fileTreeBuilder.js`: transforms a map of file paths → lines into a nested tree structure.
  - `fileTreeRenderer.js`: renders the tree, handles clicks to lock a file, fetch content, update the source panel, and highlight corresponding page elements.
  - `fileTreeInteraction.js`: selection/highlight helpers for tree nodes.

- Page highlighting: `src/content-script/ui/pageHighlighter.js`
  - Manages hover (green), lock (red), and file-lock (orange) highlights on page elements.

### State and Constants
- `src/content-script/state.js`: centralized mutable state and DOM element refs for the content script UI flow, including:
  - `extensionEnabled`, `isInitialized`, `isLocked`, panel sizes, `fileTree`, `activeRightPanelTab`.
  - AI context: `currentSourceCodePathForAIChat`, `currentSourceCodeContentForAIChat`, `aiChatHistory`.
- `src/content-script/constants.js`:
  - DOM IDs, CSS class names, default sizes, keybindings, and `URLS.BASE_API_URL` (default: `https://prod.foo.redhat.com:1337`).

### Keybindings and UX
- `L`: Toggle lock on the currently hovered element. When locked, hovering other elements will not change the source panel until unlocked.
- Resizing: Drag the horizontal bar to change height; drag the vertical bar near the right edge to change width.

### AI Features
- Chat Tab
  - Requires VPN and a valid corporate MODEL_API and user API key.
  - Optionally include the currently viewed file in the prompt.
  - History is persisted in `localStorage` under `solSrcExplorer_aiChatHistory`.

- Analysis Tab
  - Summarizes and extracts UI-oriented metadata from the current file.
  - Results are sanitized (DOMPurify) and cached in `localStorage` per file.

### Notes for Developers and AI Agents
- Pages must contain `data-source-file` and `data-source-line` on rendered DOM nodes for discovery and hover-to-source to work.
- Source content is fetched from `CONSTANTS.URLS.BASE_API_URL + "/<path>"`. Update this if your backend location changes.
- The UI is injected dynamically; avoid interfering selectors in host pages by scoping to the IDs/classes in `constants.js`.
- The MV3 service worker should remain lightweight; most logic lives in the content script.

### Directory Guide
- `src/background.js`: background service worker (MV3) / script (MV2).
- `src/popup.*`: browser action popup.
- `src/content-script/`: main feature code and UI.
- `dist/`: MV3 build output for Chromium browsers.
- `dist-firefox/`: MV2 build for Firefox.

### Troubleshooting
- If nothing renders on hover:
  - Confirm the extension is enabled in the popup and in `chrome://extensions`.
  - Ensure the page elements have `data-source-file` and `data-source-line` attributes.
  - Open DevTools console for logs from `logger` (content script) and background script.
- If AI tabs fail:
  - Verify VPN connectivity and that MODEL_API is reachable.
  - Re-enter and verify the API key in the AI Chat tab settings.


