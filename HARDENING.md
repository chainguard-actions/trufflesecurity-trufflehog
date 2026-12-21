<!-- markdownlint-disable -->

# Hardening Report: trufflesecurity--trufflehog/v3.100.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **trufflesecurity--trufflehog/v3.100.1** was hardened automatically. 4 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): the composite step's run: block puts GitHub expressions straight into the shell script. GitHub substitutes them as text before bash parses the script. Offending lines: `if [ "${{ github.event_name }}" == "push" ]; then`, `HEAD=${{ github.event.after }}`, `if [ ${{ github.event.before }} == "000..." ]; then`, `BASE=${{ github.event.before }}`, `elif [ "${{ github.event_name }}" == "workflow_dispatch" ] || [ "${{ github.event_name }}" == "schedule" ]; then`, `elif [ "${{ github.event_name }}" == "pull_request" ]; then`, `BASE=${{github.event.pull_request.base.sha}}` and `HEAD=${{github.event.pull_request.head.sha}}`. Fix: pass each value through env:. The runner already sets $GITHUB_EVENT_NAME. Add env vars such as EVENT_AFTER, EVENT_BEFORE, PR_BASE_SHA and PR_HEAD_SHA, and reference them double-quoted.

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

Rule (b): environment variables that hold workflow-controlled input are expanded without quotes in the docker run command. The lines are `${BASE:-''} \` (from inputs.base), `${HEAD:-''} \` (from inputs.head) and `${ARGS:-''}` (from inputs.extra_args). `if [ $COMMIT_LENGTH == "0" ]` is also unquoted, and its value is derived from github.event.commits. None of these is an array assignment carrying a shellcheck SC2086/SC2206 directive, so the exception does not apply. Fix: quote the values, e.g. "${BASE}" / "${HEAD}" or the guarded form ${BASE:+"$BASE"}. Turn the extra_args list into an array (with a shellcheck disable directive) or quote it.

Locations:

- `action.yml:80`
- `action.yml:105`
- `action.yml:107`
- `action.yml:111`

### static-inline-injection (severity: high)

shell injection: expression "${{github.event.pull_request.head.sha}}" appears directly in run: block of step ""; move to env: map

Locations:

- `action.yml:95`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 1e2af3f..6c8d2a3 100644
--- a/action.yml
+++ b/action.yml
@@ -42,6 +42,11 @@ runs:
         COMMIT_IDS: ${{ toJson(github.event.commits.*.id) }}
         VERSION: ${{ inputs.version }}
         IMAGE: ${{ inputs.image }}
+        EVENT_NAME: ${{ github.event_name }}
+        EVENT_BEFORE: ${{ github.event.before }}
+        EVENT_AFTER: ${{ github.event.after }}
+        PR_BASE_SHA: ${{ github.event.pull_request.base.sha }}
+        PR_HEAD_SHA: ${{ github.event.pull_request.head.sha }}
       run: |
         ##########################################
         ## ADVANCED USAGE                       ##
@@ -75,37 +80,43 @@ runs:
         ## Scan commits based on event type     ##
         ##########################################
         else
-          if [ "${{ github.event_name }}" == "push" ]; then
+          if [ "$EVENT_NAME" == "push" ]; then
             COMMIT_LENGTH=$(printenv COMMIT_IDS | jq length)
-            if [ $COMMIT_LENGTH == "0" ]; then
+            if [ "$COMMIT_LENGTH" == "0" ]; then
               echo "No commits to scan"
               exit 0
             fi
-            HEAD=${{ github.event.after }}
-            if [ ${{ github.event.before }} == "0000000000000000000000000000000000000000" ]; then
+            HEAD="$EVENT_AFTER"
+            if [ "$EVENT_BEFORE" == "0000000000000000000000000000000000000000" ]; then
               BASE=""
             else
-              BASE=${{ github.event.before }}
+              BASE="$EVENT_BEFORE"
             fi
-          elif [ "${{ github.event_name }}" == "workflow_dispatch" ] || [ "${{ github.event_name }}" == "schedule" ]; then
+          elif [ "$EVENT_NAME" == "workflow_dispatch" ] || [ "$EVENT_NAME" == "schedule" ]; then
             BASE=""
             HEAD=""
-          elif [ "${{ github.event_name }}" == "pull_request" ]; then
-            BASE=${{github.event.pull_request.base.sha}}
-            HEAD=${{github.event.pull_request.head.sha}}
+          elif [ "$EVENT_NAME" == "pull_request" ]; then
+            BASE="$PR_BASE_SHA"
+            HEAD="$PR_HEAD_SHA"
           fi
         fi
         ##########################################
         ##          Run TruffleHog              ##
         ##########################################
+        if [ -n "$ARGS" ]; then
+          # shellcheck disable=SC2206
+          ARGS_ARR=($ARGS)   # same split and glob as upstream's unquoted $ARGS
+        else
+          ARGS_ARR=("")      # upstream passed a single empty argument here
+        fi
         docker run --rm -v .:/tmp -w /tmp \
         "${IMAGE}:${VERSION}" \
         git file:///tmp/ \
         --since-commit \
-        ${BASE:-''} \
+        "${BASE:-}" \
         --branch \
-        ${HEAD:-''} \
+        "${HEAD:-}" \
         --fail \
         --no-update \
         --github-actions \
-        ${ARGS:-''}
+        "${ARGS_ARR[@]}"

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, static-inline-injection, prior-fix

**Notes:**

I fixed the findings in action.yml by re-applying the previous harden's patch. The github.event_name, event.before, event.after and pull_request base/head SHA values now reach the run: script through env: as EVENT_NAME, EVENT_BEFORE, EVENT_AFTER, PR_BASE_SHA and PR_HEAD_SHA, and the script references them double-quoted. COMMIT_LENGTH is quoted in its test. BASE and HEAD are passed to docker run as "${BASE:-}" and "${HEAD:-}". When either is empty, docker run still gets one empty argument, as it did with upstream's ${X:-''}. extra_args is split into an array with an unquoted assignment and a shellcheck SC2206 directive, so it splits and globs on whitespace as upstream's unquoted $ARGS did. When extra_args is empty, the array holds one empty element to keep upstream's argument count. Nothing was run to test these changes.

