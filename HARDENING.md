<!-- markdownlint-disable -->

# Hardening Report: fimskiy--Evil-merge-detector/v0.1.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **fimskiy--Evil-merge-detector/v0.1.0** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a), direct expression interpolation: the composite step 'Detect evil merges' puts a GitHub Actions expression straight into its run: line: `run: ${{ github.action_path }}/action/entrypoint.sh`. The expression is filled in before the shell parses the line, so its value is read as shell code. Fix: use the runner-provided env var, quoted: `run: "$GITHUB_ACTION_PATH/action/entrypoint.sh"`.

Locations:

- `action.yml:42`

### unpinned-uses (severity: high)

action.yml has a uses: reference pinned to a tag instead of a 40-character commit SHA: `uses: github/codeql-action/upload-sarif@v3`. Pin it to a full commit SHA, with the tag in a comment.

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

action.yml: replaced the inline ${{ github.action_path }} in run: with the quoted runner env var '"$GITHUB_ACTION_PATH/action/entrypoint.sh"', the same fix the previous harden applied. Pinned github/codeql-action/upload-sarif to 74c1aea9df7c0f02e9b7bfe4a8935abf2e5e3aa6 (v3). entrypoint.sh downloads binaries from upstream's fixed releases URL and never uses the action's own ref, so it was left unchanged.

