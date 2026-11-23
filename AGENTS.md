# Agent Instructions

This project uses **bd** (beads) for issue tracking. Run `bd onboard` to get started.

## Quick Reference

```bash
bd ready              # Find available work
bd show <id>          # View issue details
bd update <id> --status in_progress  # Claim work
bd close <id>         # Complete work
bd sync               # Sync with git
```

## Landing the Plane (Session Completion)

When ending a work session:

1. **File issues for remaining work** - Create issues for anything that needs follow-up
2. **Run quality gates** (if code changed) - Tests, linters, builds
3. **Update issue status** - Close finished work, update in-progress items
4. **Commit and push only when Julen asks.** To push, use the procedure in `CLAUDE.md` > Gotchas > Push: `gh` is logged in
   as another account, so a plain `git push` fails. Integrate upstream with `git merge`, not
   rebase. A push to an explicit URL does not move `refs/remotes/origin/*`, so confirm with
   `git fetch <url> master` and compare `HEAD` with `FETCH_HEAD` instead of `git status`.
5. **Hand off** - Report changed files, validation, issue status and anything left unpushed, with the exact push command.

