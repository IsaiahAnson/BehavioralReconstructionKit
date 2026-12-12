# Behavioral Reconstruction Kit (BRK)

A Node.js kit by Mentalize that checks an app you are rebuilding against the original. It runs the same browser
steps in both apps with Playwright and reports where the results differ. REA, a separate tool, collects evidence
about the original; BRK only checks references to that evidence. A pass covers only the steps you chose, and the
kit must never claim more. `README.md` has the commands, result meanings and exit codes; `REA_PLAYBOOK.md` and
`REA_SETUP.md` cover REA.

## Parts

- `src/cli.js`: the CLI (`check`, `triage`, `capture`, `compare`, `run-all`) and its exit codes.
- `src/kit.js`: project loading, path checks, capture, compare and reports. `src/schema.js`: strict Ajv schemas.
- `src/batch.js`: `run-all`. `src/triage.js`: ordered task list and the optional REA coverage pass.
- `examples/demo/` and `fixtures/demo-app.js`: the demo project and counter app. `scripts/`: demo and REA check.
- `tests/kit.test.js`: unit, property and real-browser tests. `skills/behavioral-reconstruction/`: agent skill.

## Commands

- Install: `npm ci`, then `npm run setup:browser` (Chromium for Playwright). Node 22.19 or newer.
- Tests: `npm test`
- Demo: `npm run demo`. Demo claim check: `npm run check`. REA handshake: `npm run check:rea-mcp`
- Kit: `npm run kit -- <check|triage|capture|compare|run-all> <project-dir> ...`

## Rules for every change

1. **Nothing passes without fresh evidence.** A missing, incomplete or stale capture, or a missing or changed
   screenshot artifact, is `unknown`. A project with no cases does not pass. `run-all` never passes from old runs.
2. **Freshness follows the capture config.** Changing an app URL, version, artifact digest, browser setting or
   case steps makes earlier captures stale. Editing claim titles, owners or Evidence links does not.
3. **The two apps are different.** Original and candidate need different origins (host or port).
4. **Paths stay inside their bounds.** Project files resolve inside the project, real path included. Case
   navigation stays on the configured app site. Evidence paths on another drive are rejected.
5. **Input is checked before any browser starts.** Schemas stay strict (`additionalProperties: false`).
   Duplicate case, step, observation and claim IDs are errors. A case file is named after its ID.
6. **Comparisons are exact.** Only listed observations are compared, without normalizing. Screenshots compare as
   exact PNG bytes. The report points to the first differing step.
7. **Browsers are always closed,** and the first failure is the one reported. A failed capture keeps the earlier
   run in `runs/history/`. JSON files are written atomically.
8. **Exit codes are a contract.** `src/cli.js` returns 0 pass, 2 changed, 3 unknown or open, 1 invalid input or
   error.
9. **Honest wording about REA.** BRK checks Evidence references; it does not authenticate them. `checks-passed`
   is not proof of equivalence. The REA evaluator stays pinned at `rea-agents@6.7.0`, and if REA rejects or
   cannot authenticate a coverage file, triage exits with an error.

## Working rules

- One topic per branch and pull request. No new dependency without a reason in the PR.
- A change in behaviour comes with a test in `tests/kit.test.js` that fails without it.
- A changed command, result, action, observation or exit code updates `README.md` in the same PR.

## Reviewing a pull request

- Check the change against the nine rules first, then look for bugs. Name the rule, the file and the line.
- Flag a behaviour change without a test, and any path where a result could become `pass` with less evidence.
- Skip style and naming, and problems that were there before the pull request.
