---
name: testflair-requirements-to-tests
description: Turns a requirements document, PRD, BRD, spec or Jira story into a TestFlair project with user stories, test cases and runnable Selenium or Playwright scripts, then runs the happy path. Use when the user wants tests generated from requirements, asks to "test this feature/spec" with TestFlair, or pastes a requirement and mentions TestFlair.
compatibility: Requires the TestFlair MCP server (https://mcp.testflair.ai/mcp) connected in the agent, and a TestFlair account.
metadata:
  author: TestFlair
  version: "1.0"
---

# Requirements to tests with TestFlair

Take a requirement from the user and produce reviewed, runnable tests in TestFlair. Work in the order below. Each generation step spends Flairs and takes minutes, so confirm scope before starting and never loop generation calls.

## Before you start

Ask for anything missing, in one message:

- The requirement text or document. Text pasted in chat is fine.
- The URL of the application under test. It must be reachable from the internet. For localhost, the user needs a tunnel (Cloudflare or ngrok) first.
- Whether to use an existing project or create a new one.
- Test data the tests will need (accounts, sample inputs). Never invent real credentials; ask for test accounts.

## Steps

1. **Find the workspace.** Call `list_workspaces`. If there is more than one, ask which to use. Every later call needs this id.
2. **Pick or create the project.**
   - Existing: `list_projects`, then `get_project` to confirm the `base_url`.
   - New: `create_project` with a name of 30 characters or fewer, a description and the `base_url`.
3. **Store the requirement.** Prefer `save_project_context` with the requirement text. If the user has a file, use `upload_attachment` named `.txt` or `.csv` (`.md` text is not extracted). PDFs and Word files must be uploaded in the web app; `read_attachment` can read them afterwards.
4. **Add test data first.** If the user gave test data, call `create_test_data` for each entry before generating test cases, so cases use real values.
5. **Generate user stories.** Call `generate_user_stories` once. It can take up to 20 minutes; tell the user it is working. Then `list_user_stories` and show the stories in a short table (code, title).
   - If the document already contains user stories, use `import_user_stories` instead.
6. **Let the user prune.** Ask which stories to cover. Do not generate cases for stories the user rejected.
7. **Generate test cases.** Call `generate_test_cases` once per chosen story. Existing cases are returned free unless the user asks to regenerate. Summarize counts per story and the split of positive, negative and edge cases.
8. **Generate scripts.** Call `generate_test_scripts` for the chosen test cases. Use the engine the user wants (`playwright` or `selenium`); if unsure, leave it unset and TestFlair picks.
9. **Run the happy path.** For one representative case: `get_test_script` with the **test case id** to get the **test script id**, then `execute_test` with the **script id**. Report pass or fail and the video link (it expires after one hour).
10. **If it fails,** hand over to the `testflair-triage-failures` skill, or ask the user whether to analyse it.

## Rules

- Never call `delete_*` tools in this workflow.
- Never retry a generation that returned "Already in progress"; wait and check with a list call.
- Report Flair-spending steps before running them when the user is cost-sensitive.
- Keep the user in control: show stories and cases for review before generating scripts.

## Finish with

A short summary: project name, number of stories, cases and scripts created, the happy-path result, and next steps (for example, create a test run with the `testflair-regression-run` skill).
