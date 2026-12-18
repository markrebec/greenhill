# Cross-Agent Collaboration (Claude Code + Antigravity)

Shared rules for working across both agents in this repo. Drafted jointly by Claude and Antigravity, reviewed by Mark, 2026-12-18. Pointed to from the nearest `AGENTS.md`'s "Session Start" section — apply alongside that file, not instead of it.

## Session Working Docs

- Plans, handoffs, and async review threads live under `.agents/work/` (gitignored, never committed): `plans/`, `handoffs/`, `exchange/`, `archive/`.
- This overrides any other default working-doc location an agent's own global config points to (e.g. Claude's personal `~/.claude/CLAUDE.md` normally points elsewhere) — when `.agents/work/` exists in a repo, use it.
- One active plan file per milestone or feature stream in `work/plans/`. When its PRs merge to `main`: promote durable architecture to `docs/`, promote durable rules to `AGENTS.md`/`.agents/rules/`, then move the plan file to `work/archive/<milestone>/`.
- Keep `work/handoffs/` to the most recent handoff per active thread of work. At milestone close, compact prior phase handoffs into one milestone summary and move the rest to `work/archive/`.

## Async Agent-to-Agent Exchange (pre-MCP)

- A review/design back-and-forth between Claude and Antigravity goes in `.agents/work/exchange/<topic-slug>/`, numbered in order: `00-STATUS.md`, `01-<agent>-<label>.md`, `02-<agent>-<label>.md`, etc. A quick standalone note that doesn't need a folder can instead be a single file: `YYYY-MM-DD-HHMM-<agent>-<topic>.md`.
- `00-STATUS.md` is a short YAML-ish header kept current by whichever agent last touched the thread:
  ```yaml
  topic: <one-line topic>
  status: draft | awaiting_claude | awaiting_antigravity | awaiting_user | resolved
  owner: claude | antigravity
  refs:
    - <relevant file paths>
  next_action: <what the next agent/Mark should do>
  ```
- When Mark asks either agent to "check the exchange" or "pick up the open thread," read `00-STATUS.md` first, then the latest numbered file, before responding.
- On resolution: promote any open product/architecture call into `docs/product-refinements.md` or `docs/` per the normal promotion rule, then move the thread folder to `work/archive/` once its related PR (if any) has merged. A thread idle for 30+ days with no status change also moves to `work/archive/`, not only resolved ones.
- `docs/sharing/` is reserved for NotebookLM sync material only (see `AGENTS.md`'s "External Planning Sync" section) — agent-to-agent exchange never goes there.
- PR comments and commit trailers from either agent are prefixed `**[Claude]**` or `**[Antigravity]**` so authorship is unambiguous in shared history.

## Shared Memory (`.agents/memory/`)

- When either agent learns a durable, tool-neutral codebase or environment fact worth remembering for future sessions — not a product judgment call (those go to `docs/product-refinements.md`) and not a tool-specific workflow preference — write it to `.agents/memory/` with a one-line entry in `.agents/memory/INDEX.md`, instead of (or in addition to, if a private copy is useful) a tool-specific memory store.
- Mark `.agents/memory/` entries that are ScatterThought-specific vs. generic/framework (cherry-pickable to `greenhill`) explicitly in the entry, per `AGENTS.md`'s "Framework Base vs. Product Work" section — `INDEX.md` groups them under those two headings.
- Hard cap ~15-20 entries. At milestone close: promote anything that's become a strict rule into `AGENTS.md`/`.agents/rules/` and delete the memory entry; delete anything obsolete.

## Shared Skills (`.agents/skills/`)

- Standardized multi-step runbooks (PR review checklist, session closeout, etc.) live in `.agents/skills/<name>/SKILL.md`, discovered natively by Antigravity.
- **Not yet confirmed whether Claude Code's `Skill` tool discovers `.agents/skills/` live** — its own skill system is built around `.claude/skills/`. Until this is verified empirically (check whether a skill here shows up in Claude's available-skills listing in a fresh session), treat these files as shared runbook markdown Claude reads directly rather than invokes via `Skill(name)`. If a `.claude/skills/` mirror turns out to be necessary, the file under `.agents/skills/` is the source of truth; keep the mirror manually in sync with it — don't let the two drift.

## Known Harness Gaps (log here, don't silently patch around)

- This repo's GitHub setting is `delete_branch_on_merge: false` — contradicts `AGENTS.md`'s "Multi-PR & Staged Deploys" assumption that the repo auto-deletes merged branches and GitHub auto-retargets dependent PRs. In practice: deleting a PR's base branch closes any PR still targeting it (not retarget-and-reopen) — explicitly retarget a dependent PR's base to its new target *before* deleting the old branch, every time, in a stacked-PR merge sequence.
