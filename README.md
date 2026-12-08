<div align="center">

<img src="docs/screenshots/hero.png" alt="Three BlockFlow editor screens side by side: a login test on the canvas, the Reports page with a traced run, and the All workflows table">

# BlockFlow

### Playwright-compatible browser automation, built from blocks.
No account · no server · runs in your own browser, with your own logins · free and MIT-licensed

[![Download for Chrome and Firefox](https://img.shields.io/badge/Download-Chrome%20%26%20Firefox-7c3aed?style=for-the-badge&logo=googlechrome&logoColor=white)](https://github.com/akibh-dev/blockflow/releases/latest)

[![CI](https://github.com/akibh-dev/blockflow/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/akibh-dev/blockflow/actions/workflows/ci.yml)
[![Latest release](https://img.shields.io/github/v/release/akibh-dev/blockflow?label=release&color=7c3aed)](https://github.com/akibh-dev/blockflow/releases/latest)
[![Firefox Add-on](https://img.shields.io/amo/v/blockflow?label=Firefox%20Add-on&logo=firefoxbrowser&color=7c3aed)](https://addons.mozilla.org/firefox/addon/blockflow/)
![Manifest V3](https://img.shields.io/badge/Manifest%20V3-Chrome%20·%20Firefox-7c3aed?logo=googlechrome&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-7c3aed?logo=typescript&logoColor=white)
![WXT + React](https://img.shields.io/badge/WXT%20%2B%20React%2019-React%20Flow%2012-7c3aed?logo=react&logoColor=white)

<sub><b>The editor</b> on the real v2.0.0 build: a login test that passed on the canvas · a traced run in Reports · every workflow in one table</sub>

</div>

---

BlockFlow is a browser extension for building automations from connected blocks, n8n style: end-to-end tests,
form filling, page monitoring and scraping. It is for people who test or automate websites and for AI assistants
that write workflows for them. **Everything runs inside your own browser**, with the sessions you are already
signed in to, and a workflow can be exported as a Playwright test for CI.

<div align="center">
<table>
<tr>
<td align="center" width="170">🧩<br><b>Visual editor</b><br>53 blocks, drag and connect</td>
<td align="center" width="170">⏺️<br><b>Recorder</b><br>clicks and typing become blocks</td>
<td align="center" width="170">🎯<br><b>Locators</b><br>Playwright style, strict</td>
<td align="center" width="170">✅<br><b>Assertions</b><br>soft or hard, with retries</td>
</tr>
<tr>
<td align="center">📊<br><b>Reports</b><br>screenshots, traces, JUnit</td>
<td align="center">🧪<br><b>Suites</b><br>one combined report</td>
<td align="center">🗂️<br><b>Scraping</b><br>lists, tables, datasets</td>
<td align="center">⏰<br><b>Schedules</b><br>timers, watchers, triggers</td>
</tr>
<tr>
<td align="center">🎭<br><b>Playwright export</b><br><code>.spec.ts</code> for CI</td>
<td align="center">🤖<br><b>AI and CLI</b><br>MCP server, <code>blockflow</code> runner</td>
<td align="center">🔐<br><b>Secrets</b><br>masked, passphrase-encrypted</td>
<td align="center">🌗<br><b>Light and dark</b><br>follows your system</td>
</tr>
</table>
</div>

## 🧩 Visual editor

<table>
<tr>
<td width="300" align="center"><img src="docs/screenshots/editor-canvas.png" width="260" alt="Canvas with a login workflow: Open Tab, Fill Form, Wait For, Read Element, then an If block whose true output goes to Log and false output to Notify"></td>
<td>

**Connect any block's output to any other block's input.** The data one block produces is available to the next.

- 53 blocks in groups: start, tabs, page actions, read and scrape, logic and loops, data, send and log
- If and Switch send data down different outputs; any step can send its error down an **error** output
- Use earlier data in any setting with `{{name}}`, `{{item.price}}` or expressions like `sum(pluck(items,'price'))`
- Undo and redo, copy and paste, **Tidy up**, templates from **+ New**
- Or write the workflow as a JSON script, by hand or with an LLM, and import it

</td>
</tr>
</table>

## 🔍 Run and inspect

<table>
<tr>
<td>

**Every block shows how it did in the last run.** Click one to see what came in and what went out.

- **▶ Run** runs the workflow once, now, even when it is switched off
- ✓ passed, ✕ failed, ↪ error handled, right on the canvas
- **Run from here** reruns a block and what follows it with the input it had last time
- Step settings on every block: retries, timeout, on error (stop, continue, error output), disabled
- **Debug** pauses on a failing step so you can look at the page

</td>
<td width="300" align="center"><img src="docs/screenshots/step-inspector.png" width="260" alt="The Read Element block selected; the side panel shows its last run as passed, with its input and output as JSON and a Run from here button"></td>
</tr>
</table>

## ⏺️ Recorder and picker

<table>
<tr>
<td width="300" align="center"><img src="docs/screenshots/recorder.png" width="260" alt="The BlockFlow practice page during a recording: a name typed, a colour picked, a checkbox ticked, and the Recording toolbar with Assert text, Assert visible and Stop"></td>
<td>

**Press ● Record, use the page, and your clicks and typing become blocks.**

- Typing, selects, checkboxes and submits become Fill Form, Click, Select and Check blocks
- **Assert text** and **Assert visible** on the toolbar add checks as you go
- Passwords are not recorded: the blocks use a `{{secret.…}}` instead
- Works inside frames and shadow roots, and follows popups
- **Pick on page** gives readable locators like `role=button[name="Save"]` or `label=Email`, with alternatives

</td>
</tr>
</table>

## 📊 Reports and traces

<table>
<tr>
<td>

**Every run is kept with its steps, errors and screenshots.**

- A screenshot of the run's tab when a step fails
- **Run with trace** keeps before and after pictures of every page step, as a filmstrip
- Export as a self-contained **HTML** report, **JUnit XML** for CI, or **JSON** ([schema](docs/guide/report.schema.json))
- Filter by workflow and result; keeps the last 40 runs (change it in Settings → Limits)

</td>
<td width="300" align="center"><img src="docs/screenshots/reports-trace.png" width="260" alt="Reports page: a passed traced run of the login workflow with a filmstrip of step pictures and Export HTML, JUnit XML and JSON buttons"></td>
</tr>
</table>

## 🧪 Suites

<table>
<tr>
<td width="300" align="center"><img src="docs/screenshots/suites.png" width="260" alt="Suites page: a Smoke tests suite of two workflows, its last result passed, with Download HTML, JUnit XML and JSON buttons"></td>
<td>

**Run several workflows one after the other, with one combined report.**

- Order the workflows, optionally stop at the first failure
- Download the result as HTML, JUnit XML or JSON
- Each run in the suite also appears in Reports
- Run the same suites from the command line in CI (see [Outside control](#-outside-control-ai-assistants-the-cli-and-ci))

</td>
</tr>
</table>

## 🗂️ Scraping and data

<table>
<tr>
<td>

**Extract lists and tables, page through results, and keep the rows.**

- **Extract List** and **Extract Table** read from a tab or from HTML fetched by **HTTP Request**, with no tab open
- **Paginate** clicks Next through pages; **Scroll** loads infinite lists to the end
- **Save to Dataset** keeps rows between runs; download them as CSV or JSON
- **Data Table** and **For Each** drive a workflow from CSV or JSON test data

</td>
<td width="300" align="center"><img src="docs/screenshots/datasets.png" width="260" alt="Data page: a products dataset with nine scraped rows of title, price and link, and Download CSV and Download JSON buttons"></td>
</tr>
</table>

## 📋 All your workflows

<table>
<tr>
<td width="300" align="center"><img src="docs/screenshots/all-workflows.png" width="260" alt="All workflows table: four workflows with on/off switches, block icons, last activity and Edit, Duplicate, Export, Playwright and Delete buttons"></td>
<td>

**Switch workflows on, see how they last ran, and move them around as files.**

- A workflow that is **On** starts by itself: Timer, Schedule, Page Visited, Context Menu or Watch Element
- Export to a `.blockflow.json` file; imports always arrive off, with fresh ids
- **Playwright** exports a `.spec.ts` that runs under `npx playwright test`
- Turning on a workflow that has problems is refused, with the reason

</td>
</tr>
</table>

## 🔐 Secrets

<table>
<tr>
<td>

**Passwords and tokens stay out of your workflows.**

- Use them in any setting as `{{secret.name}}`
- Shown as `•••` in the run log, the step inspector and reports
- Never included when you export a workflow
- Protect them with a passphrase (AES-GCM, key derived with PBKDF2, kept only for the browser session)

</td>
<td width="300" align="center"><img src="docs/screenshots/secrets.png" width="260" alt="Secrets page: two secrets, apiToken and loginPassword, with masked values and how to use them"></td>
</tr>
</table>

## 🤖 Outside control: AI assistants, the CLI and CI

<table>
<tr>
<td width="300" align="center"><img src="docs/screenshots/settings-outside-control.png" width="260" alt="Settings page: Allow outside control switched off, the bridge install command, and the history limits"></td>
<td>

**Let an AI assistant or a CI job run your workflows, only when you allow it.**

- **MCP server** (`npx blockflow-mcp`): an assistant can list, check, import and run workflows, read reports and snapshot pages
- **CLI** (`npx blockflow-runner run tests/`): runs workflows and suites, writes JUnit, JSON or HTML reports for CI
- Off by default; goes through a local native-messaging bridge and a socket with a token, nothing on the network
- The [usage guide](docs/guide/README.md) and [`llms.txt`](llms.txt) teach AI tools the workflow format

</td>
</tr>
</table>

## 🌗 Light and dark

<div align="center">
<img src="docs/screenshots/light-dark.png" alt="The same login workflow on the canvas in the light and the dark theme">
</div>

The editor follows your system's light or dark setting. Blocks are colour-coded by group, and the fonts
(Geist and JetBrains Mono) ship with the extension, so it looks the same everywhere.

<table>
<tr>
<td align="center"><img src="docs/screenshots/editor-canvas-dark.png" width="260" alt="Canvas, dark"><br>Canvas</td>
<td align="center"><img src="docs/screenshots/reports-trace-dark.png" width="260" alt="Reports, dark"><br>Reports</td>
<td align="center"><img src="docs/screenshots/datasets-dark.png" width="260" alt="Data page, dark"><br>Data</td>
</tr>
</table>

## 📥 Install

No build needed; every release is on the [releases page](https://github.com/akibh-dev/blockflow/releases).

- **Firefox:** [addons.mozilla.org/firefox/addon/blockflow](https://addons.mozilla.org/firefox/addon/blockflow/).
  Updates arrive automatically once Mozilla's review approves each version.
- **Chrome, Edge, Brave:** BlockFlow is free and not on the Chrome Web Store (it charges developers a fee).
  1. Download `blockflow-<version>-chrome.zip` from the [latest release](https://github.com/akibh-dev/blockflow/releases/latest) and unzip it into a folder you keep.
  2. Open `chrome://extensions` (`edge://extensions`, `brave://extensions`) and switch on **Developer mode**.
  3. **Load unpacked** → choose that folder. Pin the BlockFlow icon; clicking it opens the editor.

  To update, unzip the new release over the same folder and press the reload arrow on BlockFlow's card: same
  folder, same extension id, workflows kept.
- **CLI and MCP server:** `npx blockflow-runner run tests/` and `npx blockflow-mcp` (npm:
  [blockflow-runner](https://www.npmjs.com/package/blockflow-runner), [blockflow-mcp](https://www.npmjs.com/package/blockflow-mcp),
  [blockflow-bridge](https://www.npmjs.com/package/blockflow-bridge)).

> [!NOTE]
> BlockFlow asks for access to a site when a workflow needs it (**Grant access** in the editor), not at install.
> What each permission is for, and what data stays on your device: [docs/PRIVACY.md](docs/PRIVACY.md).

## 🏗 Architecture

A workflow is a graph of blocks. The **engine** (`src/core`) knows nothing about browsers: it runs the graph
against a `Host` interface (open a tab, act on a page, set a timer, keep state). `src/browser` implements that
interface with extension APIs; tests implement it with in-memory fakes. The editor only edits workflows in storage.

```text
 Editor (React)                Background worker                    Web pages
 ──────────────                ─────────────────                    ─────────
 edit workflow ──▶ storage ──▶ start/stop affected workflows
                               WorkflowRunner ──▶ Host ──▶ tabs / scripting ──▶ page agent
 run log, runs ◀── storage ◀── log sink, run records          alarms ──▶ timers (survive worker sleep)
 Run/Stop ──message──────────▶ runner.runOnce() / cancel
 Pick / Record ──message────▶ inject picker / recorder ──────────────────────▶ page ──▶ editor
```

**Stack**: TypeScript · [WXT](https://wxt.dev) (Manifest V3) · React 19 · React Flow 12 · Vitest + jsdom ·
Playwright (e2e and export) · Node packages for the bridge, MCP server and CLI

<details>
<summary><b>Folders</b></summary>

| Folder | What it holds |
| --- | --- |
| `src/core` | The engine: workflow model, runner, the 53 blocks, templating and expressions, validation, script format, reports, Playwright export. No browser APIs. |
| `src/browser` | The real `Host`: tabs, alarms and timers, storage, IndexedDB, real input through the debugger, secrets vault |
| `src/dom` | Code that runs inside web pages: the page agent, locators, the picker and the recorder |
| `src/entrypoints` | Background worker, editor (React), content scripts, Chrome's offscreen document |
| `src/shared` | Storage keys and message types |
| `packages/bridge` | Native-messaging host that connects local programs to the extension |
| `packages/mcp` | MCP server for AI assistants |
| `packages/cli` | `blockflow` command line runner for CI |
| `tests` | Unit, DOM (jsdom) and e2e tests, fixture site, evals |
| `docs` | Usage guide, internals wiki, learning course, plans |

File by file: [docs/wiki/Home.md](docs/wiki/Home.md). Design: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

</details>

## 🚀 Build from source

<details>
<summary><b>Prerequisites, build and tests</b></summary>

### Prerequisites

- Node 20 or newer (CI uses Node 26)
- A Chromium-based browser for `npm run dev` and the e2e tests; Firefox for `npm run dev:firefox`

### Build and run

```bash
git clone https://github.com/akibh-dev/blockflow.git
cd blockflow
npm install          # also runs `wxt prepare`
npm run dev          # opens Chrome with the extension loaded and hot reload
npm run build        # .output/chrome-mv3
```

Click the BlockFlow toolbar icon to open the editor. Two example workflows are created on first install (both Off).

### Try it end to end

Two practice pages are included: `playground.html` (things to watch, click and fill) and `clock.html`
(text that changes on every load). Serve them:

```bash
npm run playground   # http://localhost:7357/playground.html  (or: npx serve docs/manual-test)
```

The editor's **Try it** card (shown on first run) creates a workflow that fills and clicks the playground;
press **▶ Run**. Or by hand: add a **Watch Element** block, set Page URL to `http://localhost:7357/clock.html`,
press **Pick on page**, click the clock, then add and connect an **Open URL** block set to `{{url}}`. Turn the
workflow **On** and watch the **Run log** at the bottom.

### Tests

```bash
npm run check        # typecheck + unit and DOM tests + generated docs, learning examples and wiki links in sync
npm run e2e          # builds into .output-e2e and drives it in Chromium (BF_BROWSER=/path/to/chrome to choose)
npm run e2e:firefox  # the Firefox build over WebDriver BiDi
```

About 1,150 unit and DOM tests run in CI on every push, plus the e2e suite in Chromium.

### Other browsers

```bash
npm run build:firefox      # .output/firefox-mv3  (about:debugging → This Firefox → Load Temporary Add-on)
npm run build:safari       # .output/safari-mv3   (then convert, see below)
npm run build:all
```

- **Firefox (Manifest V3)** does not grant site access at install: press **Grant access** in the editor when a
  workflow needs it, or allow it in `about:addons` → BlockFlow → Permissions.
- **Safari** needs Xcode: `xcrun safari-web-extension-converter .output/safari-mv3`, then build and run the
  generated app, and enable the extension in Safari → Settings → Extensions. What the Safari build leaves out
  and the manual checklist: [docs/SAFARI.md](docs/SAFARI.md).

</details>

## 🎯 Status

**v2.0.0** (editor redesign). Code complete for milestones M0–M6 ([docs/PLAN.md](docs/PLAN.md)).

- [x] Visual editor, 53 blocks, recorder and picker, Playwright-style locators
- [x] Reports with screenshots and traces, suites, HTML / JUnit / JSON exports, Playwright export
- [x] Network and environment blocks (M3), MCP server, CLI and suites (M4), debugging and visual comparison (M5)
- [x] Encrypted secrets and site access per workflow (M6)
- [x] Firefox on addons.mozilla.org; Chrome as a release zip; npm packages published
- [ ] Safari: convert and test on a Mac ([docs/SAFARI.md](docs/SAFARI.md))
- [ ] The browsers' real permission prompts, checked by hand ([checklist](docs/manual-test/M6-permissions.md))
- [ ] Store data-usage forms and a public privacy policy URL
- [ ] If with several conditions, resuming an interrupted run, folders for workflows

<details>
<summary><b>What has been verified</b></summary>

### What has been verified

| Area | Status |
| --- | --- |
| `npm install`, `tsc` against real WXT/React Flow types, `npm run check` (131 tests incl. jsdom) | Run, passing (WXT 0.20.27, Vite 8, Vitest 3). |
| `wxt build` for Chrome and Firefox | Run, passing. `web-ext lint` on the Firefox build: 0 errors (innerHTML warnings come from React DOM and the picker's static template). |
| Engine, blocks, templating, validation, workflow diffing | Unit tested. Mutation-checked: a deliberate bug in change detection is caught. |
| React editor (state sync, autosave, validation, picker round trip, logs) | Driven in Chromium with React 19 in dev mode: 39 checks, no warnings, no render loops (React Flow faked). The real build renders the canvas and samples without errors, but dragging and connecting by hand is untested. |
| Real WXT Chrome build in Playwright Chromium 131 (headless, local test server): editor loads, samples seeded, picker injected from `/content-scripts/picker.js` and round trip to editor, 3s repeating Timer → Open URL, short timer keeps firing after the service worker is stopped (resumes via the heartbeat alarm, so expect a gap of up to 30s), disable stops it, Watch Element in a background tab fires on change with `{{url}}`, a stable element never fires, 30s alarm timer fires once (12 checks) | Run, passing. |
| 2026-10-23, Brave Origin 155 (temp profile, real WXT Chrome build, local server): Timer → HTTP Request (POST, header, body) → If → Set Variable → Notify → Open URL ran end to end with `{{data.price}}` templating; a second flow with a false If stopped and sent no notification | Run, passing. |
| 2026-10-23, Brave Origin 155: workflow manager UI driven through the real editor (new, rename, duplicate, enable/disable, turn all off, export, import, bad import, refuse empty, delete) | Run, passing (13 checks). |
| 2026-10-23, Brave Origin 155 against the live akibh.dev and blog.akibh.dev: Read Element (class `dark` on `<html>`, `aria-pressed` on the theme button, post-link count) → If → Notify. Flipping the theme between two reads gave `changed=true` and a notification; a local page whose post count grows 3→5→7 notified only on increases; unchanged reads stayed quiet | Run, passing. |
| 2026-10-23, Brave Origin 155, Phase A (runs, ports, step settings) through the real editor: If true/false branches, dragging a new connection from the "false" output, inspector input/output, error output + retries (2 attempts), switching back to "stop" removes the error output and its edge, Stop button cancels before the next block, killing the service worker mid-run marks the run interrupted (18 checks) | Run, passing. |
| 2026-10-23, `npm run e2e` (Brave Origin 155, 20 checks, 3 runs in a row): classic login with Fill Form + submit + Wait For URL + Read + If; wrong password routed to the error output with a readable timeout; SPA with a cookie overlay ("covered by" reason), React-style controlled inputs, typed email, select, custom checkbox under its label, disabled-until-valid button, pushState route, text appearing, shadow DOM button; strict-mode and missing-element errors; Detect fields in the editor on a real form. Unit tests: 212 incl. a React 19 form filled in jsdom | Run, passing. |
| 2026-10-23, `npm run e2e` Phase C (30 checks in all): Run Workflow reusing a login in the same tab, Assert text/title passing, a soft Assert failing the run while the flow continues, its screenshot in the Reports page and in the HTML export, JUnit export, the secret password absent from all run records, Manual Step continued from the editor banner | Run, passing. |
| 2026-10-23, `npm run e2e` Phase D (38 checks in all, Playwright Chromium 131: Brave stopped launching under automation that afternoon, see below): Paginate 3 pages + Extract List + Save to Dataset (9 rows in IndexedDB, absolute links) + Download CSV, HTTP Request + Extract Table/List from HTML through Chrome's offscreen document, Scroll an infinite feed to 40 posts, a CSV-driven For Each login (one good, one bad), Data page preview | Run, passing. |
| 2026-10-23, `npm run e2e` Phase E (47 checks in all, Chromium 131): recording a real login (typing, select, checkbox, submit, navigation, Assert text from the toolbar) became Open Tab → Fill Form → Wait For → Assert with readable locators and `{{secret.password}}`, and replayed green; pick gives `role=button[name="Forgot password?"]` plus alternatives; undo/redo/copy/paste; a template; `{{` suggestions; Page Visited started a run on a visited tab. Context Menu and Schedule: unit tests only | Run, passing. |
| 2026-10-23, `npm run e2e` Phase F (57 checks in all, twice in a row, Chromium 131): Upload File on a hidden input, Wait for Popup (window.open and target=_blank from a background tab), Dialogs (confirm dismissed, prompt answered), same-origin and cross-origin iframes, Wait For a POST /api/save 201, synthetic click untrusted vs real input trusted (click and typing), a background-tab screenshot through the debugger, Run Script's message on a browser without userScripts.execute, and a workflow exported from the editor as a .spec.ts passing under `npx playwright test` | Run, passing. |
| 2026-11-05, `npm run e2e:firefox` (Firefox 159, headless, temporary add-on over WebDriver BiDi, 14 checks): login with Fill Form + Wait For URL + Assert, HTTP Request + Extract Table from HTML (no offscreen document), Read Element with a URL twice (watch tab in `storage.session`), Upload File, Wait for Popup, Dialogs, Data Table → For Each → Save to Dataset (IndexedDB), in-run Timer delay, a failing step with a screenshot, Notify; Run Script and real input fail with a clear "Chromium only" message | Run, passing. |
| 2026-11-05, M0 (v0.2.0): `npm run check` (395 unit/DOM tests), `npm run e2e` in Brave Origin (10 specs, 122 checks: every block, frames and shadow DOM for real input, picker and recorder, recording popups and into existing workflows, editor UX, Playwright export run under `npx playwright test`), `npm run e2e:firefox` (14 checks, Firefox 159) | Run, passing. |
| 2026-11-06, M1 (v0.3.0): `npm run check` (544 unit/DOM tests), `npm run e2e` in Chromium 14 specs / 154 checks (adds import checking, script import + Tidy up + Export as script, page snapshot + error codes, and the ten eval reference solutions imported, run and scored), `npm run e2e:firefox` (14 checks, Firefox 159) | Run, passing. |
| 2026-11-18, v2.0.0 (editor redesign): `npm run check` (1148 unit/DOM tests), `npm run e2e` in Chromium: every spec passes except 3 Emulate checks that fail the same way on `main` ("Locale override is only available to trusted clients" from this Chromium build) and the secrets spec's summary check that counts them; the editor specs re-run after the last changes. Screenshots of the real build at 1366 and 1600 px in light and dark. **Not run:** Firefox e2e, Safari | Run; Emulate failures predate the release. |
| 2026-11-11, M6 (v1.0.0): `npm run check` (1141 unit/DOM tests), `npm run e2e` in Chromium 156, 31 specs / 357 checks (adds `m6-secrets`, `m6-perf`: a 500-block workflow opens in about 2.4 s; `m6-hosts` skips itself here and passes 6 checks on the `BF_E2E_NO_HOSTS=1` build), `npm run e2e:firefox` (52 checks, Firefox 159), `npm run e2e:cli`, `npm run build` / `build:firefox` / `build:safari`, `npm run lint:firefox` (0 errors, 7 warnings explained in docs/store/firefox.md). Lesson 10's example in Chromium. The npm packages (`blockflow-bridge`, `blockflow-mcp`, `blockflow-runner`) packed, installed from the tarballs in an empty folder and run there: the runner used its bundled extension, passed and failed the right workflows and wrote JUnit. **Not run:** the browser's real permission prompt (manual checklist), Safari on a Mac, store upload, Google Chrome, Edge, macOS, Windows | Run, passing. |
| 2026-11-10, M5 (v0.6.0): `npm run check` (1079 unit/DOM tests), `npm run e2e` in Chromium 156, 28 specs / 343 checks (adds `m5-trace`, `m5-debug` incl. the banner and header controls, `m5-visual`, `m5-aria` incl. the export under `npx playwright test`); the M5 specs also in Brave Origin (headed); `npm run e2e:firefox` (52 checks, Firefox 159: visual comparison, trace, a debug pause, ARIA snapshot). Google Chrome, Edge, macOS and Windows not run | Run, passing. |
| 2026-11-10, M4 (v0.5.0): `npm run check` (955 unit/DOM tests), `npm run e2e` in Chromium 156, 24 specs / 275 checks, headless and headed (adds `m4-bridge`: native host ⇄ extension ⇄ socket client for every method, per-run secrets never stored; `m4-integration`: the MCP repair loop through the real stdio server, `suite.run` with combined JUnit, the Suites and Settings pages); the M4 specs and `npm run e2e:cli` also in Brave Origin (headed); `npm run e2e:firefox` (44 checks, Firefox 159, now with the bridge, MCP and suites). Google Chrome, Edge, macOS and Windows not run | Run, passing. |
| 2026-11-10, M3: `npm run check` (771 unit/DOM tests), `npm run e2e` in Chromium 156, 22 specs / 234 checks (adds Route via CDP and browser rules, Emulate with reset after success and failure, Clear Site Data, HAR Record, per-step console capture and Assert `console-errors`, run-scoped debugger sessions), `npm run e2e:firefox` (34 checks, Firefox 159: browser-rule Route works, the Chromium-only M3 blocks fail with `permission.missing`) | Run, passing. |
| 2026-11-06, M2 (v0.4.0): `npm run check` (680 unit/DOM tests), `npm run e2e` in Chromium 18 specs / 207 checks (adds locator filters and role states, the new Assert subjects, key chords and insert-text, click options, Element Action, Drag and drop zones in both input modes, Wait for Download, Screenshot, Cookies & Storage, Wait For request and response bodies, Switch and Repeat until; the new blocks exported and run under `npx playwright test`), `npm run e2e:firefox` (30 checks, Firefox 159) | Run, passing. |
| Firefox host permission grant by a user (non-temporary install), Safari conversion | **Not run.** (Chrome Web Store: not used, see Install.) |

</details>

### Known limitations

- **Short timers keep the worker awake.** Browsers limit `browser.alarms` to about 30 seconds, so timers
  below that run from in-memory timers plus a keep-alive ping (the alarm stays as a 30s heartbeat). Costs a
  little battery while such a workflow is on; Firefox and Safari may still suspend the worker (untested).
- **Watch Element uses its own background tab** per watched URL and reloads it on each check by default.
- **Site access is asked per workflow.** A workflow switched on from the sidebar, rather than from the open
  workflow, runs without it until you open it and press **Grant access**.
- Page actions use synthetic events unless a step's **Use real mouse and keyboard** is on (Chromium only).
  Closed shadow roots are not supported. Run Script needs Chrome 135+ with user scripts allowed.
- Full list: the usage guide's [Limits](docs/guide/README.md#17-limits-what-a-browser-extension-cannot-do-or-blockflow-does-not-do-yet).

## 📚 Documentation

**Using BlockFlow, or asking an AI to build workflows?** Start with the [usage guide](docs/guide/README.md).

| Document | What it is |
| --- | --- |
| [Usage guide](docs/guide/README.md) | Concepts, the script format, locators, testing, scraping, limits |
| [Block reference](docs/guide/blocks.md) | Every block's settings and outputs, generated from the code |
| [Examples](docs/guide/examples) | Importable workflows, as scripts and as graphs |
| [Wiki](docs/wiki/Home.md) | The internals, file by file |
| [Architecture](docs/ARCHITECTURE.md) | How the engine, background worker and editor fit together |
| [Learning course](docs/learning/README.md) | Write your own browser extension by hand, ending in a tour of this code |
| [Privacy](docs/PRIVACY.md) | What data stays where, and why each permission exists |
| [Changelog](CHANGELOG.md) | What changed in each version |
| [Plan](docs/PLAN.md) | The product plan and milestones M0–M6 |
| [CLAUDE.md](CLAUDE.md) | Commands and codebase rules for coding agents |

**Where it lives.** Development happens on Forgejo at
[git.akibh.dev/akib/blockflow](https://git.akibh.dev/akib/blockflow): send pull requests there. The GitHub
repository [akibh-dev/blockflow](https://github.com/akibh-dev/blockflow) is a read-only mirror (pull requests are turned off and only the
mirror can push branches and tags); CI, releases and npm publishing run there. Issues are welcome on either.

## License

[MIT](LICENSE). The npm packages in `packages/` are MIT too.

---

*Screenshots come from the real v2.0.0 build in Chromium, driving the practice pages in `tests/fixtures/site`
and `docs/manual-test` with demo data only.*
