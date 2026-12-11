---
name: write-newsletter
description: This skill should be used when the user wants to write, plan or send a newsletter, article or update through InnateOS, for example "write this month's newsletter", "draft an update for our community", "turn this into a newsletter", or "what should we write about".
---

# Write a newsletter in InnateOS

Work in the enterprise the person names (call `enterprises` if unsure). Draft first; anything that sends, publishes or spends waits for their yes in InnateOS Decide. Never quote prices.

1. **Read the voice and recent work.** Call `brand_kit_read` (or the brand tool) for tone and colours, `newsletter_read` and `list_articles` for past issues, so the new issue does not repeat them.
2. **Pick the topic.** If the person has none, call `propose_article_topics` and offer three, each in one line, tied to the enterprise's goals and recent news.
3. **Draft the issue** in the reply first: subject line, a short opening, two or three sections, and one clear call to action. Write in the enterprise's voice, plainly, without hype.
4. **Revise** with the person, then save with `newsletter` (or `draft_article`). It is a draft, marked Seeded; never say it was sent.
5. **Hand off sending.** Sending or publishing returns a `portal_url`; give it exactly as returned so the person reviews the audience and sends it in InnateOS.

If a newsletter tool is missing, call `get_more_tools`.
