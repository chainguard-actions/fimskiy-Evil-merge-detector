<!-- markdownlint-disable -->

# Hardening Report: fimskiy--Evil-merge-detector/v0.1.5

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **fimskiy--Evil-merge-detector/v0.1.5** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Sub-rule (a): A ${{ }} expression is directly interpolated inside a run: shell command string. The line `run: ${{ github.action_path }}/action/entrypoint.sh` embeds the github.action_path context value directly into the shell command before the shell ever sees it. Per the check rules, any ${{ ... }} expression inside a run: block is a script-injection finding regardless of which context it reads from.

Locations:

- `action.yml:36`

### unpinned-uses (severity: high)

The step `uses: github/codeql-action/upload-sarif@v3` references a mutable version tag (@v3) rather than a pinned 40-character hex commit SHA. This means the action could be silently updated to a different (potentially malicious) version without any change to this file, creating a supply-chain risk.

Locations:

- `action.yml:50`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, unpinned-uses

**Notes:**

Fixed two findings in hardened/action/action.yml: (1) script-injection on line 36 — moved `${{ github.action_path }}` into the step's env block as ACTION_PATH and changed the run command to `"$ACTION_PATH/action/entrypoint.sh"`; (2) unpinned-uses on line 50 — pinned `github/codeql-action/upload-sarif@v3` to the full commit SHA `@ce5e7eeac396d720fe2d802714996c8ce561e311 # v3`.

