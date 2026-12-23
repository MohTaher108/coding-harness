# Wrapped repos

Each wrapped repo (e.g. `financial-tracker/`) is its own git repo, and this harness gitignores it.

- Search tools that respect gitignore skip wrapped repos when run from the harness root. Pass the repo path explicitly (e.g. search in `financial-tracker/`).
- Run git and `gh` commands from inside the repo's folder. Its branches and PRs are separate from the harness's.
- Before working in a repo, read its `CLAUDE.md`. Repo-specific docs and rules live in the repo (`<repo>/CLAUDE.md`, `<repo>/.claude/rules/`). Everything else lives in the harness.
