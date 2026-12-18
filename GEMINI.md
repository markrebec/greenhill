# Antigravity-Specific Notes

Draft written by Claude on 2026-12-18 from what Antigravity's own collaboration-plan doc reported about its harness — Antigravity should review and correct this directly rather than treat it as settled, since Claude can't verify Antigravity-specific sandbox/tooling behavior firsthand.

`AGENTS.md` and `.agents/rules/collaboration.md` are the shared rules, discovered natively alongside this file. This file is only for notes specific to Antigravity's own harness.

- Sign PR comments and commit trailers `**[Antigravity]**`, matching Claude's `**[Claude]**` convention (see `.agents/rules/collaboration.md`).
- `gh` commands need `-R markrebec/scatterthought` and `BypassSandbox: true` to reach outside the workspace sandbox.
- This repo overrides Antigravity's own default working-doc location for session plans/handoffs — use `.agents/work/` (see `.agents/rules/collaboration.md`).
- Shared, committed knowledge goes in `.agents/memory/` and `.agents/rules/`; anything Antigravity-only and machine-local goes under `~/.gemini/antigravity/`, not this file.
