<!-- markdownlint-disable -->

# Hardening Report: trufflesecurity--trufflehog/v3.101.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **trufflesecurity--trufflehog/v3.101.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): GitHub expressions are inserted directly into the composite run: script in action.yml. Offending lines: `if [ "${{ github.event_name }}" == "push" ]; then`, `HEAD=${{ github.event.after }}`, `if [ ${{ github.event.before }} == "0000000000000000000000000000000000000000" ]; then`, `BASE=${{ github.event.before }}`, `elif [ "${{ github.event_name }}" == "workflow_dispatch" ] || [ "${{ github.event_name }}" == "schedule" ]; then`, `elif [ "${{ github.event_name }}" == "pull_request" ]; then`, `BASE=${{github.event.pull_request.base.sha}}`, `HEAD=${{github.event.pull_request.head.sha}}`. Pass them through env: (for example $GITHUB_EVENT_NAME, or env vars mapped from github.event.before/after and the PR shas) and quote them. Rule (b): variables that come from inputs are expanded without quotes in the docker run command: `${BASE:-''}`, `${HEAD:-''}`, `${ARGS:-''}` (inputs.base, inputs.head, inputs.extra_args). `[ $COMMIT_LENGTH == "0" ]` is also unquoted; its value comes from github.event.commits through jq. Use the guarded quoted form ${VAR:+"$VAR"} for the optional positional arguments. For ARGS, split the list into an array with the SC2206 shellcheck directive.

Locations:

- `action.yml:80`
- `action.yml:86`
- `action.yml:87`
- `action.yml:90`
- `action.yml:92`
- `action.yml:95`
- `action.yml:96`
- `action.yml:97`
- `action.yml:107`
- `action.yml:109`
- `action.yml:113`

### static-inline-injection (severity: high)

shell injection: expression "${{github.event.pull_request.head.sha}}" appears directly in run: block of step ""; move to env: map

Locations:

- `action.yml:95`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, static-inline-injection

**Notes:**

In action.yml, every ${{ }} expression in the run: script now goes through env: (EVENT_NAME, EVENT_BEFORE, EVENT_AFTER, PR_BASE_SHA, PR_HEAD_SHA), and the script reads them as quoted variables. COMMIT_LENGTH is now quoted too. BASE and HEAD are passed as "${BASE:-}" and "${HEAD:-}" rather than ${VAR:+"$VAR"}. Upstream's ${BASE:-''} always passes a value after --since-commit and --branch, an empty one when unset. Dropping that value would make those flags read the next flag as their value. ARGS is split into an array with an unquoted assignment (SC2086/SC2206 disabled), so it splits and globs the same way upstream's unquoted expansion did. When ARGS is empty, one empty argument is still passed, as upstream did.

