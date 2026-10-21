<!-- markdownlint-disable -->

# Hardening Report: fimskiy--Evil-merge-detector/v0.1.9

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **fimskiy--Evil-merge-detector/v0.1.9** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Sub-rule (a): a GitHub Actions expression is placed directly inside a run: block. Offending line: `run: ${{ github.action_path }}/action/entrypoint.sh`. Fix: use the $GITHUB_ACTION_PATH env var in double quotes instead: `run: "$GITHUB_ACTION_PATH/action/entrypoint.sh"`.

Locations:

- `action.yml:41`

### unpinned-uses (severity: high)

A composite step points to a tag, not a full commit SHA: `uses: github/codeql-action/upload-sarif@v3`. Fix: pin it to a 40-character commit SHA.

Locations:

- `action.yml:53`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, unpinned-uses

**Notes:**

I changed one step and one action reference in action.yml. I haven't run the action to test either change.

1. **Script injection:** The step that ran `${{ github.action_path }}/action/entrypoint.sh` now runs `"$GITHUB_ACTION_PATH/action/entrypoint.sh"`. The step uses `shell: bash`, so this way of reading the variable works there. The double-quoted path is wrapped in single quotes so the YAML file reads it as plain text.
2. **Unpinned action:** `github/codeql-action/upload-sarif@v3` now points to commit `4bfa242aa49c5f7c6770b98670d354a7dfac05f8`, which is the commit the `v3` tag resolved to when I looked it up. A `# v3` comment marks which version it is.

