---
name: testflair-coverage-report
description: Builds a read-only test coverage and release-readiness report for a TestFlair project, covering which user stories have test cases, which cases have scripts, what is failing or blocked, and open bugs by priority, and lists the gaps to close first. Use this whenever the user asks about test coverage, what's untested, whether a release is ready, or wants a QA status summary or standup update for a TestFlair project.
compatibility: Requires the TestFlair MCP server (https://mcp.testflair.ai/mcp) connected in the agent, and a TestFlair account.
metadata:
  author: TestFlair
  version: "1.1"
---

# TestFlair coverage report

This skill only reads. It never generates, edits or deletes anything, so it's safe to run any time and costs no Flairs.

The report is for a person deciding what to do next, usually before a release. Lead with the gaps that carry the most risk, not with the totals.

## Steps

1. **Project.** `list_workspaces`, `list_projects`, confirm the project.
2. **Headline numbers.** `get_project_stats` gives counts of stories, test cases and scripts and how execution is trending. It doesn't include bugs.
3. **Stories without test cases.** `list_user_stories`, then `list_test_cases` filtered by story. Note each story's priority (Low, Medium or High) so High-priority gaps go first.
4. **Cases without scripts.** `list_test_cases` with its filter for cases without a script. These can't be executed, and will be Blocked in any test run.
5. **Failing and blocked cases.** Prefer the latest test run (`list_test_runs`, then `list_test_run_cases`), since it shows Flaky and the reason for each Blocked case. Otherwise use `list_test_cases` with its failed filter; a test case's own status is Blocked when its precondition failed.
6. **Open bugs.** `list_bugs`. Count bugs that are Open, In progress or Re open, by priority (Critical, High, Medium, Low).

## Report format

Start with three lines: overall readiness, the biggest risk, and the one thing to do next.

Then a table, one row per user story, High priority first:

| Story | Priority | Test cases | With scripts | Latest result |
|---|---|---|---|---|

For **Latest result**, show the worst result among the story's cases (Failed, then Blocked, then Flaky, then Passed). Show open bugs as a separate count by priority, since bugs link to test cases rather than stories.

Then three short lists:

- Stories with no test cases
- Test cases with no script
- Failed, flaky or blocked cases in the latest run, with the reason

## Example opening

```
Not ready: 2 High-priority stories have no tests, and 1 Critical bug is open.
Biggest risk: US-7 "Refunds" has no test cases at all.
Do next: generate test cases for US-7 and US-9, then rerun the release suite.
```

## Next steps to suggest

- Stories without cases: `testflair-requirements-to-tests`
- Cases without scripts: generate scripts (step 8 of `testflair-requirements-to-tests`; spends Flairs)
- Failures: `testflair-triage-failures`
- Blocked cases: fix the cause, then rerun with `testflair-regression-run`
- Flaky cases: check timing with `testflair-fix-script`
