# Coding skills for Claude

The skills that govern how Claude changes code. This repo is the one place they are edited; every other copy is
made from here.

| Skill | Use |
|---|---|
| [change-evidence](skills/change-evidence/SKILL.md) | Every code change: risk level, tests that can fail, a report a person can review |
| [long-run-delivery](skills/long-run-delivery/SKILL.md) | Long unattended runs: setup, work loop, what to do when stuck, final checks |
| [interface-change-review](skills/interface-change-review/SKILL.md) | Before any public interface or cross-module change: produces a change request for a person |

The three refer to each other by name, so keep the names.

## Changing a skill

1. Edit `skills/<name>/SKILL.md` here and commit.
2. Copy it to where it is used:
   - **Claude account** (all your sessions): upload the skill folder again in Claude's settings, replacing the old one.
   - **A project** (everyone who works in it): copy the folder to that project's `.claude/skills/<name>/`.

A project copy that differs from this repo is out of date. Do not edit it there.

## Rules for the text

- The skills are used in several repos and with Git and SVN: keep project names, paths and commands out of them.
  What one project needs goes in that project's `CLAUDE.md`. Each skill says the repo's own rules win where they
  are stricter.
- Prefer a check in code (a hook, a test, CI) to another sentence here. A skill states the rule; it does not
  enforce it.
