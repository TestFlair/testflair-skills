---
name: testflair-fix-script
description: Repairs a failing or non-compiling TestFlair test script in place (for example a changed selector, timing or test data) without regenerating it, then reruns it. Use when a TestFlair script fails because of the test rather than the app, a selector changed, or the generated script does not compile.
compatibility: Requires the TestFlair MCP server (https://mcp.testflair.ai/mcp) connected in the agent, and a TestFlair account.
metadata:
  author: TestFlair
  version: "1.0"
---

# Fix a TestFlair script without regenerating it

Small, targeted edits keep the rest of a reviewed script intact and cost no Flairs.

## The id rule

- `get_test_script` and `delete_test_script` take the **test case id**.
- `update_test_script` and `execute_test` take the **test script id**, which `get_test_script` returns.

Mixing these up is the most common error.

## Steps

1. **Find the case.** `search_test_cases` by code or name, or take the id from a run.
2. **Read the script.** `get_test_script` with the test case id. Note the test script id and the engine (Selenium or Playwright, Java).
3. **Find the cause.** Use `get_execution` for the last failure, or the compiler errors from the reply (file names and line numbers). Common causes:
   - A selector changed. Ask the user for the new selector or a stable attribute such as `data-test` or `data-testid`.
   - Timing. Replace fixed sleeps with explicit waits for the element or state.
   - Test data. If the value itself is wrong, `update_test_data` changes the entry and every test case step that uses it. Then check whether the script still holds the old value, and fix or regenerate it.
   - Base URL moved. Use `update_project`, then regenerate the affected scripts rather than hand-editing each.
4. **Edit narrowly.** Change only the lines that cause the failure. Keep the existing structure of the script. Show the user a short diff before saving.
5. **Save.** `update_test_script` with the test script id and the full corrected code.
6. **Rerun.** `execute_test` with the test script id. Report the result and the fresh video link.

## When to regenerate instead

Regenerate with `generate_test_scripts` (spends Flairs) when the test case steps changed, the page flow changed substantially, or more than a few edits are needed. Ask the user first.

## Finish with

What changed (one or two lines), the rerun result, and whether other scripts likely share the same broken selector.
