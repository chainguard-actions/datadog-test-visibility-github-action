<!-- markdownlint-disable -->

# Hardening Report: DataDog--test-visibility-github-action/v3.6.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **DataDog--test-visibility-github-action/v3.6.1** was hardened automatically. 16 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): the 'Set global envs and github path' step puts an expression straight into the run script: `echo "JOB_CHECK_RUN_ID=${{ job.check_run_id }}" >> $GITHUB_ENV`. Pass it in through an env: variable and write the quoted variable instead.

Locations:

- `action.yml:95`

### github-env-injection (severity: high)

The 'Set global envs and github path' step writes `GITHUB_ACTION_PATH` (taken from `${{ github.action_path }}`) to $GITHUB_PATH with no `printf '%s' ... | tr -d '\n\r'` step first: `echo "$GITHUB_ACTION_PATH" >> $GITHUB_PATH`. The same step also writes `${{ job.check_run_id }}` straight into $GITHUB_ENV.

Locations:

- `action.yml:96`

### github-env-injection (severity: high)

The 'Download and run configuration script' step appends the installer script's output to $GITHUB_ENV with `cat "$script_env_filepath" >> "$GITHUB_ENV"`. That output is built from workflow-controlled inputs (tracer versions, site, repository URL, auth header and so on) and is written with no sanitising and no random heredoc delimiter.

Locations:

- `action.yml:197`

### script-injection (severity: high)

Rule (b): the 'Download and run configuration script' step expands the inherited env var GITHUB_WORKSPACE without quotes, e.g. `mkdir -p $GITHUB_WORKSPACE/.datadog`, `ln -s $GITHUB_WORKSPACE/.datadog /github/workspace/.datadog` and `export DD_TRACER_FOLDER=$GITHUB_WORKSPACE/.datadog`. A composite action inherits env from the calling workflow, so these expansions should be double-quoted.

Locations:

- `action.yml:127`
- `action.yml:135`

### script-injection (severity: high)

Rule (a): the 'Propagate optional site input' step interpolates an input straight into the run script: `echo "DD_SITE=${{ inputs.site }}" >> "$GITHUB_ENV"`.

Locations:

- `action.yml:220`

### github-env-injection (severity: high)

The 'Propagate optional site input' step writes `${{ inputs.site }}` directly to $GITHUB_ENV with no newline sanitising.

Locations:

- `action.yml:220`

### script-injection (severity: high)

Rule (a): the 'Propagate optional service input' step interpolates inputs straight into the run script: `echo "DD_SERVICE=${{ inputs.service-name != '' && inputs.service-name || inputs.service }}" >> "$GITHUB_ENV"`.

Locations:

- `action.yml:226`

### github-env-injection (severity: high)

The 'Propagate optional service input' step writes inputs.service / inputs.service-name directly to $GITHUB_ENV with no newline sanitising.

Locations:

- `action.yml:226`

### script-injection (severity: high)

Rule (a): the 'Propagate API key' step interpolates inputs straight into the run script: `echo "DD_API_KEY=${{ inputs.api-key != '' && inputs.api-key || inputs.api_key }}" >> "$GITHUB_ENV"`.

Locations:

- `action.yml:231`

### github-env-injection (severity: high)

The 'Propagate API key' step writes inputs.api-key / inputs.api_key directly to $GITHUB_ENV with no newline sanitising.

Locations:

- `action.yml:231`

### script-injection (severity: high)

Rule (a): the 'Print summary' step interpolates an input straight into the run script: `if [ "${{ inputs.print-github-step-summary }}" == "false" ]; then`.

Locations:

- `action.yml:266`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.site }}" appears directly in run: block of step "Propagate optional site input to environment variable"; move to env: map

Locations:

- `action.yml:219`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.service-name != '' && inputs.service-name || inputs.service }}" appears directly in run: block of step "Propagate optional service input to environment variable"; move to env: map

Locations:

- `action.yml:225`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.api-key != '' && inputs.api-key || inputs.api_key }}" appears directly in run: block of step "Propagate API key from input to environment variables and set provider"; move to env: map

Locations:

- `action.yml:230`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.print-github-step-summary }}" appears directly in run: block of step "Print summary"; move to env: map

Locations:

- `action.yml:264`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 93a79df..40a7f56 100644
--- a/action.yml
+++ b/action.yml
@@ -88,14 +88,17 @@ inputs:
 runs:
   using: 'composite'
   steps:
     - name: Set global envs and github path
       run: |
         echo "INSTALLATION_SCRIPT_URL=$INSTALLATION_SCRIPT_URL" >> $GITHUB_ENV
         echo "INSTALLATION_SCRIPT_CHECKSUM=$INSTALLATION_SCRIPT_CHECKSUM" >> $GITHUB_ENV
-        echo "JOB_CHECK_RUN_ID=${{ job.check_run_id }}" >> $GITHUB_ENV
-        echo "$GITHUB_ACTION_PATH" >> $GITHUB_PATH
+        safe_check_run_id=$(printf '%s' "$JOB_CHECK_RUN_ID_VALUE" | tr -d '\n\r')
+        echo "JOB_CHECK_RUN_ID=$safe_check_run_id" >> "$GITHUB_ENV"
+        safe_action_path=$(printf '%s' "$GITHUB_ACTION_PATH" | tr -d '\n\r')
+        echo "$safe_action_path" >> "$GITHUB_PATH"
       shell: bash
       env:
+        JOB_CHECK_RUN_ID_VALUE: ${{ job.check_run_id }}
         INSTALLATION_SCRIPT_URL: https://install.datadoghq.com/scripts/install_test_visibility_v18.sh
         INSTALLATION_SCRIPT_CHECKSUM: 02f2ca552176a99d5d6dc4b7fd7a18bd66ffd98d67b3de2be7c705ff62a057eb
         GITHUB_ACTION_PATH: ${{ github.action_path }}
@@ -106,9 +109,15 @@ runs:
       shell: bash
       run: |
         echo "TAR_OPTIONS=--skip-old-files" >> $GITHUB_ENV
-        echo "GOMODCACHE_PATH=$(go env GOMODCACHE)" >> $GITHUB_OUTPUT
-        echo "GOCACHE_PATH=$(go env GOCACHE)" >> $GITHUB_OUTPUT
-        echo "GOVERSION=$(go env GOVERSION)" >> $GITHUB_OUTPUT
+        raw_gomodcache="$(go env GOMODCACHE)" || true
+        raw_gocache="$(go env GOCACHE)" || true
+        raw_goversion="$(go env GOVERSION)" || true
+        safe_gomodcache=$(printf '%s' "$raw_gomodcache" | tr -d '\n\r')
+        safe_gocache=$(printf '%s' "$raw_gocache" | tr -d '\n\r')
+        safe_goversion=$(printf '%s' "$raw_goversion" | tr -d '\n\r')
+        echo "GOMODCACHE_PATH=$safe_gomodcache" >> "$GITHUB_OUTPUT"
+        echo "GOCACHE_PATH=$safe_gocache" >> "$GITHUB_OUTPUT"
+        echo "GOVERSION=$safe_goversion" >> "$GITHUB_OUTPUT"
 
     - name: Go cache
       uses: actions/cache@0057852bfaa89a56745cba8c7296529d2fc39830 # v4.3.0 v4
@@ -216,20 +225,29 @@ runs:
     - name: Propagate optional site input to environment variable
       if: "${{ inputs.site != '' }}"
       run: |
-        echo "DD_SITE=${{ inputs.site }}" >> "$GITHUB_ENV"
+        safe_site=$(printf '%s' "$INPUT_SITE" | tr -d '\n\r')
+        echo "DD_SITE=$safe_site" >> "$GITHUB_ENV"
       shell: bash
+      env:
+        INPUT_SITE: ${{ inputs.site }}
 
     - name: Propagate optional service input to environment variable
       if: "${{ inputs.service != '' || inputs.service-name != '' }}"
       run: |
-        echo "DD_SERVICE=${{ inputs.service-name != '' && inputs.service-name || inputs.service }}" >> "$GITHUB_ENV"
+        safe_service=$(printf '%s' "$INPUT_SERVICE" | tr -d '\n\r')
+        echo "DD_SERVICE=$safe_service" >> "$GITHUB_ENV"
       shell: bash
+      env:
+        INPUT_SERVICE: ${{ inputs.service-name != '' && inputs.service-name || inputs.service }}
 
     - name: Propagate API key from input to environment variables and set provider
       run: |
-        echo "DD_API_KEY=${{ inputs.api-key != '' && inputs.api-key || inputs.api_key }}" >> "$GITHUB_ENV"
+        safe_api_key=$(printf '%s' "$INPUT_API_KEY" | tr -d '\n\r')
+        echo "DD_API_KEY=$safe_api_key" >> "$GITHUB_ENV"
         echo "DD_CIVISIBILITY_AUTO_INSTRUMENTATION_PROVIDER=github" >> "$GITHUB_ENV"
       shell: bash
+      env:
+        INPUT_API_KEY: ${{ inputs.api-key != '' && inputs.api-key || inputs.api_key }}
 
     - name: Print summary
       run: |
@@ -261,8 +279,10 @@ runs:
         fi
         echo "---" >> $GITHUB_STEP_SUMMARY
 
-        if [ "${{ inputs.print-github-step-summary }}" == "false" ]; then
+        if [ "$INPUT_PRINT_GITHUB_STEP_SUMMARY" == "false" ]; then
           cat $GITHUB_STEP_SUMMARY
           rm -f $GITHUB_STEP_SUMMARY
         fi
       shell: bash
+      env:
+        INPUT_PRINT_GITHUB_STEP_SUMMARY: ${{ inputs.print-github-step-summary }}

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, github-env-injection, static-inline-injection, prior-fix

**Notes:**

I fixed every finding in action.yml. All ${{ }} expressions (job.check_run_id, inputs.site, the service/service-name pair, the api-key/api_key pair, print-github-step-summary) now come in through each step's env: block. Values written to GITHUB_ENV and GITHUB_PATH have newlines stripped with printf '%s' | tr -d '\n\r' first. I re-applied the previous harden's Go cache step change: the 'go env' output is captured with '|| true' to keep upstream's behaviour and has newlines stripped before going to GITHUB_OUTPUT. GITHUB_WORKSPACE and the other unquoted variables (script_filepath, GITHUB_STEP_SUMMARY) are now double-quoted. The installer's output is no longer appended to GITHUB_ENV with cat. Each NAME=VALUE line is now written with its own random delimiter from /dev/urandom. A NAME<<DELIM multi-line block keeps its lines but gets a new random delimiter. Blank lines are skipped. Any other line, or a block that never ends, stops the step with an error; the runner would also have rejected that output. Nothing was run or tested.

