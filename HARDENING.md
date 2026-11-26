<!-- markdownlint-disable -->

# Hardening Report: fimskiy--Evil-merge-detector/v0.1.5

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **fimskiy--Evil-merge-detector/v0.1.5** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): a GitHub Actions expression is placed directly in a run: block in the composite step 'Detect evil merges': `run: ${{ github.action_path }}/action/entrypoint.sh`. The runner pastes this value into the script before bash parses it. Use the environment variable instead, quoted: `run: "$GITHUB_ACTION_PATH/action/entrypoint.sh"`.

Locations:

- `action.yml:42`

### unpinned-uses (severity: high)

This uses: reference points to a mutable tag, not a full 40-character commit SHA: `uses: github/codeql-action/upload-sarif@v3`. Pin it to a commit SHA and keep the version in a comment.

Locations:

- `action.yml:54`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, unpinned-uses

**Notes:**

script-injection: the 'Detect evil merges' step no longer pastes ${{ github.action_path }} into its run: line. It now runs '"$GITHUB_ACTION_PATH/action/entrypoint.sh"' (shell: bash). The single quotes are only YAML quoting, so bash gets the double-quoted path. unpinned-uses: github/codeql-action/upload-sarif@v3 is now pinned to commit 74c1aea9df7c0f02e9b7bfe4a8935abf2e5e3aa6, with '# v3' kept as a comment. I also looked at the start of entrypoint.sh: it downloads the evilmerge binary from the hardcoded upstream repo fimskiy/evil-merge-detector, not from the action's own (mirror) repository, so the mirror doesn't affect it. I didn't read the rest of the script. Nothing was run to test these changes.

