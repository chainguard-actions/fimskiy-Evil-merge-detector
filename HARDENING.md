<!-- markdownlint-disable -->

# Hardening Report: fimskiy--Evil-merge-detector/v0.1.9

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **fimskiy--Evil-merge-detector/v0.1.9** was hardened automatically. 2 finding(s) were identified and resolved across 2 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Sub-rule (a): A ${{ }} expression is directly interpolated inside a run: shell command string. The step uses `run: ${{ github.action_path }}/action/entrypoint.sh`, which injects the github.action_path context value directly into the shell command before the shell ever sees it. Per the check rules, ANY ${{ ... }} expression inside a run: block is a script-injection finding regardless of which context it reads from.

Locations:

- `action.yml:44`

### unpinned-uses (severity: high)

The action references `github/codeql-action/upload-sarif@v3`, which is pinned to a mutable version tag (`@v3`) rather than an immutable 40-character commit SHA. This exposes the action to supply-chain attacks if the tag is moved or the upstream repository is compromised. It should be pinned to a full SHA, e.g. `github/codeql-action/upload-sarif@<40-char-sha> # v3`.

Locations:

- `action.yml:52`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, unpinned-uses

**Notes:**

Fixed two findings in hardened/action/action.yml:
1. script-injection (line 44): Moved `${{ github.action_path }}` out of the `run:` shell string into an env var `ACTION_PATH: ${{ github.action_path }}`, then referenced it as `$ACTION_PATH/action/entrypoint.sh` in the run command.
2. unpinned-uses (line 52): Pinned `github/codeql-action/upload-sarif@v3` to the full commit SHA `@ce5e7eeac396d720fe2d802714996c8ce561e311 # v3`.

### Iteration 2

**Fixes applied:** script-injection

**Notes:**

Fixed the unquoted $ACTION_PATH expansion in the 'Detect evil merges' step's run: block. Changed the YAML string from double-quoted `"$ACTION_PATH/action/entrypoint.sh"` (where the double-quotes are YAML delimiters, leaving the shell expansion unquoted) to single-quoted `'"$ACTION_PATH/action/entrypoint.sh"'` (where the YAML single-quotes are the YAML delimiters, and the double-quotes become literal shell quotes protecting the $ACTION_PATH expansion).

