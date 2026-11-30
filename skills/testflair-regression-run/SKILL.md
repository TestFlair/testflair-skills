---
name: testflair-regression-run
description: Creates or reruns a TestFlair test run (a regression, smoke or release suite), waits for it, and reports passed, failed, flaky and blocked cases with the reason for each. Use this whenever the user wants to run a suite or "all the tests" in TestFlair, rerun last night's or a release run, retry failed cases, or asks how a TestFlair run is doing or why cases were blocked, even if they don't say "test run".
compatibility: Requires the TestFlair MCP server (https://mcp.testflair.ai/mcp) connected in the agent, and a TestFlair account.
metadata:
  author: TestFlair
  version: "1.1"
---

# Run a regression suite in TestFlair

A test run is a named set of test cases that run together and keep every attempt. Each Start or Rerun opens a new **session**; each execution of a case inside a session is an **attempt**. Running tests never spends Flairs, so the cost here is mostly time. The one exception is generating missing scripts (step 3), which does spend Flairs, so ask before doing it.

The thing users most often get wrong: **a run never fails.** It shows Completed once every case has finished, whatever the results. Always read the counts.

## Steps

1. **Workspace and project.** `list_workspaces`, then `list_projects`. Confirm the project with the user.
2. **Existing run or new one?** `list_test_runs`.
   - Existing: confirm it by name and go to step 4.
   - New: continue.
3. **Build the run.**
   - **Engine.** Ask: Selenium or Playwright. Each case needs a script for the run's engine, or it will be Blocked.
   - **Check for cases that would be Blocked before starting.** `list_test_cases` can filter for cases without a script. Cases whose script was built for the other engine are Blocked too, and that's the most common cause. Tell the user what you found and offer the fixes: generate the missing scripts with this run's engine (spends Flairs), or pick the engine the existing scripts use.
   - **Execution profile (optional).** Pick one from `list_execution_preferences`. Use only ids from that list: an unknown id doesn't fail, the run just uses the project's default profile without telling anyone.
   - `create_test_run` with a clear name (for example `Release 2.3 smoke`), the engine, the profile and an environment label. Nothing runs yet.
   - **Add the cases** with `update_test_run`. Cases you don't mention stay in the run. A run with no cases can't start.
4. **Start it.** `execute_test_run`. It returns as soon as the run is queued. On a finished run it opens a new session over all the cases. If the reply says the run is already running, don't start it again.
5. **Wait sensibly.** `get_test_run` waits up to two minutes for the run to finish. If it's still running, tell the user where it stands and check again later rather than calling it in a tight loop. A workspace runs at most 3 executions at a time (2 per user) and up to 4 runs at once, so a big run, or a teammate's CI, makes things slower.
6. **Report.** When it's Completed, call `list_test_run_cases`. Progress below 100% is normal when some cases are Blocked.

## Reading the results

Each case ends as one of these:

| Result | Meaning | What to suggest |
|---|---|---|
| Passed | Latest attempt passed | Nothing |
| Failed | Latest attempt failed | Triage with `testflair-triage-failures` |
| Flaky | Latest attempt passed, but an earlier attempt in the same session failed | Usually a timing problem, or the app is genuinely unstable. Check timing with `testflair-fix-script` before calling it a product bug |
| Blocked | The case never ran | Fix the cause below, then start a new session with `execute_test_run` |

A case is Blocked for one of these reasons, and `list_test_run_cases` says which:

- No script generated
- Script still generating
- Script built for the other framework
- A precondition uses the other framework
- A precondition's script isn't ready
- A precondition failed

To retry one **finished** case without rerunning everything, use `execute_test_run_case`. It runs inside the current session. Blocked cases can't be retried this way, because they never ran; fix the cause and rerun the whole run.

## Finish with

A summary first, then the detail:

```
Release 2.3 smoke (Playwright), session 3: Completed
18 passed · 2 failed · 1 flaky · 3 blocked

Failed: TC-7 "Apply expired coupon", TC-12 "Checkout as guest"
Flaky: TC-4 "Pay with saved card" (failed once, passed on retry)
Blocked: TC-19, TC-20, TC-21 (no Playwright script yet)

Next: triage TC-7 and TC-12, generate Playwright scripts for the 3 blocked cases.
```
