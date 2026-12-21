<!-- markdownlint-disable -->

# Hardening Report: trufflesecurity--trufflehog/v3.100.2

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **trufflesecurity--trufflehog/v3.100.2** was hardened automatically. 4 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a), direct expression interpolation in the composite run: block. The shell script contains GitHub expressions, so their values are pasted into the script text before bash parses it. Offending lines: `if [ "${{ github.event_name }}" == "push" ]; then`, `HEAD=${{ github.event.after }}`, `if [ ${{ github.event.before }} == "0000000000000000000000000000000000000000" ]; then`, `BASE=${{ github.event.before }}`, `elif [ "${{ github.event_name }}" == "workflow_dispatch" ] || [ "${{ github.event_name }}" == "schedule" ]; then`, `elif [ "${{ github.event_name }}" == "pull_request" ]; then`, `BASE=${{github.event.pull_request.base.sha}}`, `HEAD=${{github.event.pull_request.head.sha}}`. Fix: pass these values in through env: (for example EVENT_NAME: ${{ github.event_name }}, EVENT_BEFORE, EVENT_AFTER, PR_BASE_SHA, PR_HEAD_SHA) and reference them double-quoted in the script.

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

Rule (b), unquoted expansion of data the calling workflow controls, in the docker run command. `${BASE:-''}` and `${HEAD:-''}` come from inputs.base and inputs.head (or from event data), and `${ARGS:-''}` comes from inputs.extra_args. All three expand unquoted, so the shell word-splits and glob-expands the values. Also unquoted: `if [ $COMMIT_LENGTH == "0" ]`, a value derived from github.event.commits. None of these lines is an array assignment with a shellcheck SC2086/SC2206 directive, so the exemption does not apply. Fix: use the guarded quoted form, e.g. ${BASE:+"$BASE"} and ${HEAD:+"$HEAD"}, and quote "$COMMIT_LENGTH". For ARGS, use the hardened array form, e.g. `# shellcheck disable=SC2206` followed by `EXTRA_ARGS=(${ARGS})` and then "${EXTRA_ARGS[@]}".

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
index 1e2af3f..1d4b52b 100644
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
+          # shellcheck disable=SC2086,SC2206
+          extra_args=($ARGS)   # same split and glob as upstream's unquoted ${ARGS:-''}
+        else
+          extra_args=('')      # upstream passed one empty argument when ARGS was empty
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
+        "${extra_args[@]}"

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, static-inline-injection, prior-fix

**Notes:**

I moved every github.event_name, event.before, event.after and pull_request base/head SHA expression out of the run: script and into the step's env:. The script now uses them as double-quoted variables, and $COMMIT_LENGTH is quoted too. In the docker run line, BASE and HEAD are now written "${BASE:-}" and "${HEAD:-}". When empty, this still passes one empty argument, just as upstream's ${X:-''} did. I didn't use the ${BASE:+"$BASE"} form the finding suggested: it would drop the value, and trufflehog would then read --branch as the value of --since-commit. extra_args is split into an array with an unquoted assignment (shellcheck directive included), so it splits and globs exactly as upstream did. When it is empty, the array holds one empty element, which keeps upstream's argument count. This is the same change the previous harden made, applied again.

