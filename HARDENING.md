<!-- markdownlint-disable -->

# Hardening Report: DataDog--test-visibility-github-action/v3.6.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **DataDog--test-visibility-github-action/v3.6.1** was hardened automatically. 14 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): step 'Set global envs and github path' puts an expression straight into the run: script: `echo "JOB_CHECK_RUN_ID=${{ job.check_run_id }}" >> $GITHUB_ENV`. Pass it in through env: and quote it.

Locations:

- `action.yml:95`

### github-env-injection (severity: high)

Step 'Set global envs and github path' writes `${{ job.check_run_id }}` to $GITHUB_ENV, and writes GITHUB_ACTION_PATH (set from `${{ github.action_path }}` in the step's env) to $GITHUB_PATH with `echo "$GITHUB_ACTION_PATH" >> $GITHUB_PATH`. Neither value goes through `printf '%s' ... | tr -d '\n\r'` first.

Locations:

- `action.yml:95`
- `action.yml:96`

### github-env-injection (severity: high)

Step 'Get Go cache directories' writes the output of `go env GOMODCACHE`, `go env GOCACHE` and `go env GOVERSION` to $GITHUB_OUTPUT without stripping newlines. Those values come from env inherited from the calling workflow (GOMODCACHE, GOCACHE, GOENV, GOFLAGS, etc.), not from a literal set in the same script. Run each through `printf '%s' ... | tr -d '\n\r'` before the write.

Locations:

- `action.yml:109`
- `action.yml:110`
- `action.yml:111`

### script-injection (severity: high)

Rule (a): step 'Propagate optional site input to environment variable' puts an input straight into the run: script: `echo "DD_SITE=${{ inputs.site }}" >> "$GITHUB_ENV"`.

Locations:

- `action.yml:219`

### github-env-injection (severity: high)

Step 'Propagate optional site input to environment variable' writes `${{ inputs.site }}` to $GITHUB_ENV without sanitizing it. A newline in the input could inject extra env vars such as BASH_ENV or LD_PRELOAD.

Locations:

- `action.yml:219`

### script-injection (severity: high)

Rule (a): step 'Propagate optional service input to environment variable' puts inputs straight into the run: script: `echo "DD_SERVICE=${{ inputs.service-name != '' && inputs.service-name || inputs.service }}" >> "$GITHUB_ENV"`.

Locations:

- `action.yml:225`

### github-env-injection (severity: high)

Step 'Propagate optional service input to environment variable' writes inputs.service-name or inputs.service to $GITHUB_ENV without `printf '%s' ... | tr -d '\n\r'`.

Locations:

- `action.yml:225`

### script-injection (severity: high)

Rule (a): step 'Propagate API key from input to environment variables and set provider' puts inputs straight into the run: script: `echo "DD_API_KEY=${{ inputs.api-key != '' && inputs.api-key || inputs.api_key }}" >> "$GITHUB_ENV"`.

Locations:

- `action.yml:230`

### github-env-injection (severity: high)

Step 'Propagate API key from input to environment variables and set provider' writes inputs.api-key or inputs.api_key to $GITHUB_ENV without `printf '%s' ... | tr -d '\n\r'`.

Locations:

- `action.yml:230`

### script-injection (severity: high)

Rule (a): step 'Print summary' puts an input straight into the run: script: `if [ "${{ inputs.print-github-step-summary }}" == "false" ]; then`.

Locations:

- `action.yml:264`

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

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, github-env-injection, static-inline-injection

**Notes:**

All the findings are fixed in action.yml. I haven't run the action or the analysis again to confirm the changes.

- **Expressions in run: scripts:** every inline expression is now passed in through the step's env: block. That covers job.check_run_id, inputs.site, the service-name/service fallback, the api-key/api_key fallback and inputs.print-github-step-summary. Each one is referenced in the script as a double-quoted shell variable.
- **Newline stripping:** every value written to $GITHUB_ENV, $GITHUB_PATH or $GITHUB_OUTPUT now goes through `printf '%s' | tr -d '\n\r'` first. This covers JOB_CHECK_RUN_ID, the action path added to GITHUB_PATH, DD_SITE, DD_SERVICE, DD_API_KEY and the three Go cache outputs.
- **Go cache step:** each `go env` value is now captured on its own line with `|| true` before it is cleaned and written. Upstream ran these commands inside echo's arguments, so a failing `go env` never stopped the step; `|| true` keeps that.

No other behaviour changed.

