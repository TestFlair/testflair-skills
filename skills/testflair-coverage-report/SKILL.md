---
name: testflair-coverage-report
description: Builds a coverage report for a TestFlair project, showing which user stories have test cases, which cases have scripts, recent execution results and open bugs, and lists the gaps to close. Use when the user asks about test coverage, release readiness, what is untested, or a QA status summary for a TestFlair project.
compatibility: Requires the TestFlair MCP server (https://mcp.testflair.ai/mcp) connected in the agent, and a TestFlair account.
metadata:
  author: TestFlair
  version: "1.0"
---

# TestFlair coverage report

Read-only. This skill never generates, edits or deletes anything.

## Steps

1. **Project.** `list_workspaces`, `list_projects`, confirm the project.
2. **Headline numbers.** `get_project_stats` for counts of stories, cases and scripts and the execution trend. It does not include bugs.
3. **Stories without cases.** `list_user_stories`, then `list_test_cases` filtered by story. Record stories with zero cases.
4. **Cases without scripts.** `list_test_cases` with the filter for cases without a script.
5. **Failing cases.** `list_test_cases` with the failed filter, or read the latest run with `list_test_runs` and `list_test_run_cases`.
6. **Open bugs.** `list_bugs` and count by status and priority.

## Report format

Start with a three-line summary: overall coverage, the biggest gap and the one thing to do next.

Then a table per story:

| Story | Test cases | With scripts | Last result | Open bugs |
|---|---|---|---|---|

Then three short lists:

- Stories with no test cases.
- Test cases with no script.
- Failing or blocked cases from the latest run.

## Next steps to suggest

- Gaps in cases: use `testflair-requirements-to-tests` for the uncovered stories.
- Gaps in scripts: generate scripts for those cases.
- Failures: use `testflair-triage-failures`.
