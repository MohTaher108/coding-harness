# Git workflow

- Never push to `main`. Every change goes on a branch named `mohammad/<short-desc>` and lands through a PR.
- Only the user merges. Never merge PRs or enable auto-merge. PRs are squash-merged, and GitHub deletes the branch.
- Before handing a PR over, make sure it's ready to merge:
  - pre-commit and tests pass (where they exist)
  - the branch is up to date with `main`
  - the diff contains only what the PR is about
  Then share the link.
- Never bypass pre-commit (`--no-verify`).
- Commit messages and PR descriptions: short and concise. A PR description is a few lines on what changed and why.
