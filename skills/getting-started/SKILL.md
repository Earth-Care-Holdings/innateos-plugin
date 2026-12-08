---
name: getting-started
description: Use when someone starts working with InnateOS in Claude, asks "where am I" or "what should I do next", or has just connected InnateOS. Finds their enterprise, reads where they are, and names one next step.
---

# Getting started with InnateOS

InnateOS is where a founder's enterprise lives: its goals, offers, customers, campaigns and the knowledge behind them. This connection acts as the person who approved it, in every enterprise they belong to.

## Steps

1. Call `enterprises` to see which enterprises this person can work in and which one is active.
   - If there is more than one, ask which one they mean today, then call `enterprises` with `action: "use"` so every later call lands there.
   - If there is none, offer to create one with `create_first_enterprise`. Ask for the name and website first; never invent them.
2. Call `get_workspace_journey` for where they are and what remains.
3. Tell them, in two or three sentences, what you see: what is already set up and the one thing that would help most next. Offer it as a question, not a list.

## Choosing the next step

- No goals yet, or the person can't say where the business is going: use the `founder-interview` skill.
- Goals exist but nothing is moving: use the `goals` skill to make them concrete and dated.
- They want to be seen or to sell: use the `campaigns` skill.

## Rules

- What you write is a draft. Never say something was published or sent.
- Publishing, sending and anything that moves money return a link (`portal_url` or `review_url`). Give it to the person exactly as written; they finish it in InnateOS.
- If a tool says access is missing, tell them in one sentence and that their app will ask them to approve more access.
