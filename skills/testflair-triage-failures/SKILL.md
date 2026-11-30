---
name: testflair-triage-failures
description: Investigates failed TestFlair executions or test run cases, separates real product bugs from broken tests and environment problems, and files only the bugs the user approves. Use this whenever a TestFlair test or run failed, the user asks why tests are failing, wants bugs filed or suggested from a TestFlair run, or asks whether a failure is "a real bug", even if they don't mention bug reports.
compatibility: Requires the TestFlair MCP server (https://mcp.testflair.ai/mcp) connected in the agent, and a TestFlair account.
metadata:
  author: TestFlair
  version: "1.1"
---

# Triage failures and file bugs in TestFlair

The goal is a short list of real, reproducible product bugs that a person has approved. A bug report about a broken selector wastes a developer's time and makes the team trust test results less, so the sorting step matters more than the filing step.

TestFlair never files a bug on its own, and neither should you: always get the user's confirmation first.

## Steps

1. **Collect the failures.**
   - From a test run: `get_test_run`, then `list_test_run_cases`. Keep Failed and Flaky cases. For a Flaky case, work from the attempt that failed.
   - From a single test: `get_execution` for the execution the user means.
2. **Read each one.** `get_test_case` for the intended steps and expected result, and `get_execution` for what happened, the logs and a fresh video link (links expire after an hour).
3. **Sort before analysing.** Put every failure in one bucket and say why. The execution status often decides it:

   | Signal | Bucket | What to do |
   |---|---|---|
   | Compilation Failed, or Code Validation Failed (the script didn't pass TestFlair's safety check) | Script problem | Hand over to `testflair-fix-script`. No bug. |
   | Element not found, timeout, wrong or missing test data | Script problem | Hand over to `testflair-fix-script`. No bug. |
   | Flaky (passed on a retry in the same session) | Timing, or an unstable app | Check timing first. File only if it reproduces. |
   | Precondition Failed | Look at the precondition case | Triage that case instead. |
   | App unreachable, tunnel down, wrong base URL | Environment | Tell the user. No bug. |
   | The app did something different from the expected result | Likely product bug | Continue to step 4. |

4. **Ask for suggestions on likely product bugs only.** Call `generate_bug_suggestions` for each of those failed runs. It spends Flairs and files nothing; an analysis that already exists comes back free. Each suggestion carries reproduction steps, evidence and a confidence score.
5. **Check for duplicates.** `get_bugs_for_test_case` and `search_bugs` on the title's key words. Drop suggestions that match a bug that's still open (Open, In progress or Re open) and tell the user which one.
6. **Show the user each remaining suggestion:** title, steps to reproduce, expected and actual result, evidence, confidence. Ask which to file, and confirm priority (Critical, High, Medium or Low) and severity (High, Medium or Low). TestFlair's bug form requires both.
7. **File the approved ones** with `create_bugs`, linked to their test cases. If the user wants the browser recorded, get the options from `list_environments`.

## Updating bugs later

- `update_bug` clears the assignee whenever the call doesn't include it. Always send the assignee.
- Sending `test_case_ids` replaces every linked test case. Send the full list.
- To retire a bug but keep its history, close it rather than deleting it.

## Finish with

```
Filed (2): "Coupon accepted after expiry" (TC-7, priority High, severity High)
           "Guest checkout loses cart" (TC-12, priority Critical, severity High)
Script fixes needed (1): TC-15, login button selector changed
Environment (1): TC-18, staging returned 502 during the run
Not filed (1): TC-4 was flaky and passed on retry
```
