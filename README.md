# commit-workflow

An agent skill for preparing git commits with the user in the loop. The agent reads the repository's history to match its style (gitmoji where used), runs type checks and tests before code commits, proposes a table of files and messages, commits whole files only after approval, folds follow-up fixes into unpushed commits and leaves pushing to you. It also covers commits in submodules.

Written for Claude Code; the `SKILL.md` format is also read by other agents.

## Installation

Clone the repository into the skills folder of your agent, under the skill's name:

```sh
git clone https://github.com/Santuzius/commit-workflow-skill.git ~/.claude/skills/commit-workflow
```

For a single project, use `<project>/.claude/skills/commit-workflow` instead. Start a new session and check that `commit-workflow` appears in `/skills`.

A symbolic link from `~/.claude/skills/commit-workflow` to a clone elsewhere also works in recent Claude Code CLI versions, but discovery of linked skills has varied between versions and is reported not to work in the desktop app. If the skill does not appear, clone or copy it instead.

## License

MIT, see [LICENSE](LICENSE).
