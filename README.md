<p align="center">
  <img src="assets/banner.svg" width="100%" alt="Behavioral Reconstruction Kit, a developer tool by Isaiah Anson. Check your rebuild against the original app. Runs in a real browser, Playwright, Node.js 22." />
</p>

<h1 align="center">Behavioral Reconstruction Kit</h1>

<p align="center">
  <strong>Check your rebuild against the original app by running the same browser steps in both and reporting where results differ.</strong>
</p>

<p align="center">
  <img alt="Runtime" src="https://img.shields.io/badge/Runtime-Node.js%2022.19%2B-0f766e?style=flat-square" />
  <img alt="Browser" src="https://img.shields.io/badge/Browser-Playwright%20Chromium-1e3a5f?style=flat-square" />
  <img alt="Checks" src="https://img.shields.io/badge/Checks-Exact%20%26%20Fresh-10b981?style=flat-square" />
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/badge/License-PolyForm%20Noncommercial%201.0.0-d97706?style=flat-square" /></a>
  <br />
  <img alt="NodeJS" src="https://img.shields.io/badge/node.js-%236DA55F.svg?style=flat-square&logo=node.js&logoColor=white" />
  <img alt="JavaScript" src="https://img.shields.io/badge/javascript-%23323330.svg?style=flat-square&logo=javascript&logoColor=%23F7DF1E" />
  <img alt="NPM" src="https://img.shields.io/badge/NPM-%23CB3837.svg?style=flat-square&logo=npm&logoColor=white" />
  <img alt="Ajv" src="https://img.shields.io/badge/ajv-%23C21325.svg?style=flat-square&logo=ajv&logoColor=white" />
</p>

---

**Behavioral Reconstruction Kit (BRK)** checks the app you are building against the original. [REA](https://github.com/morluto/rea) studies the original app and saves evidence about what it does; it does not build a new app. BRK runs the same steps in both apps in a real browser and shows where their results differ. Both apps need a web address, and a passing check covers only the steps you choose.

<p align="center">
  <img src="assets/brk-hero.png" alt="Two app windows connected by evidence checkpoints" width="760" />
</p>

## Overview

- **Browser Comparison:** Replays the same scripted actions and observations across two separate app origins in Playwright Chromium.
- **Fresh, Exact Checks:** Compares only listed observations without auto-normalizing, compares screenshots as exact PNG bytes, and treats missing or stale captures as `unknown`.
- **REA Evidence References:** Validates Evidence file paths and optional artifact digests; optionally runs pinned `rea-agents@6.7.0` during `triage` for coverage checks without claiming formal proof of equivalence.
- **Automation-Friendly Output:** Emits structured JSON reports, prioritized triage tasks, and stable exit codes from `node src/cli.js`.

---

## Quick Start

Install Git, [Node.js](https://nodejs.org/) 22.19 or newer, and npm. Then run:

```sh
git clone https://github.com/IsaiahAnson/BehavioralReconstructionKit.git
cd BehavioralReconstructionKit
npm ci
npm run setup:browser
npm run demo
```

The browser setup installs Chromium for Playwright. The demo starts two local counter apps, runs the same click-and-reload case against each, and reports a passing comparison. You do not need to start servers yourself. If the demo also reports **open**, that is expected: its claim has no REA Evidence reference.

REA is separate from the browser comparison kit. Follow [Set up REA with this kit](REA_SETUP.md) when you are ready to investigate a real original app.

---

## Compare Your Own Apps

1. **Copy the demo project:** Copy [examples/demo](examples/demo) to a new folder for your project, such as `../my-reconstruction`. Keep your captures and reports in that folder.
2. **Start both apps:** Launch the original and the app you are building. Both must be reachable in a browser.
3. **Configure `target.json`:** Edit the new folder's `target.json`. Set `original.base_url` and `candidate.base_url` to those two addresses. Use different hosts or ports so BRK cannot compare an app with itself. Give each app the version you are testing. Record the original artifact's SHA-256 if you have a shipped file.
4. **Define a case:** Edit `cases/add-and-reload.json` to describe one real behavior. Change the actions, locators, and observations to match your apps. Keep each step ID unique.
5. **Run cases and check claims:**

```sh
npm run kit -- run-all ../my-reconstruction
npm run kit -- check ../my-reconstruction
npm run kit -- triage ../my-reconstruction
```

`run-all` captures both apps and compares every case, printing each case's result as JSON. Captures go in `runs/` and comparisons go in `reports/` inside your project folder. If one capture fails, BRK continues with the other cases, marks the failed case `unknown`, and saves its earlier run in `runs/history/`. Add `--trace` to save Playwright traces. If a page needs time to settle, add a `wait_for` step tied to the result you expect.

### Rerun a Single Case

Replace `add-and-reload` with your case ID:

```sh
npm run kit -- capture ../my-reconstruction add-and-reload original
npm run kit -- capture ../my-reconstruction add-and-reload candidate
npm run kit -- compare ../my-reconstruction add-and-reload
```

You can edit claim descriptions, owners, or Evidence links without capturing the browsers again. Capture again after changing an app URL, version, artifact digest, browser setting, or case steps. Runs made before this rule was added still use the older freshness check until you recapture them.

### Triage & Optional REA Coverage

`triage` checks every case and claim, then returns a prioritized JSON task list. It identifies the first observed difference, stale or missing captures, and Evidence or owner gaps. An agent can use these tasks to decide what to inspect or rerun next. To let REA authenticate Evidence and evaluate reconstruction closure, provide a [REA coverage workspace](https://github.com/morluto/rea/blob/main/docs/reconstruction-coverage.md):

```sh
npm run kit -- triage ../my-reconstruction --rea-coverage ../my-reconstruction/coverage.json
```

The optional pass runs the pinned `rea-agents@6.7.0` evaluator and adds its status, reasons, recommended probes, and Evidence IDs to the task list. REA's `ready` result means its declared boundary passed the supplied coverage checks; it does not show that unlisted behaviors match. Keep the coverage file with the project and update it as REA collects new Evidence. If REA rejects or cannot authenticate the file, triage exits with an error instead of reporting a pass.

### Actions, Observations, and Locators

- **Actions:** `observe`, `click`, `fill`, `press`, `reload`, `navigate`, and `wait_for`.
- **Observations:** text, values, visibility, URL paths, local storage, and screenshots.
- **Locators:** CSS, role, text, label, or test ID. Use `original_locator` and `candidate_locator` when the apps expose the same action through different elements.

### Results

| Result | Meaning |
| --- | --- |
| **pass** | The selected observations matched in the two captures. |
| **changed** | A selected observation differed; the report points to the first differing step. |
| **unknown** | A capture is missing, incomplete, or stale, or a screenshot artifact is missing or changed. Capture again. |
| **open** | A required claim still lacks evidence, an owner, or a passing case. |
| **checks-passed** | The declared required claims passed this kit's checks. This is not proof of full app equivalence. |

Once REA has produced Evidence for the original, save its full JSON record inside your project and add its file and Evidence ID to the matching claim in `target.json`. The [REA setup guide](REA_SETUP.md) shows the steps. The kit checks those references and an optional original artifact digest; it does not authenticate REA Evidence. For formal closure, use [REA's obligation ledger](https://github.com/morluto/rea/blob/main/docs/reference/reconstruction-obligation-ledgers.md).

---

## Useful Commands and Limits

```sh
npm test                 # Run local browser and comparison tests
npm run check:rea-mcp    # Check the pinned REA server's MCP handshake
```

- **Traces:** Add `--trace` after `original` or `candidate` in a capture command to save a Playwright trace.
- **Exact Comparison:** Cases can observe text, values, visibility, URL paths, local storage, or screenshots. Screenshot comparison uses exact PNG bytes; use a visual assertion tool if small pixel differences should be tolerated. The kit compares only observations you list and does not normalize their values automatically.
- **Exit Codes:** For automation, call `node src/cli.js` directly: exit code `0` means pass, `2` means changed, `3` means unknown or open, and `1` means invalid input or a runtime error. On Windows, `npm run kit -- ...` may return npm's exit code `1` for any nonzero child result, so read the JSON status as well.

See the [REA playbook](REA_PLAYBOOK.md) for the investigation workflow and the [tooling shortlist](TOOLING_SHORTLIST.md) for optional tools needed by particular targets.

---

## License

Licensed under the **[PolyForm Noncommercial License 1.0.0](LICENSE)** (`PolyForm-Noncommercial-1.0.0`). You can use, change and share BRK for free, for any purpose that does not make money. Selling it, or using it in paid work, needs my written permission.

- **Permitted:** Free for personal, educational, research, and other noncommercial use, including changing and sharing BRK for noncommercial purposes.
- **Not Permitted:** Commercial use, selling BRK, using it in paid work, monetization, or commercial bundling without prior written permission from **Isaiah Anson**.

`Required Notice: Copyright (c) 2026 Isaiah Anson (https://github.com/IsaiahAnson)`
