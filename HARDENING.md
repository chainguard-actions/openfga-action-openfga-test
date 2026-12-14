<!-- markdownlint-disable -->

# Hardening Report: openfga--action-openfga-test/v0.1.3

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **openfga--action-openfga-test/v0.1.3** was hardened automatically. 11 finding(s) were identified and resolved across 2 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): the 'Run OpenFGA CLI' composite step puts GitHub expressions straight into its run: script, so YAML substitution happens before bash parses anything. Offending lines: `if [[ -z "${{ inputs.fga_server_url }}" ]]; then` (line 63); `echo "Running FGA test file ${test_file} against OpenFGA server ${{ inputs.fga_server_url }}"` (line 67); `fga_token="${{ inputs.fga_api_token }}"` (line 68); `--api-url "${{ inputs.fga_server_url }}"` (line 77); `--store-id "${{ inputs.fga_server_store_id }}"` (line 78); `done <   <(find ${{ inputs.test_path }} -name "${{ inputs.test_files_pattern }}" -print0)` (line 85, also unquoted); `echo "No FGA test file found for path '${{ inputs.test_path }}' and pattern '${{ inputs.test_files_pattern }}'"` (line 88). Fix: move each input into the step's env: block (FGA_SERVER_URL, FGA_SERVER_STORE_ID, FGA_API_TOKEN, TEST_PATH, TEST_FILES_PATTERN) and reference it in double quotes. Rule (b): `${fga_token:+--api-token ${fga_token}}` (line 79) expands the input-derived token unquoted. Use `${fga_token:+--api-token "$fga_token"}` instead. `${fga_server_opts}` (line 76) is never set in the script, so the calling workflow's environment controls it, and it is expanded unquoted.

Locations:

- `action.yml:63`
- `action.yml:67`
- `action.yml:68`
- `action.yml:76`
- `action.yml:77`
- `action.yml:78`
- `action.yml:79`
- `action.yml:85`
- `action.yml:88`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.fga_server_url }}" appears directly in run: block of step "Run OpenFGA CLI"; move to env: map

Locations:

- `action.yml:63`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.fga_server_url }}" appears directly in run: block of step "Run OpenFGA CLI"; move to env: map

Locations:

- `action.yml:67`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.fga_api_token }}" appears directly in run: block of step "Run OpenFGA CLI"; move to env: map

Locations:

- `action.yml:68`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.fga_server_url }}" appears directly in run: block of step "Run OpenFGA CLI"; move to env: map

Locations:

- `action.yml:77`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.fga_server_store_id }}" appears directly in run: block of step "Run OpenFGA CLI"; move to env: map

Locations:

- `action.yml:78`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.test_path }}" appears directly in run: block of step "Run OpenFGA CLI"; move to env: map

Locations:

- `action.yml:85`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.test_files_pattern }}" appears directly in run: block of step "Run OpenFGA CLI"; move to env: map

Locations:

- `action.yml:85`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.test_path }}" appears directly in run: block of step "Run OpenFGA CLI"; move to env: map

Locations:

- `action.yml:88`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.test_files_pattern }}" appears directly in run: block of step "Run OpenFGA CLI"; move to env: map

Locations:

- `action.yml:88`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 2475b2a..013c88d 100644
--- a/action.yml
+++ b/action.yml
@@ -3,7 +3,6 @@ description: 'Github Action for testing your OpenFGA Authorization Model'
 branding:
   icon: 'align-center'
   color: 'green'
-
 inputs:
   test_path:
     description: 'Path to the test file or folder'
@@ -33,58 +32,61 @@ inputs:
     description: 'Enable OpenFGA cli --allow-external-files flag.'
     required: false
     default: false
-
 runs:
   using: composite
   steps:
     - name: Install OpenFGA CLI
       uses: jaxxstorm/action-install-gh-release@25e24d2d23ae098373794ef1d6faecb48ee52da8 # v3.0.0
       with:
         repo: openfga/cli
         tag: ${{ inputs.fga_cli_version }}
         cache: enable
     - uses: chrisdickinson/setup-yq@3d931309f27270ebbafd53f2daee773a82ea1822 # v1.0.0
       with:
         yq-version: v4.25.3
     - name: Run OpenFGA CLI
       shell: bash
       env:
         FGA_CLI_ALLOW_EXTERNAL_FILES: ${{ inputs.fga_cli_allow_external_files }}
-      run: |
+        FGA_SERVER_URL: ${{ inputs.fga_server_url }}
+        FGA_SERVER_STORE_ID: ${{ inputs.fga_server_store_id }}
+        FGA_API_TOKEN: ${{ inputs.fga_api_token }}
+        TEST_PATH: ${{ inputs.test_path }}
+        TEST_FILES_PATTERN: ${{ inputs.test_files_pattern }}
+      run: |-
         while IFS= read -r -d '' test_file
         do
           ((test_files_count+=1))
-        
+
           allow_external_files=""
           if [[ "$FGA_CLI_ALLOW_EXTERNAL_FILES" == "true" ]]; then
             allow_external_files="--allow-external-files"
           fi
 
-          if [[ -z "${{ inputs.fga_server_url }}" ]]; then
+          if [[ -z "$FGA_SERVER_URL" ]]; then
             echo "Running FGA test file ${test_file}"
-            fga model test ${allow_external_files} --tests "${test_file}"
+            fga model test ${allow_external_files:+"$allow_external_files"} --tests "${test_file}"
           else
-            echo "Running FGA test file ${test_file} against OpenFGA server ${{ inputs.fga_server_url }}"
-            fga_token="${{ inputs.fga_api_token }}"
+            echo "Running FGA test file ${test_file} against OpenFGA server $FGA_SERVER_URL"
+            fga_token="$FGA_API_TOKEN"
             test_file_dir=$(dirname -- "${test_file}")
             test_file_base=$(basename -- "${test_file}")
             test_file_without_model=$(mktemp -- "${test_file_dir}/${test_file_base}.XXXXXX")
             trap 'rm -f "${test_file_without_model}"' EXIT
             yq 'del(.model_file, .model)' -- "${test_file}" > "${test_file_without_model}"
             fga model test \
-              ${allow_external_files} \
-              ${fga_server_opts} \
-              --api-url "${{ inputs.fga_server_url }}" \
-              --store-id "${{ inputs.fga_server_store_id }}" \
-              ${fga_token:+--api-token ${fga_token}} \
+              ${allow_external_files:+"$allow_external_files"} \
+              --api-url "$FGA_SERVER_URL" \
+              --store-id "$FGA_SERVER_STORE_ID" \
+              ${fga_token:+--api-token "$fga_token"} \
               --tests "${test_file_without_model}"
             rm -f "${test_file_without_model}"
             trap - EXIT
           fi
-        
-        done <   <(find ${{ inputs.test_path }} -name "${{ inputs.test_files_pattern }}" -print0)
-        
+
+        done <   <(find "$TEST_PATH" -name "$TEST_FILES_PATTERN" -print0)
+
         if [[ ${test_files_count} -eq 0 ]]; then
-          echo "No FGA test file found for path '${{ inputs.test_path }}' and pattern '${{ inputs.test_files_pattern }}'"
+          echo "No FGA test file found for path '$TEST_PATH' and pattern '$TEST_FILES_PATTERN'"
           exit 1
-        fi
\ No newline at end of file
+        fi

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, static-inline-injection, prior-fix

**Notes:**

Moved all inputs (fga_server_url, fga_server_store_id, fga_api_token, test_path, test_files_pattern) out of the 'Run OpenFGA CLI' run script and into env: as FGA_SERVER_URL, FGA_SERVER_STORE_ID, FGA_API_TOKEN, TEST_PATH and TEST_FILES_PATTERN. Each one is now referenced in double quotes. The token is passed as ${fga_token:+--api-token "$fga_token"}, so it stays one quoted argument and drops out when empty. The optional --allow-external-files flag uses the same ${:+} pattern. I removed the ${fga_server_opts} expansion: the script never sets it, so it could only come from the calling workflow's environment, unquoted. The previous harden made the same change, so this re-applies its patch. One behaviour change: test_path is now quoted, so a value with spaces is treated as one path rather than split into several (it is documented as a single path).

### Iteration 1

**Fixes applied:** publish-gate

**Notes:**

I put upstream's unquoted $allow_external_files back in both 'fga model test' calls in action.yml (lines 70 and 80), replacing the quoted ${allow_external_files:+"$allow_external_files"} form the publish check rejected. This is not an injection risk. The variable only ever holds the fixed text '--allow-external-files' or nothing, and an unquoted expansion splits the value into words without running anything. I added a shellcheck disable comment (SC2086) on the first call. Nothing else changed, and I haven't re-run the publish checks.

