<!-- markdownlint-disable -->

# Hardening Report: trufflesecurity--trufflehog/v3.100.2

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **trufflesecurity--trufflehog/v3.100.2** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): the composite step's run: block puts GitHub expressions straight into the shell script, e.g. `if [ "${{ github.event_name }}" == "push" ]; then`, `HEAD=${{ github.event.after }}`, `if [ ${{ github.event.before }} == "000..." ]`, `BASE=${{ github.event.before }}`, `BASE=${{github.event.pull_request.base.sha}}` and `HEAD=${{github.event.pull_request.head.sha}}`. These are filled in by template substitution before the shell parses the script. Pass them through env: variables instead (or use $GITHUB_EVENT_NAME), and double-quote them.

Locations:

- `action.yml:78`
- `action.yml:84`
- `action.yml:85`
- `action.yml:88`
- `action.yml:90`
- `action.yml:93`
- `action.yml:94`
- `action.yml:95`

### script-injection (severity: high)

Rule (b): env variables that come from inputs are expanded without quotes in the docker run command: `${BASE:-''}` (inputs.base), `${HEAD:-''}` (inputs.head) and `${ARGS:-''}` (inputs.extra_args). None of them is an array assignment with a shellcheck SC2086/SC2206 directive, and none uses the guarded `${VAR:+"$VAR"}` form. Also, `[ $COMMIT_LENGTH == "0" ]` is unquoted.

Locations:

- `action.yml:105`
- `action.yml:107`
- `action.yml:111`
- `action.yml:80`

### static-inline-injection (severity: high)

shell injection: expression "${{github.event.pull_request.head.sha}}" appears directly in run: block of step ""; move to env: map

Locations:

- `action.yml:95`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, static-inline-injection

**Notes:**

I edited action.yml. Every ${{ }} expression in the run: block (github.event_name, event.after, event.before, pull_request.base.sha and pull_request.head.sha) is now set in the step's env: block and read as a double-quoted shell variable. I also quoted $COMMIT_LENGTH. In the docker run command, BASE and HEAD are now double-quoted as "${BASE:-}" and "${HEAD:-}". When they are empty this still passes one empty argument, as upstream's ${X:-''} did. extra_args is a list, so it is split into an array with an unquoted assignment (shellcheck disable directive added). That splits and globs the same way upstream's unquoted expansion did. When it is empty I pass one empty argument, which is also what upstream did. Nothing was run or tested.

