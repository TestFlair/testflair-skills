# TestFlair Agent Skills

Ready-made [Agent Skills](https://agentskills.io) that teach Claude Code, Cursor and other agents how to run TestFlair workflows well: in the right order, with the right ids, without wasting Flairs.

Each skill pairs with the [TestFlair MCP server](https://github.com/TestFlair/testflair-mcp). The MCP server gives your agent the tools; a skill gives it the playbook.

## Skills

| Skill | Use it when you want to | Spends Flairs? |
|---|---|---|
| [testflair-requirements-to-tests](skills/testflair-requirements-to-tests/SKILL.md) | Turn a requirement, PRD, BRD or Jira story into user stories, test cases and scripts, then run the happy path | Yes, for generation |
| [testflair-regression-run](skills/testflair-regression-run/SKILL.md) | Create or rerun a regression or smoke suite and get pass, fail and blocked results with reasons | No |
| [testflair-triage-failures](skills/testflair-triage-failures/SKILL.md) | Separate real bugs from broken tests and file only the bugs you approve | Yes, for bug analysis |
| [testflair-fix-script](skills/testflair-fix-script/SKILL.md) | Repair a failing script in place (changed selector, timing, data) and rerun it | No |
| [testflair-coverage-report](skills/testflair-coverage-report/SKILL.md) | See which stories have cases, which cases have scripts, what's failing and what's untested | No |

## Install

**1. Connect the TestFlair MCP server.** See [testflair-mcp](https://github.com/TestFlair/testflair-mcp) for setup in Claude Code, Cursor, VS Code and Claude Desktop. In Claude Code it is one command:

```bash
claude mcp add --transport http testflair https://mcp.testflair.ai/mcp
```

**2. Add the skills.** Copy the folders in `skills/` to wherever your agent loads skills from.

For Claude Code, in your project:

```bash
git clone https://github.com/TestFlair/testflair-skills.git
mkdir -p .claude/skills
cp -r testflair-skills/skills/* .claude/skills/
```

Or for every project, copy them to `~/.claude/skills/` instead.

For other agents that support Agent Skills, check their docs for the skills folder and copy the same directories there.

**3. Ask naturally.** You don't call skills by name. Ask for the outcome, and the agent picks the matching skill:

> Generate tests in TestFlair from this PRD and run the happy path against [your staging URL].

> How did last night's TestFlair regression run go? File bugs for anything that's a real product issue.

> What isn't covered yet in our Checkout project?

## How the skills behave

- **You stay in control.** Skills show you stories, cases and bug suggestions before acting on them, and never file bugs without your approval.
- **No deletes.** None of these skills call `delete_*` tools.
- **Careful with credits.** Generation runs once per step, existing results are reused, and the skill tells you before spending Flairs.
- **Known pitfalls built in.** Workspace first, test data before cases, test case id vs script id, and "completed is not passed".

## Contributing

Found a workflow your team repeats? Open an issue describing it, or a pull request with a new skill folder following the [Agent Skills specification](https://agentskills.io/specification).

## Terms

TestFlair itself is provided under the [TestFlair Terms](https://testflair.ai/docs/terms).
