---
name: testflair-fix-script
description: Repairs a failing or non-compiling TestFlair test script in place (a changed selector, a timing problem, a compile error or a moved URL) and reruns it, without regenerating the whole script. Use this whenever a TestFlair test fails because of the test rather than the app, a selector or locator changed, the generated script doesn't compile, a test is flaky, or the user asks to fix or edit a TestFlair script.
compatibility: Requires the TestFlair MCP server (https://mcp.testflair.ai/mcp) connected in the agent, and a TestFlair account.
metadata:
  author: TestFlair
  version: "1.1"
---

# Fix a TestFlair script without regenerating it

A reviewed script is worth keeping. A small, targeted edit costs no Flairs and leaves the rest of the script as the team approved it. Regenerating costs Flairs and **replaces any hand edits**, so treat it as the last resort.

## The id rule

This is the most common mistake with the TestFlair tools:

- `get_test_script` and `delete_test_script` take the **test case id**.
- `update_test_script` and `execute_test` take the **test script id**, which `get_test_script` returns.

## Steps

1. **Find the case.** `search_test_cases` by code (for example `TC-15`) or name, or take the id from the failed run.
2. **Read the script.** `get_test_script` with the test case id. Note the test script id and the engine. Scripts are Java, on Selenium or Playwright.
3. **Find the cause** from `get_execution` (logs, failure screenshot, video) or from the compiler errors in the reply, which give file names and line numbers. Then match it:

   | Cause | Fix |
   |---|---|
   | A selector or locator changed | Ask the user for the new selector, or a stable attribute such as `data-test` or `data-testid`, and change only that locator |
   | Timing (element not ready, page still loading) | Replace fixed sleeps with an explicit wait for the element or state. If the whole project is slow, the execution profile's Action Timeout or Page Transition Timeout may be the real fix. `create_execution_preference` can make a new profile; editing an existing one is done in the web app |
   | Wrong test data value | Fix the value with `update_test_data`. Scripts reference test data rather than copying values into the code, and the update also changes every test case step that uses the entry. Rerun before touching the code |
   | Compile error | Fix the lines the compiler names |
   | Code Validation Failed (the script didn't pass TestFlair's safety check) | Review the lines the reply points to. If the cause isn't clear, suggest regenerating rather than guessing |
   | The app's URL moved | `update_project` with the new base URL, then regenerate the affected scripts (ask first) rather than hand-editing each one. Test cases that have their own URL don't move with the project's URL |

4. **Edit narrowly.** Change only the lines that cause the failure and keep the script's existing structure. Show the user a short diff before saving.
5. **Save.** `update_test_script` with the test script id and the full corrected code, in the same shape `get_test_script` returned it.
6. **Rerun.** `execute_test` with the test script id. Report the result and a fresh video link.

## When to regenerate instead

Suggest `generate_test_scripts` when the test case's steps changed, the page flow changed substantially, or the fix needs more than a few edits. Ask first: it spends Flairs and overwrites hand edits.

## Finish with

```
TC-15 "Log in with valid account"
Cause: login button selector changed
Change: #login-btn → [data-test="login-button"] (1 line)
Rerun: passed (video link, valid for 1 hour)
Heads-up: other test cases on the login page may use the same selector
```
