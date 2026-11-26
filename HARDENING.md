<!-- markdownlint-disable -->

# Hardening Report: fimskiy--Evil-merge-detector/v0.1.9

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **fimskiy--Evil-merge-detector/v0.1.9** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): A GitHub Actions expression is put straight into the composite step's run: script: `run: ${{ github.action_path }}/action/entrypoint.sh`. The value is substituted into the script before bash parses it. Fix: use the env var instead and quote it: `run: "$GITHUB_ACTION_PATH/action/entrypoint.sh"`.

Locations:

- `action.yml:42`

### unpinned-uses (severity: high)

The composite action step uses a mutable tag instead of a full 40-character commit SHA: `uses: github/codeql-action/upload-sarif@v3`.

Locations:

- `action.yml:53`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, unpinned-uses

**Notes:**

Changed the scan step's run line in action.yml so it uses the quoted env var "$GITHUB_ACTION_PATH/action/entrypoint.sh" instead of the inline ${{ github.action_path }} expression. Pinned github/codeql-action/upload-sarif to the full commit SHA 74c1aea9df7c0f02e9b7bfe4a8935abf2e5e3aa6, kept the tag as a '# v3' comment, and looked up the SHA with lookup_action_sha. I read the first part of entrypoint.sh and searched the rest: it downloads releases from the fixed upstream repo fimskiy/evil-merge-detector and never reads the mirror's ref or repository, so it needed no change. Nothing was run to test the changes.

