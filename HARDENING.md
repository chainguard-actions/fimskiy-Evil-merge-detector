<!-- markdownlint-disable -->

# Hardening Report: fimskiy--Evil-merge-detector/v0.1.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **fimskiy--Evil-merge-detector/v0.1.0** was hardened automatically. 2 finding(s) were identified and resolved across 2 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Sub-rule (a): the 'Detect evil merges' step puts an expression directly in its run: command: `run: ${{ github.action_path }}/action/entrypoint.sh`. The expression is filled in before the shell runs. To fix it, use "$GITHUB_ACTION_PATH/action/entrypoint.sh" instead.

Locations:

- `action.yml:41`

### unpinned-uses (severity: high)

A composite step refers to an action by a tag, not a full commit SHA: `uses: github/codeql-action/upload-sarif@v3`.

Locations:

- `action.yml:53`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, unpinned-uses

**Notes:**

Replaced the inline ${{ github.action_path }} in run: with the quoted "$GITHUB_ACTION_PATH/action/entrypoint.sh" (shell: bash). Pinned github/codeql-action/upload-sarif to 4bfa242aa49c5f7c6770b98670d354a7dfac05f8 # v3.

### Iteration 2

**Fixes applied:** script-injection

**Notes:**

In action.yml, replaced `run: ${{ github.action_path }}/action/entrypoint.sh` with `run: '"$GITHUB_ACTION_PATH/action/entrypoint.sh"'` (shell: bash). The script is still invoked directly, the same way as upstream.

