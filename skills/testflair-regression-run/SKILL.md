---
name: testflair-regression-run
description: Creates or reruns a TestFlair test run (regression or smoke suite), waits for it, and reports pass, fail and blocked results with reasons. Use when the user asks to run a regression, smoke or release suite in TestFlair, rerun a test run, or check how a run is doing.
compatibility: Requires the TestFlair MCP server (https://mcp.testflair.ai/mcp) connected in the agent, and a TestFlair account.
metadata:
  author: TestFlair
  version: "1.0"
---

# Run a regression suite in TestFlair

## Steps

1. **Workspace and project.** `list_workspaces`, then `list_projects`. Confirm the project with the user.
2. **Existing run or new one?** Call `list_test_runs`.
   - Existing run: confirm it by name and go to step 4.
   - New run: continue.
3. **Build the run.**
   - Choose the engine with the user: Selenium or Playwright.
   - Check scripts first: `list_test_cases` with the filter for cases without a script shows what will be Blocked. A case is also Blocked if its script was generated for the other engine or is still generating.
   - Optional: pick an execution profile from `list_execution_preferences`. Only use ids from that list; unknown ids silently fall back to the default.
   - `create_test_run` with a clear name (for example `Release 2.3 smoke`), the engine, the profile and an environment label. Nothing runs yet.
4. **Start it.** `execute_test_run`. It returns as soon as the run is queued. A finished run is rerun as a new session. If the reply says the run is already running, do not start it again.
5. **Wait and check.** `get_test_run` can wait up to two minutes. If it is still running, tell the user and check again later instead of looping rapidly.
6. **Report.** When complete, call `list_test_run_cases` and report:
   - Totals: passed, failed, blocked.
   - Each failed case: code, name and the error.
   - Each blocked case and why (no script, script still generating, or script for the other engine).

## Important

- **Completed is not passed.** A run is COMPLETED once every case finished. Always read the counts.
- To retry one case without rerunning the rest, use `execute_test_run_case`.
- Executions are capped per workspace and per user. "Too many executions in flight" means wait and retry.

## Finish with

A results table and a recommendation: fix scripts (`testflair-fix-script`), analyse failures (`testflair-triage-failures`), or regenerate scripts for the right engine for blocked cases.
