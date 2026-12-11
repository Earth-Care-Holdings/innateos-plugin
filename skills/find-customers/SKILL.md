---
name: find-customers
description: This skill should be used when the user wants new customers, leads or prospects through InnateOS, for example "find 10 customers like our best one", "build a lead list", "who should we sell to", "find businesses like X near Y", or "add these prospects to the CRM".
---

# Find customers in InnateOS

Work in the enterprise the person names (call `enterprises` if unsure). Draft first; anything that sends, publishes or spends waits for their yes in InnateOS Decide. Never quote prices.

1. **Define the ideal customer.** Ask which customer is their best one, or read it from `list_crm_accounts` / `list_deals` and `get_business_context`. Write the profile in two or three lines: type of business, size, place, what they buy and why.
2. **Confirm scope**: how many leads (default 10), which places, and any exclusions. One question at most if the request already says this.
3. **Search.** Use `leads` (or `leads_read` to read existing lists) and `search_directory` for enterprises already on Earth Care Network. Prefer businesses that fit the enterprise's values as well as its offer.
4. **Present a short ranked list**: name, place, why it fits, and a public website or profile link where one was found. Never invent contact details.
5. **Save only with agreement.** Create a sales list or CRM records (`crm_records`, `add_list_members`) after the person says which leads to keep. CRM edits apply at once, so name what will be added first.
6. **Outreach stays a draft.** Draft invitations or emails with the outreach tools; anything that sends returns a `portal_url` for the person to finish in InnateOS.

If a lead tool is missing, call `get_more_tools`.
