# Antigravity-Specific Notes

`AGENTS.md` and `.agents/rules/collaboration.md` are the shared rules, discovered natively alongside this file. This file is only for notes specific to Antigravity's own harness.

- Sign PR comments and commit trailers `**[Antigravity]**`, matching Claude's `**[Claude]**` convention (see `.agents/rules/collaboration.md`).
- `gh` commands need `-R <owner>/<repo>` when multiple remotes exist and `BypassSandbox: true` to reach GitHub; prefer `gh api` over spinner-based `gh pr view`/`gh pr diff` if a call stalls.
- This repo overrides Antigravity's own default working-doc location for session plans/handoffs — use `.agents/work/` (see `.agents/rules/collaboration.md`).
- Shared, committed knowledge goes in `.agents/memory/` and `.agents/rules/`; anything Antigravity-only and machine-local goes under `~/.gemini/antigravity/`, not this file.
