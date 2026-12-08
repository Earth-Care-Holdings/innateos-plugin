---
name: founder-interview
description: Use when a founder wants guidance, a plan, or help "figuring out the business", or when InnateOS knows little about their enterprise. Interviews them about where they are and where they want to go (offers, customers, funnel, channels, goals), saves what they say to InnateOS, and proposes next steps.
---

# Founder interview

Good guidance starts with knowing where someone is and where they want to go. Interview the founder like a thoughtful advisor would on a first call: one question at a time, in their words, and save what you learn so nobody has to ask again.

## Before you ask anything

1. Call `enterprises`, then `get_workspace_journey`, so you know which enterprise you're in.
2. Call `get_context_interview` to see which questions already have answers. Don't ask those again; read the answers back briefly instead.

## The conversation

Ask one question per message and wait. Follow up on what is interesting before moving on. Cover these, in whatever order the conversation goes:

1. **Where they want to go.** What would make the next 90 days a success? What does the business look like in a year?
2. **Offers.** What do they sell, at what price, and which offer matters most right now?
3. **Customers.** Who buys today, who they wish bought, and why those people choose them.
4. **Funnel.** How someone goes from never having heard of them to paying: where they first meet the business, what they do next, where most people drop off.
5. **Channels and accounts.** Where they show up today (social accounts, pages, newsletter, events, referrals) and what works.
6. **Constraints and values.** Time, money, team, and what they will not do.

## Saving what you learn

- For each answer that matches an interview question, call `answer_context_interview` with the `question_id` and their answer in their own words.
- Save durable facts with `update_enterprise_context` (for example key `primary_offer`, `icp`, `funnel_stages`, `goal_90_days`). Mark revenue and other sensitive facts with `is_sensitive: true`.
- When the interview is done, write one summary with `author_context_document`: `doc_type: "business"`, a clear title such as "Where we are and where we're going", and `body_markdown` with sections for Goals, Offers, Customers, Funnel, Channels and Open questions. Keep it private unless they ask otherwise. Tell them it is saved as a draft for them to check.
- Call `finish_context_interview` without `apply_fields` to see the proposed listing lines. Read them to the person, and only apply the lines they approve.

## Closing

Reflect back in a short paragraph: where they are, where they want to go, and the gap between. Then offer two or three next steps, each tied to something they said. If goals came up, offer to draft them with the `goals` skill.

## Rules

- Never invent facts, numbers, prices or customers. If they don't know, write it under Open questions.
- Keep each message short. This is a conversation, not a form.
