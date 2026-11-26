<!-- markdownlint-disable -->

# Hardening Report: fimskiy--Evil-merge-detector/v0.1.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **fimskiy--Evil-merge-detector/v0.1.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): a GitHub Actions expression is placed directly in a run: block in action.yml: `run: ${{ github.action_path }}/action/entrypoint.sh`. The template is filled in before bash parses the line, so any shell metacharacters in the path would be executed. Fix: use the runner-provided env var and quote it, e.g. `run: "$GITHUB_ACTION_PATH/action/entrypoint.sh"`.

Locations:

- `action.yml:42`

### unpinned-uses (severity: high)

A composite step in action.yml references an action by a mutable tag instead of a full 40-character commit SHA: `uses: github/codeql-action/upload-sarif@v3`. Pin it to a commit SHA, with a comment giving the tag.

Locations:

- `action.yml:53`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, unpinned-uses

**Notes:**

action.yml: replaced `run: ${{ github.action_path }}/action/entrypoint.sh` with a quoted runner env var path `"$GITHUB_ACTION_PATH/action/entrypoint.sh"` (shell: bash). Pinned github/codeql-action/upload-sarif@v3 to 74c1aea9df7c0f02e9b7bfe4a8935abf2e5e3aa6 # v3. entrypoint.sh downloads from a hardcoded upstream repo, so no mirror-ref changes needed.

