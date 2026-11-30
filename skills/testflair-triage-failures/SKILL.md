---
name: testflair-triage-failures
description: Analyses failed TestFlair executions or test run cases, separates real product bugs from broken tests, and files the bugs the user approves. Use when a TestFlair test failed, the user asks why tests are failing, or asks to file bugs from a TestFlair run.
compatibility: Requires the TestFlair MCP server (https://mcp.testflair.ai/mcp) connected in the agent, and a TestFlair account.
metadata:
  author: TestFlair
  version: "1.0"
---

# Triage failures and file bugs in TestFlair

The goal is a short list of real, reproducible bugs that a person has approved. Never file bugs without the user's confirmation.

## Steps

1. **Collect the failures.**
   - From a test run: `get_test_run`, then `list_test_run_cases` and keep failed cases.
   - From a single test: `get_execution` for the execution the user mentions.
2. **Read each failure.** For every failed case, `get_test_case` for the intended steps and `get_execution` for the result and a fresh video link.
3. **Classify before analysing.** Put each failure in one bucket and say why:
   - **Script problem:** selector not found, timing, compile error, wrong test data. Route to the `testflair-fix-script` skill. Do not file a bug.
   - **Environment problem:** app unreachable, tunnel down, base URL wrong. Tell the user. Do not file a bug.
   - **Likely product bug:** the app behaved differently from the expected result in the test case.
4. **Get AI suggestions for likely product bugs only.** Call `generate_bug_suggestions` for those failed runs. It files nothing. Earlier analyses are returned free.
5. **Check for duplicates.** `get_bugs_for_test_case` and `search_bugs` by title keywords. Drop suggestions that duplicate open bugs, and tell the user which existing bug matches.
6. **Show the user** each remaining suggestion: title, steps to reproduce, expected vs actual, evidence. Ask which to file and whether to change anything.
7. **File the approved ones** with `create_bugs`, linked to their test cases. Use `list_environments` if the user wants the browser or platform recorded.

## Rules

- `update_bug` clears the assignee when it isn't included. Always pass the assignee when updating.
- Sending `test_case_ids` to `update_bug` replaces all links. Send the full list.
- Prefer closing a bug to deleting it, so history is kept.

## Finish with

A table of what was filed (bug code, title, test case), what was routed to script fixes, and any environment issues the user needs to resolve.
