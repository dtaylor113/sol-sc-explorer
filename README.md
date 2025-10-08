## Overview
The Speed Of Light Source Code Explorer lets you hover over supported OCM UI pages and instantly see the corresponding source code in a bottom panel. It also includes a right-side file tree, in-panel search, and AI-powered Chat and Analysis tabs.

<div align="center">
  <img src="images/sol-sc-explorer_screenshot_0.png" alt="Main view with source and panels" width="97%" />
</div>
<br>
<div align="center">
  <img src="images/sol-sc-explorer-screenshot-4.png" alt="Main view with source and panels" width="90%" />
</div>
<br>
<div align="center">
  <img src="images/sol-sc-explorer-screenshot-1.png" alt="File tree and source highlighting" width="49%" />&nbsp;
  <img src="images/sol-sc-explorer_screenshot_2.png" alt="AI tabs (Chat and Analysis)" width="49%" />
</div>

In addition, the browser action popup lets you quickly toggle the extension and open JIRA or PRs by ID (it remembers the last 10 IDs).

<img src="images/sol-sc-explorer_screenshot_extension_popup.png" alt="plug-in-popup" width="200" />


## Prerequisites
- Node.js and Yarn 1.x (this repo uses `yarn@1.22.19`)
- Local OCMUI dev server running at https://prod.foo.redhat.com:1337/openshift/

## Build browser extensions in `dist` directories 
```bash
yarn install
yarn build
```

Build outputs:
- `dist/` (Chromium - Manifest V3)
- `dist-firefox/` (Firefox - Manifest V2)

## Load the Extension (from built manifests)

### Chrome/Edge/Arc (Manifest V3)
1. Open `chrome://extensions` and enable Developer Mode.
2. Click “Load unpacked” and select the `dist/` directory.
   - This uses the built `dist/manifest.json` (Manifest V3 with a service worker background).

### Firefox (Manifest V2)
1. Open `about:debugging#/runtime/this-firefox`.
2. Click “Load Temporary Add-on…”, then select `dist-firefox/manifest.json`.
   - The `dist-firefox/` folder provides a Manifest V2 build compatible with Firefox’s temporary add-on flow.

## Scripts (from package.json)
- `yarn build`: Build for production (outputs to `dist/`).

## Features
- Hover-to-source: As you move the mouse over supported page elements with `data-source-file` and `data-source-line`, the left panel shows the source file with line highlighting.
- Source File Tree: The right panel lists discovered source files on the page. Click a file to lock focus, load its content, and highlight matching elements in the page.
- In-panel Search: Use the Find bar to highlight matches and navigate between them.
- Lock selection: Press `L` to toggle lock/unlock of the currently hovered element so you can move the mouse without changing the view.
- Resizable panels: Drag the horizontal or vertical resize handles to adjust panel height/width.
- AI Chat tab: Configure a MODEL_API endpoint and user API key, then chat with context awareness of the currently viewed source file (optional include-file toggle). Chat history is persisted locally.
- AI Analysis tab: One-click UI based analysis/summarization of the currently viewed source file with cached results per file.
- Popup utilities: Toggle the extension, open a JIRA issue (`OCMUI-<id>`) or GitHub PR by ID. Recent IDs are remembered locally.

## Usage
- Navigate to supported pages under `https://prod.foo.redhat.com:1337/openshift/` and hover elements to see related React source code.
- Press `L` to lock/unlock selection so you can interact with the source panel and file tree.
- Resize the panels by dragging the handles; use the right-side tabs for File Tree, AI Chat, and AI Analysis.

### About the AI Analysis prompt
The Analysis tab sends a UI-centric prompt to the model that asks it to:
- Summarize the file’s feature/function in ~4 sentences.
- List component/function props, if any.
- Identify conditions that hide, show, or disable UI controls/elements.
- Highlight key user-interaction handlers (click, submit, etc.).
- Describe interactions with global state (e.g., Redux/Vuex) such as actions dispatched or state accessed.

Responses are rendered as sanitized Markdown and cached per file, so returning to the same file shows the previous analysis instantly.

## Notes
- Chrome/Edge/Arc builds come from `dist/` (Manifest V3). Firefox uses `dist-firefox/` (Manifest V2).
- The extension scans for elements with `data-source-file` and `data-source-line` to discover files. Source content is fetched from the base API configured in code.
