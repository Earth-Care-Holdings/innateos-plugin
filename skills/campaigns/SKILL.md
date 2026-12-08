---
name: campaigns
description: Use when a founder wants to post, promote an offer or event, plan a campaign, or see how their posts are doing across social accounts and pages in InnateOS. Drafts posts per account and returns review links; nothing posts without the person's approval.
---

# Campaigns

An enterprise can post from many accounts: a person's profile and several company pages on LinkedIn, more than one Facebook Page or Instagram account, a newsletter and more. Each post goes out from one account.

## Steps

1. Call `enterprises` to confirm which enterprise.
2. Call `campaign_read` with `action: "integrations"` to see the connected accounts (`accounts[]`, each with an `account_id`) and each network's rules.
   - If an account they want to post from is missing, tell them to connect it in InnateOS. You can't connect accounts from here.
3. Ask what they want to promote, to whom, and from which accounts. If there's an offer or event, read it first (`shop_read` or `funnel_read` with `action: "list"`) so the posts link to something real.
4. Write one post per account, each in that network's voice and length. Show the drafts in the chat first.
5. When they're happy, call `campaign` with `action: "draft_posts"` and `posts`: one entry per account with its `channel`, `account_id` and `body`. Add `media_asset_ids` from `media_read` when they want pictures or video. Use `when` to schedule.
6. Give them each `review_url` exactly as returned. The posts go out only after they approve them there.

## Looking at results

- `campaign_read` with `action: "results_summary"` gives every network's numbers together, and `action: "to_review"` lists what waits for approval or didn't go out.
- Unknown numbers are null, never zero. Say "not known yet" rather than 0.

## Rules

- A LinkedIn post is public. Never use it for a private message or a comment; write those as text for the person to send by hand.
- Never say a post was published. It is a draft until the person approves it.
