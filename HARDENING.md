<!-- markdownlint-disable -->

# Hardening Report: trufflesecurity--trufflehog/v3.100.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **trufflesecurity--trufflehog/v3.100.0** was hardened automatically. 4 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a) is violated. The composite step's run: block puts GitHub expressions straight into the shell script. The interpolated lines are: `if [ "${{ github.event_name }}" == "push" ]`, `HEAD=${{ github.event.after }}`, `if [ ${{ github.event.before }} == "0000..." ]`, `BASE=${{ github.event.before }}`, the workflow_dispatch/schedule/pull_request checks on `${{ github.event_name }}`, `BASE=${{github.event.pull_request.base.sha}}` and `HEAD=${{github.event.pull_request.head.sha}}`. Pass each one in through env: and read it as a quoted shell variable. GITHUB_EVENT_NAME is already set in the runner env, so the event_name checks can use it directly.

Locations:

- `action.yml:81`
- `action.yml:87`
- `action.yml:88`
- `action.yml:91`
- `action.yml:93`
- `action.yml:96`
- `action.yml:97`
- `action.yml:98`
- `action.yml:99`

### script-injection (severity: high)

Rule (b) is violated. The docker run command expands variables that come from workflow inputs without quoting them: `${BASE:-''}` (inputs.base), `${HEAD:-''}` (inputs.head) and `${ARGS:-''}` (inputs.extra_args). Unquoted, these values go through word splitting and glob expansion. Quote them, for example with the guarded form ${BASE:+"$BASE"} / ${HEAD:+"$HEAD"}. For ARGS, use a shellcheck-annotated array assignment (`# shellcheck disable=SC2206` then `ARGS_ARR=($ARGS)`) and expand it as "${ARGS_ARR[@]}".

Locations:

- `action.yml:108`
- `action.yml:110`
- `action.yml:115`

### static-inline-injection (severity: high)

shell injection: expression "${{github.event.pull_request.head.sha}}" appears directly in run: block of step ""; move to env: map

Locations:

- `action.yml:95`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 1e2af3f..4c10917 100644
--- a/action.yml
+++ b/action.yml
@@ -42,6 +42,11 @@ runs:
         COMMIT_IDS: ${{ toJson(github.event.commits.*.id) }}
         VERSION: ${{ inputs.version }}
         IMAGE: ${{ inputs.image }}
+        EVENT_NAME: ${{ github.event_name }}
+        EVENT_AFTER: ${{ github.event.after }}
+        EVENT_BEFORE: ${{ github.event.before }}
+        PR_BASE_SHA: ${{ github.event.pull_request.base.sha }}
+        PR_HEAD_SHA: ${{ github.event.pull_request.head.sha }}
       run: |
         ##########################################
         ## ADVANCED USAGE                       ##
@@ -75,37 +80,46 @@ runs:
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
+        # extra_args is a whitespace-separated list; split (and glob) it exactly
+        # like upstream's unquoted ${ARGS:-''}, which yields one empty argument
+        # when unset.
+        if [ -n "$ARGS" ]; then
+          # shellcheck disable=SC2206
+          extra_args=($ARGS)
+        else
+          extra_args=("")
+        fi
         docker run --rm -v .:/tmp -w /tmp \
         "${IMAGE}:${VERSION}" \
         git file:///tmp/ \
         --since-commit \
-        ${BASE:-''} \
+        "${BASE}" \
         --branch \
-        ${HEAD:-''} \
+        "${HEAD}" \
         --fail \
         --no-update \
         --github-actions \
-        ${ARGS:-''}
+        "${extra_args[@]}"

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, static-inline-injection, prior-fix

**Notes:**

Re-applied the previous harden to action.yml. The github.event_name, event.after, event.before and pull_request base/head SHA expressions now come in through env: and are read as quoted shell variables. The comparison of COMMIT_LENGTH is quoted too. BASE and HEAD are now passed to docker run as "${BASE}" and "${HEAD}". When empty, each still becomes one empty argument, the same as upstream's ${X:-''}. extra_args is split into an array with an unquoted assignment (shellcheck-annotated), so it splits on whitespace and expands globs exactly like upstream's unquoted $ARGS. When it's empty, the array holds a single empty element, matching upstream's ${ARGS:-''}. I haven't run the action or a new analysis pass on these changes.

