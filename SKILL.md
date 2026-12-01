---
name: commit-workflow
description: How to prepare and create git commits for the user - propose a table of messages and files first, wait for approval, commit whole files with short imperative subjects in the repository's own style (gitmoji where the history uses it), run type checks and tests before code commits, fold fixes into unpushed commits, and leave pushing to the user. Use whenever changes are about to be committed, amended or split, including commits in submodules.
---

# Commit workflow

The user reads and approves every commit before it exists. Commits are small, whole and named in the repository's own style; pushing stays with the user.

## Before proposing

1. **Read the history.** Look at the last 20–30 commits and copy their pattern: gitmoji or not (and in which form, character or `:code:`), language, tense, body or no body. Use gitmoji only in repositories whose history uses it, and in new repositories. Codes and meanings: <https://gitmoji.dev/api/gitmojis>.
2. **Check the code.** Before a commit that touches code, run the project's type checker and tests and fix every error first. A green test suite does not show type errors.
3. **Check the content.** No secrets (`.env`, credentials, local settings files), no machine names, user names or local paths in files or messages that are or may become public. If the user asks to commit such a file, warn first.
4. **On the default branch:** create a branch first, unless the repository's history shows direct commits to it.

## Proposing

Show a table and wait for the user's approval:

| # | Files | Message |
|---|---|---|
| 1 | `src/parser.py` | `:bug: Accept empty header lines` |
| 2 | `tests/test_parser.py` | `:white_check_mark: Test empty header lines` |

- **Subject:** imperative, English unless the history differs, about 50 characters (72 at most), the gitmoji not counted. Details belong in the body.
- **Body:** optional bullet list (`- point`) of what changed and why. Leave it out when the user prefers subjects only. One unwrapped line per bullet.
- **Whole files:** each file goes completely into one commit; no partial staging unless the user asks for it.
- **Tests** get their own commit right after the implementation they test.
- **Commits that would not build apart** are merged into one.
- **Attribution lines** (co-author trailers and similar) follow the user's own rule; where the user has said to leave them out, leave them out.

## Committing

- Commit exactly what was approved. If the user edits the message or the table, take their version.
- **Unpushed commits absorb follow-up fixes**: amend, or `fixup` plus autosquash, rewording the body if the content grew, instead of stacking new commits. Ask before rewriting anything already pushed.
- **Never push.** The user pushes.
- After committing, report the hashes and subjects and what remains uncommitted.

## New repositories

- The first own commit of a new repository is `:tada: Initial commit` (in a gitmoji repository), whatever it contains.
- If the hosting service already created a commit with only a licence or README, leave it as it is and put the initial commit on top. Do not squash the two or force-push to merge them.

## Submodules

1. Commit inside the submodule first; the user pushes it.
2. Then commit the updated submodule pointer (and `.gitmodules`, if changed) in the parent repository, so the pointer always refers to a published commit.
