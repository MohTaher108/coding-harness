# Confidential data

Real personal data (e.g. bank statements) lives in a wrapped repo's `data/confidential/` and must never reach Claude's context.

- Never read, search, list or open anything under `data/confidential/`, whether with tools, Bash, scripts or subagents.
- Never run an app or script on real data. Its output would bring the data into the conversation. Use `data/mock/` only; the user runs things on real data themselves.
- If a task seems to need real data, stop and ask the user.

Deny rules (global, harness and repo settings) and a Bash hook (`.claude/hooks/block-confidential.sh`) enforce this as a backstop. They don't make it OK to try.
