# coding-harness
My Claude Code harness for organizing workflows, auxiliary skills, and documentation standards.

It wraps my project repos (currently just [financial-tracker](https://github.com/MohTaher108/financial-tracker)). Each one is cloned inside this folder and gitignored here. Always launch Claude Code from this folder.

## Three levels of Claude config
| Level | Location | Holds |
|---|---|---|
| Global | `~/.claude/` | Personal and secure setup only |
| Harness | this repo: `CLAUDE.md`, `.claude/` | Reusable project management: workflow rules and skills, auxiliary skills, permissions |
| Repo | `<repo>/CLAUDE.md`, `<repo>/.claude/rules/` | Docs and rules specific to that repo |

If it isn't clearly specific to one repo, it goes in the harness. Claude Code only loads `settings.json` from the launch folder, so all settings and permissions live here. A repo's `CLAUDE.md` and rules load once Claude works on files in that repo.

## Layout
```
CLAUDE.md          # harness-wide guidance
.claude/rules/     # process rules (loaded every session)
spec/              # gitignored: task specs, one folder per session
tmp/               # gitignored: session notes, one folder per session, plus retained top-level files
<repo>/            # gitignored: wrapped repos, each its own git repo
```
Grow this only as real needs come up.
