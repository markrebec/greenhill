---
name: session-handoff
description: Write a session handoff, or compact/promote existing handoffs and plans at milestone close. Use at session end, before compaction, or when switching work types.
---

# Session Handoff

Full context on where things live: `.agents/rules/collaboration.md` → "Session Working Docs". This file is the step-by-step runbook.

## Writing a handoff

Write to `.agents/work/handoffs/handoff-<date>-<topic>.md`. Include, every time:

- What changed, with file paths — not just narrative.
- Every decision made, with the reasoning behind it (so a future reader can judge whether it still holds, not just what was decided).
- Every open question, explicitly marked `OPEN` (genuinely undecided) or `ASSUMED` (a call was made but not confirmed with Mark).
- The exact next action — the first concrete thing the next session should do, not a vague "continue the work."
- If this handoff corresponds to a plan phase, a pointer to the handoff's own path added to that plan's implementation-progress section.

## At milestone close (PRs merged, plan complete)

1. Distill any durable architecture or product reasoning out of the plan/handoffs into `docs/` (if architecture) or `docs/product-refinements.md` (if a product/behavioral finding) or `AGENTS.md`/`.agents/rules/` (if a prescriptive rule) — working docs are not where durable knowledge should live long-term.
2. Compact the phase-by-phase handoffs for that milestone into one summary handoff covering the whole arc.
3. Move the milestone's plan file and the superseded phase handoffs to `.agents/work/archive/<milestone>/`.
4. Leave only the compacted summary (or nothing, if there's no new active work) in `.agents/work/plans/` and `.agents/work/handoffs/`.

## Reading at session start

Read the newest file in `.agents/work/handoffs/` (not `archive/`) if one exists, before anything else. Load only the files it references — don't eagerly read everything it points to up front.
