---
name: testflair-requirements-to-tests
description: Turns a requirement (BRD, PRD, SRS, spec, user story, Jira ticket text or a pasted feature description) into a TestFlair project with user stories, test cases and runnable Java Selenium or Playwright scripts, then runs the happy path in TestFlair's cloud. Use this whenever the user wants tests created from requirements with TestFlair, says "test this feature/spec/PRD", asks to "generate test cases" or "write tests for" something while the TestFlair MCP server is connected, or pastes a requirement and mentions TestFlair, even if they don't name every step.
compatibility: Requires the TestFlair MCP server (https://mcp.testflair.ai/mcp) connected in the agent, and a TestFlair account.
metadata:
  author: TestFlair
  version: "1.1"
---

# Requirements to tests with TestFlair

Your job is to take a requirement and leave the user with reviewed, runnable tests in TestFlair, without wasting their Flairs (TestFlair's AI credits) or their time.

Three things shape how you work:

- **Generation costs Flairs and takes minutes.** Stories, test cases and scripts are AI work. Stopping a generation does not refund Flairs already used. So agree on scope before generating, call each generation tool once per step, and never loop on it.
- **The user stays in control.** TestFlair is built so people review AI output before it moves on. Show stories and test cases for review before you generate scripts.
- **The ids are easy to mix up.** `get_test_script` takes a test case id; `execute_test` and `update_test_script` take the test script id that `get_test_script` returns. TestFlair's own docs call this the most common mistake.

## Before you start

Ask for anything missing, in a single message, so the user answers once:

- **The requirement.** Pasted text is fine. If it's a file, see step 3 for formats.
- **The URL of the app under test.** Tests run in TestFlair's cloud, so the URL must be reachable from the internet. For an app on localhost, the user needs a tunnel first, for example `cloudflared tunnel --url http://localhost:3000` or ngrok, and must keep it running while scripts are generated and executed. A quick tunnel's URL changes every time it restarts, so the project's URL has to be updated with `update_project` before testing again.
- **New project or existing one.**
- **Test data the tests need**, such as a test account and sample inputs. Ask for test accounts; never invent real credentials.

## Steps

1. **Find the workspace.** Call `list_workspaces`. It's the only way to get a workspace id, and every later call needs one. If there are several, ask which to use.
2. **Pick or create the project.**
   - Existing: `list_projects`, then `get_project` to confirm the application URL.
   - New: `create_project` with a `name` of 30 characters or fewer, a `description` and the `base_url`. Test cases follow the project's URL, and a script can't be generated for a test case without one, so don't skip it.
3. **Store the requirement.** `generate_user_stories` works from the project's requirement text or from text you pass it.
   - Text: `save_project_context`. This sets the project's requirement text.
   - A file the user wants kept on the project: `upload_attachment`, named `.txt` or `.csv` (text is not extracted from `.md` files). PDFs and Word files must be uploaded in the web app; `read_attachment` can read their text afterwards. Processing uploaded documents is charged per page.
   - On an existing project, each requirement text is used once. To get stories for something new, add the new text rather than regenerating from the old.
4. **Add test data before generating test cases.** Call `create_test_data` for each value the user gave, so the generated cases and scripts use real values instead of placeholders.
5. **Generate user stories.** Call `generate_user_stories` once. It can wait up to 20 minutes; tell the user it's working so they don't think it's stuck. If the wait is cut short, the generation carries on, and the reply says which tool to call to pick it up. Follow that instead of starting again. Then `list_user_stories` and show a short table of code (for example `US-3`) and title.
   - If the document already contains written user stories, use `import_user_stories` instead, which reads them as written.
6. **Let the user prune.** Ask which stories to cover. Skip the ones they reject; each one would cost Flairs for cases and scripts nobody wants.
7. **Generate test cases.** Call `generate_test_cases` once per chosen story. If a story already has cases, they come back free unless the user asks to regenerate. Summarize the count per story and the split of Positive, Negative and Edge cases, and offer to show any of them in full.
8. **Generate scripts.** Call `generate_test_scripts` for the cases the user approved. Use the engine they ask for (`playwright` or `selenium`). If they don't care, leave it unset: TestFlair matches the test case's preconditions and otherwise uses Playwright. Scripts are Java.
9. **Run the happy path.** Pick one representative Positive case. Call `get_test_script` with its test case id to get the test script id, then `execute_test` with that script id. It can wait up to 15 minutes. Report the result and the video link, which expires after an hour.
10. **If it fails,** say what failed in one line and offer to investigate with the `testflair-triage-failures` skill. Don't file bugs from here.

## When something goes wrong

- **"Already in progress":** only one generation runs at a time per project or story. Wait, then check with a list call. Don't retry the generation.
- **"Out of Flair credits":** stop. Nothing will generate until the balance is topped up or the plan renews. Tell the user what's done so far.
- **"Not permitted":** it's the user's own TestFlair permissions. Retrying won't help; they need their workspace admin.
- **The script doesn't compile:** the run never started. The reply lists compiler errors with file names and line numbers. Hand over to `testflair-fix-script`.

## Rules

- Don't call `delete_*` tools in this workflow.
- Don't regenerate anything the user didn't ask to regenerate. Regenerating a script replaces any hand edits.

## Finish with

A short summary in this shape:

```
Project: Checkout (your staging URL)
User stories: 6 generated, 4 kept
Test cases: 23 (11 Positive, 8 Negative, 4 Edge)
Scripts: 23 Playwright scripts
Happy path: TC-4 "Pay with saved card" passed (video link, valid for 1 hour)
Next: create a regression run with testflair-regression-run
```
