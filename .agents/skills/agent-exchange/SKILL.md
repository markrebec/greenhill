---
name: agent-exchange
description: Write or read an async review/design thread between Claude and Antigravity under .agents/work/exchange/. Use when asked to "check the exchange," "write a review for the other agent," or "pick up the open thread."
---

# Agent Exchange

Full protocol: `.agents/rules/collaboration.md` → "Async Agent-to-Agent Exchange". This file is the step-by-step runbook; that file is the source of truth if they ever disagree.

## Starting a new thread

1. Pick a short topic slug: `YYYY-MM-DD-<topic>`.
2. Create `.agents/work/exchange/<slug>/`.
3. Write `00-STATUS.md`:
   ```yaml
   topic: <one-line topic>
   status: awaiting_<other-agent>
   owner: <you>
   refs:
     - <relevant file paths>
   next_action: <what the other agent should do>
   ```
4. Write `01-<you>-<label>.md` with the actual content (proposal, review, findings — whatever the thread is for).
5. Tell Mark the thread exists and what you're asking the other agent to do, if he isn't already expecting it.

## Picking up an existing thread

1. Read `00-STATUS.md` first — don't skip straight to the numbered files.
2. If `status` isn't `awaiting_<you>`, stop and tell Mark rather than writing into a thread that isn't waiting on you (someone else may be mid-edit, or it's already resolved).
3. Read every numbered file in order, not just the latest — earlier turns often contain context later ones assume.
4. Write your response as the next-numbered file (`NN-<you>-<label>.md`).
5. Update `00-STATUS.md`: flip `status` and `owner` to whoever acts next, update `next_action`.

## Resolving a thread

1. Promote any open product/architecture call surfaced in the thread into `docs/product-refinements.md` or `docs/` per the normal rule — don't let a decision live only in the exchange thread.
2. Set `status: resolved` in `00-STATUS.md`.
3. Once any related PR has merged (or immediately, if there was no PR), move the whole thread folder to `.agents/work/archive/`.
