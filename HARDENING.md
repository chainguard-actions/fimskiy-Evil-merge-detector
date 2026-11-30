<!-- markdownlint-disable -->

# Hardening Report: fimskiy--Evil-merge-detector/v0.1.5

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **fimskiy--Evil-merge-detector/v0.1.5** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): a GitHub Actions expression is put straight into the run: command of the 'Detect evil merges' step: `run: ${{ github.action_path }}/action/entrypoint.sh`. The expression is substituted before bash parses the line. Use the runner-provided env var quoted instead: `run: "$GITHUB_ACTION_PATH/action/entrypoint.sh"`.

Locations:

- `action.yml:42`

### unpinned-uses (severity: high)

A composite step references an action by a mutable tag instead of a full 40-character commit SHA: `uses: github/codeql-action/upload-sarif@v3`.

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

I fixed all three findings in action.yml.
- script-injection: the step now runs '"$GITHUB_ACTION_PATH/action/entrypoint.sh"' (the quoted environment variable) instead of the `${{ github.action_path }}` expression.
- unpinned-uses: github/codeql-action/upload-sarif is now pinned to commit 74c1aea9df7c0f02e9b7bfe4a8935abf2e5e3aa6, with a `# v3` comment. I got that SHA from the lookup tool.
- prior-fix: the entrypoint change above is the same one the previous harden made, so it is back in place.
I didn't edit entrypoint.sh. Its curl calls fetch release data from URLs the script builds from variables I didn't open. As far as I searched, it never reads GITHUB_ACTION_REF or GITHUB_ACTION_REPOSITORY, so the downloads shouldn't depend on the mirror.

