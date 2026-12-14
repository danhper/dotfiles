# Dotfiles repository

- Make changes directly in the main checkout; do not create git worktrees or branches.
- Do not commit, push, or open pull requests. Leave changes in the working tree and let the user know what changed.
- Files under `home/` are managed by `homeshick` and symlinked into `$HOME` (use relative symlinks matching existing entries when adding new files).
