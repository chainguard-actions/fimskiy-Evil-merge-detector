<!-- markdownlint-disable -->

# Hardening Report: fimskiy--Evil-merge-detector/v0.1.5

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **fimskiy--Evil-merge-detector/v0.1.5** was hardened automatically. 2 finding(s) were identified and resolved across 2 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Sub-rule (a): a GitHub Actions expression is placed directly in a run: block in the composite step 'Detect evil merges'. Offending line: `run: ${{ github.action_path }}/action/entrypoint.sh`. Fix: use the shell variable instead, quoted: `run: "$GITHUB_ACTION_PATH/action/entrypoint.sh"`.

Locations:

- `action.yml:42`

### unpinned-uses (severity: high)

A composite action step points to a tag, not a full commit SHA: `uses: github/codeql-action/upload-sarif@v3`. Pin it to a 40-character commit SHA.

Locations:

- `action.yml:53`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, unpinned-uses

**Notes:**

Changed the 'Detect evil merges' step to run: '"$GITHUB_ACTION_PATH/action/entrypoint.sh"', which runs the script from the quoted env variable instead of the ${{ github.action_path }} expression (shell is bash). Pinned github/codeql-action/upload-sarif to 4bfa242aa49c5f7c6770b98670d354a7dfac05f8 # v3.

### Iteration 2

**Fixes applied:** invalid-yaml

**Notes:**

Fixed the broken 'Upload SARIF' step in action.yml. The action path was misspelled ('codeql-action/upupload-sarif', now 'codeql-action/upload-sarif'). The 'with:' key had been joined onto the end of the 'uses:' line after the '# v3' comment, and it is back on its own line. The pinned SHA 4bfa242aa49c5f7c6770b98670d354a7dfac05f8 matches the v3 tag.

