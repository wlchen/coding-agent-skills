# Coding agent skills

Skills that govern how a coding agent changes code, whichever agent it is. This repo is the one place they are
edited; every other copy is made from here.

| Skill | Use |
|---|---|
| [change-evidence](skills/change-evidence/SKILL.md) | Every code change: risk level, tests that can fail, a report a person can review |
| [long-run-delivery](skills/long-run-delivery/SKILL.md) | Long unattended runs: setup, work loop, what to do when stuck, final checks |
| [interface-change-review](skills/interface-change-review/SKILL.md) | Before any public interface or cross-module change: produces a change request for a person |

The three refer to each other by name, so keep the names.

## Using them

Each skill is one folder with a `SKILL.md`: markdown with a `name` and a `description` at the top.

- **An agent that loads skill folders:** copy `skills/<name>/` to where that agent looks for skills, for one project
  or for all of yours. For Claude Code that is `.claude/skills/` in a project, or an upload to your account.
- **Any other agent:** copy the folders into the project and add lines like these to the file the agent reads its
  instructions from (`AGENTS.md` or similar):

  ```markdown
  Before changing code, read and follow skills/change-evidence/SKILL.md.
  For a long unattended task, also follow skills/long-run-delivery/SKILL.md.
  Before changing a public interface or a second module, follow skills/interface-change-review/SKILL.md.
  ```

A skill states a rule; it does not enforce it. Where a rule must hold (one module per piece of work, frozen
interfaces), back it with a check the agent cannot skip: a hook of that agent, a pre-commit hook or CI.

## Changing a skill

1. Edit `skills/<name>/SKILL.md` here and commit.
2. Copy it again to every place it is used. A copy that differs from this repo is out of date; do not edit it there.

## Rules for the text

- Nothing that only one agent has, and no project names, paths or commands in a skill. Say "the repo's instructions", "an independent
  reviewer", "a guard or approval file". What one project or one agent needs goes in that project's instruction file.
  Each skill says the repo's own rules win where they are stricter.
- The skills are used with Git and SVN: name both where they differ.
- Prefer a check in code (a hook, a test, CI) to another sentence here.

## Licence

[MIT](LICENSE). Copy the skills, change them, and use them with any agent.
