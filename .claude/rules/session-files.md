# Session files: spec/ and tmp/

Both are gitignored, local-only scratch space.

- Each session uses one folder in each: `spec/<YYYY-MM-DD>-<slug>/` and `tmp/<YYYY-MM-DD>-<slug>/`, with the same slug. Don't write session files anywhere else.
- `spec/` is for planning and scoping a real task being implemented. It is not for brainstorming.
- `tmp/` is for discussion notes and scratch. Keep a `README.md` (index and status) and a `notes.md` (running log), plus one file per topic. Each file should stand on its own, with full context.
- Top-level files in `tmp/` (e.g. `tmp/backlog.md`) are kept across sessions. Put deferred items and todos there.
- Delete a session's folders only when the user explicitly says so. After a PR lands, the code, CLAUDE.md files and rules are the source of truth, not specs.
- Write work for any repo (e.g. financial-tracker) here in the harness, not in the repo.
