<!-- markdownlint-disable -->

# Hardening Report: openfga--action-openfga-test/v0.1.2

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **openfga--action-openfga-test/v0.1.2** was hardened automatically. 11 finding(s) were identified and resolved across 2 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): The 'Run OpenFGA CLI' step puts ${{ inputs.* }} expressions straight into the run: script. Examples: `if [[ -z "${{ inputs.fga_server_url }}" ]]`, `fga_token="${{ inputs.fga_api_token }}"`, `--api-url "${{ inputs.fga_server_url }}"`, `--store-id "${{ inputs.fga_server_store_id }}"` and `done < <(find ${{ inputs.test_path }} -name "${{ inputs.test_files_pattern }}" -print0)`. The test_path one is not even quoted. Rule (b) is also broken: values that come from inputs are expanded without quotes, as in `${fga_token:+--api-token ${fga_token}}` and `yq 'del(.model_file, .model)' ${test_file} > ${test_file_without_model}` (test_file comes from the input-controlled find path). Fix: pass each input through an env: variable and wrap every expansion in double quotes.

Locations:

- `action.yml:47`
- `action.yml:52`
- `action.yml:57`
- `action.yml:65`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.fga_server_url }}" appears directly in run: block of step "Run OpenFGA CLI"; move to env: map

Locations:

- `action.yml:52`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.fga_server_url }}" appears directly in run: block of step "Run OpenFGA CLI"; move to env: map

Locations:

- `action.yml:56`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.fga_api_token }}" appears directly in run: block of step "Run OpenFGA CLI"; move to env: map

Locations:

- `action.yml:57`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.fga_server_url }}" appears directly in run: block of step "Run OpenFGA CLI"; move to env: map

Locations:

- `action.yml:62`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.fga_server_store_id }}" appears directly in run: block of step "Run OpenFGA CLI"; move to env: map

Locations:

- `action.yml:63`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.test_path }}" appears directly in run: block of step "Run OpenFGA CLI"; move to env: map

Locations:

- `action.yml:68`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.test_files_pattern }}" appears directly in run: block of step "Run OpenFGA CLI"; move to env: map

Locations:

- `action.yml:68`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.test_path }}" appears directly in run: block of step "Run OpenFGA CLI"; move to env: map

Locations:

- `action.yml:71`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.test_files_pattern }}" appears directly in run: block of step "Run OpenFGA CLI"; move to env: map

Locations:

- `action.yml:71`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index b08b178..1243415 100644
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
@@ -29,45 +28,50 @@ inputs:
     description: 'Version tag of openfga/cli to use'
     required: false
     default: latest
-
 runs:
   using: composite
   steps:
     - name: Install OpenFGA CLI
       uses: jaxxstorm/action-install-gh-release@6096f2a2bbfee498ced520b6922ac2c06e990ed2 # v2.1.0
       with:
         repo: openfga/cli
         tag: ${{ inputs.fga_cli_version }}
         cache: enable
     - uses: chrisdickinson/setup-yq@3d931309f27270ebbafd53f2daee773a82ea1822 # v1.0.0
       with:
         yq-version: v4.25.3
     - name: Run OpenFGA CLI
       shell: bash
-      run: |
+      env:
+        INPUT_FGA_SERVER_URL: ${{ inputs.fga_server_url }}
+        INPUT_FGA_API_TOKEN: ${{ inputs.fga_api_token }}
+        INPUT_FGA_SERVER_STORE_ID: ${{ inputs.fga_server_store_id }}
+        INPUT_TEST_PATH: ${{ inputs.test_path }}
+        INPUT_TEST_FILES_PATTERN: ${{ inputs.test_files_pattern }}
+      run: |-
         while IFS= read -r -d '' test_file
         do
           ((test_files_count+=1))
-        
-          if [[ -z "${{ inputs.fga_server_url }}" ]]; then
+
+          if [[ -z "$INPUT_FGA_SERVER_URL" ]]; then
             echo "Running FGA test file ${test_file}"
             fga model test --tests "${test_file}"
           else
-            echo "Running FGA test file ${test_file} against OpenFGA server ${{ inputs.fga_server_url }}"
-            fga_token="${{ inputs.fga_api_token }}"
+            echo "Running FGA test file ${test_file} against OpenFGA server $INPUT_FGA_SERVER_URL"
+            fga_token="$INPUT_FGA_API_TOKEN"
             test_file_without_model=mktemp
-            yq 'del(.model_file, .model)' ${test_file} > ${test_file_without_model}
+            yq 'del(.model_file, .model)' "${test_file}" > "${test_file_without_model}"
             fga model test \
               ${fga_server_opts} \
-              --api-url "${{ inputs.fga_server_url }}" \
-              --store-id "${{ inputs.fga_server_store_id }}" \
-              ${fga_token:+--api-token ${fga_token}} \
+              --api-url "$INPUT_FGA_SERVER_URL" \
+              --store-id "$INPUT_FGA_SERVER_STORE_ID" \
+              ${fga_token:+--api-token "$fga_token"} \
               --tests "${test_file_without_model}"
           fi
-        
-        done <   <(find ${{ inputs.test_path }} -name "${{ inputs.test_files_pattern }}" -print0)
-        
+
+        done <   <(find "$INPUT_TEST_PATH" -name "$INPUT_TEST_FILES_PATTERN" -print0)
+
         if [[ ${test_files_count} -eq 0 ]]; then
-          echo "No FGA test file found for path '${{ inputs.test_path }}' and pattern '${{ inputs.test_files_pattern }}'"
+          echo "No FGA test file found for path '$INPUT_TEST_PATH' and pattern '$INPUT_TEST_FILES_PATTERN'"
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

Moved all ${{ inputs.* }} expressions in the 'Run OpenFGA CLI' step to env vars (INPUT_FGA_SERVER_URL, INPUT_FGA_API_TOKEN, INPUT_FGA_SERVER_STORE_ID, INPUT_TEST_PATH, INPUT_TEST_FILES_PATTERN); quoted test_file/test_file_without_model expansions and the api token value (${fga_token:+--api-token "$fga_token"} keeps flag/value as separate words). Re-applies the previous harden's changes. Uses were already pinned.

### Iteration 2

**Fixes applied:** script-injection

**Notes:**

Removed the unquoted `${fga_server_opts}` argument from the `fga model test` command in the 'Run OpenFGA CLI' step. The script never sets this variable, so all it could do was let a value from the calling workflow's environment inject extra CLI arguments. Without that, the command works the same as before.

