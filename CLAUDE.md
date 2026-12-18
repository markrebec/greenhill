@AGENTS.md
@.agents/rules/collaboration.md

# Claude-Specific Notes

- `AGENTS.md` and `.agents/rules/collaboration.md` above are the shared rules — read them, not just this file. This file exists only for Claude-specific pointers that don't belong in either.
- This repo overrides Claude's personal global default of `~/claude/work/<repo-name>/` for session working docs — use `.agents/work/` instead (see `.agents/rules/collaboration.md`).
- Claude's own private, tool-specific memory (workflow preferences, feedback from Mark that doesn't generalize to Antigravity) stays at `~/.claude/projects/<cwd-path>/memory/`, machine-local, outside this repo — distinct from the shared, committed `.agents/memory/`. See `.agents/rules/collaboration.md` → "Shared Memory" for which goes where.
- `.agents/skills/` visibility via Claude's `Skill` tool is unconfirmed — see `.agents/rules/collaboration.md` → "Shared Skills" before assuming a skill there is invokable.
