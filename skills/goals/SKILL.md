---
name: goals
description: Use when a founder wants to set, review or sharpen goals (OKRs, a 30-day sprint, a quarter, a year) for their enterprise in InnateOS. Drafts objectives with checkable key results for the owner to review and start.
---

# Goals

Goals in InnateOS are a dated cycle of objectives, each with key results written as short statements that can be checked off ("Sign 3 design commissions"), not numbers to track.

## Steps

1. Call `enterprises` to confirm which enterprise, then `grow_read` with `action: "get_plan"` and `action: "status"` to see the current plan, customer profile and pipeline.
2. Ask what should be true by the end of the cycle, and how long the cycle is. If they already did the `founder-interview`, start from what they said there.
3. Propose at most three objectives. For each: a title (what should be true), why it matters in one line, and three to five key results they can check off.
4. Read the draft back and adjust it with them until they say it's right.
5. Call `set_okrs` with `objectives`, plus `cycle_name`, `start_date` and `end_date` when they gave them. Add to an open cycle with `cycle_id` instead of starting a new one when they ask.
6. Tell them the goals are a draft and that they review and start the cycle on the Goals page in InnateOS.

## Rules

- `set_okrs` never overwrites goals a person wrote. If it answers `updated: false`, tell them what you would change and let them decide.
- Tie each key result to an offer, a customer group or a channel they named. A goal nobody can act on this week is too vague.
