<!-- markdownlint-disable -->

# Hardening Report: fimskiy--Evil-merge-detector/v0.1.9

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **fimskiy--Evil-merge-detector/v0.1.9** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Sub-rule (a): the composite step 'Detect evil merges' puts a GitHub Actions expression straight into its run: command: `run: ${{ github.action_path }}/action/entrypoint.sh`. The expression is substituted into the shell script before bash parses it. Use the runner env var instead, quoted: `run: "$GITHUB_ACTION_PATH/action/entrypoint.sh"`.

Locations:

- `action.yml:42`

### unpinned-uses (severity: high)

A composite action step references an action by a mutable tag instead of a 40-character commit SHA: `uses: github/codeql-action/upload-sarif@v3`. Pin it to the full commit SHA, with the tag as a comment.

Locations:

- `action.yml:53`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 60c9f95..4f0d5a3 100644
--- a/action.yml
+++ b/action.yml
@@ -36,10 +36,27 @@ outputs:
 runs:
   using: composite
   steps:
     - name: Detect evil merges
       id: scan
       shell: bash
-      run: ${{ github.action_path }}/action/entrypoint.sh
+      run: '"$GITHUB_ACTION_PATH/action/entrypoint.sh"'
       env:
         INPUT_FAIL_ON: ${{ inputs.fail-on }}
         INPUT_SEVERITY: ${{ inputs.severity }}
@@ -50,6 +67,6 @@ runs:
 
     - name: Upload SARIF to Code Scanning
       if: always() && inputs.upload-sarif == 'true'
       uses: github/codeql-action/upload-sarif@v3
       with:
         sarif_file: evil-merge-results.sarif

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, unpinned-uses, prior-fix

**Notes:**

Both fixes are in action.yml. Nothing was run or tested after the edits.

- **script-injection:** the 'Detect evil merges' step no longer puts `${{ github.action_path }}` straight into its `run:` command. It now runs `"$GITHUB_ACTION_PATH/action/entrypoint.sh"` (quoted, using the runner's environment variable). The step uses bash, so this syntax works there.
- **unpinned-uses:** `github/codeql-action/upload-sarif` is pinned to commit 74c1aea9df7c0f02e9b7bfe4a8935abf2e5e3aa6, the commit `v3` currently points to, with `# v3` kept as a comment.
- **prior-fix:** the first change is the same one the previous harden made, so that change is back in place.

I also checked entrypoint.sh: it downloads the binary from the hard-coded upstream repo (fimskiy/evil-merge-detector), not from the mirror, so it needed no change.

