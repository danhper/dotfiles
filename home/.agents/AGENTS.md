# Working in any repository

These are my defaults for every repository. When a repository's own
instructions (its AGENTS.md, CLAUDE.md, README or contributing guide) say
something different, follow the repository.

## Worktrees

- Make every change in its own git worktree on its own branch, never in the
  main checkout, unless I explicitly ask you not to. Read-only work, such as
  answering a question or investigating, can stay where it is.
- Branch from the up-to-date default branch (`git fetch origin` first) and name
  the branch after the change.
- Put the worktree where the repository says. Otherwise use
  `.agents/worktrees/<name>` at the repository root (Claude Code:
  `.claude/worktrees/<name>`). My global gitignore covers both.
- `git worktree add` leaves your shell in the main checkout. Move into the new
  worktree before working there.

## Finishing work

- When the work is done and its checks pass, commit it, push the branch and
  open a pull request ready for review, not a draft. Don't wait to be asked.
- Commit only your own changes and leave unrelated ones alone.
- In the PR description, say what changed and why, which checks ran, and
  anything you could not verify.
- Before pushing more commits to an existing PR, check it hasn't been merged
  (`gh pr view <number> --json state`).
- If you can't push or open a PR (no remote, no access, not on GitHub), commit
  on the branch and tell me what is left.

## Session history

When looking for what happened in earlier agent sessions (what was done before,
how a problem was solved, past decisions, work on another machine), start with
`isess` before reading transcripts or logs directly. It indexes Claude Code,
Codex, Cursor and Antigravity sessions from every synced machine:

- `isess search <terms>`, narrowed with `--here` (this repository), `--agent`,
  `--branch`, `--file` or `--since`, and `-C <n>` for surrounding messages.
- `isess list` for recent sessions, `isess show <id>` to read one.
