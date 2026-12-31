# AGENTS.md

This repo is one Agent Skill, `skills/gushot/`, and one subagent, `agents/gushot-runner.md`. kwav uses them for `/kwav guide`. To take screenshots, follow the skill's `SKILL.md`. The rules below are for changing the skill itself.

This skill must work on its own and when any agent or skill calls it. kwav is one caller, never a requirement: do not make a step depend on kwav being installed, on its files, or on another skill. Anything from another skill is optional input with a fallback, and the subagent talks about "the caller", not kwav.

## Branches

The same in all seven repos of the family. GitHub keeps two branches: `main` is what users install, `development` is where the work happens.

- Commit on `development`. For a large or risky change, start a short branch from `development`, merge it back, and delete it.
- Changes reach `main` only through a pull request from `development`, merged when `check` is green. CI may not run on a plain push to `development`, so run the tests before you push.
- Merge with a merge commit: `gh pr merge --merge`. Squash and rebase create new commits on `main`, and the two branches drift apart. Leave out `--delete-branch`, because `development` stays.
- Right after the merge, bring `development` up to date:

  ```
  git switch development && git pull --ff-only
  git fetch origin && git merge --ff-only origin/main && git push
  ```

- Never force push `main` or `development`. If `--ff-only` fails, stop and look at the commits that differ.
- An agent commits, pushes, and merges only when asked.

## Code style

Write code that a programmer who has never seen this repo can follow.

- English for everything in code: names of files, functions, variables, and tests, plus comments, docstrings, log lines, and commit messages. Text shown to the user, and the content of a skill, may be Indonesian. Keep that text apart from the logic.
- Names say what a thing is or does: `parse_report`, not `proc` or `data2`. Follow the language's convention (PEP 8 for Python, camelCase for JavaScript).
- One function, one job. Return early instead of nesting deeply. Give a number or string with a special meaning a named constant.
- Comments explain why, not what. Delete dead code instead of commenting it out.
- Use the standard library and helpers that already exist before adding a dependency or an abstraction. Pin the dependencies you do add.
- Validate input from users, files, and the network. Error messages say what went wrong and what to do. Never swallow an error silently.
- No secrets in code, logs, or tests. Never build a shell command or SQL query by joining strings with input.
- Logic that can break gets a test. Run the tests before every commit.
- Older code that is still in Indonesian: do not mix languages in one file. Translate the whole file in its own commit, with no change in behavior, before adding to it. Command flags, config keys, file formats, and status words that users or other skills rely on keep their names, unless the old name keeps working as an alias.
