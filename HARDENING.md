<!-- markdownlint-disable -->

# Hardening Report: fimskiy--Evil-merge-detector/v0.1.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **fimskiy--Evil-merge-detector/v0.1.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a) violation: A ${{ }} expression is interpolated directly inside a `run:` shell command string. The step uses `run: ${{ github.action_path }}/action/entrypoint.sh`, which embeds the `github.action_path` context value directly into the shell command before the shell ever sees it. Any `${{ ... }}` expression inside a `run:` block is a script-injection risk regardless of which context it reads from, as the value flows through YAML template substitution before shell quoting can apply. The safe alternative is to use the pre-set environment variable `$GITHUB_ACTION_PATH` instead.

Locations:

- `action.yml:43`

### unpinned-uses (severity: high)

The composite action step references `github/codeql-action/upload-sarif@v3`, which uses a mutable version tag (`@v3`) rather than a pinned 40-character commit SHA. A mutable tag can be silently updated to point to different (potentially malicious) code, enabling supply-chain attacks. It should be pinned to a full SHA, e.g. `github/codeql-action/upload-sarif@<40-char-sha> # v3`.

Locations:

- `action.yml:52`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, unpinned-uses

**Notes:**

Fixed two findings in hardened/action/action.yml: (1) script-injection on line 43 — replaced `${{ github.action_path }}/action/entrypoint.sh` with `$GITHUB_ACTION_PATH/action/entrypoint.sh` to use the pre-set environment variable instead of a YAML template expression; (2) unpinned-uses on line 52 — pinned `github/codeql-action/upload-sarif@v3` to the full commit SHA `ce5e7eeac396d720fe2d802714996c8ce561e311` with the original tag preserved as a comment.

