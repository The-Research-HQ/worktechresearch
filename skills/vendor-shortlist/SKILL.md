---
name: vendor-shortlist
description: "Build a shortlist of workplace software from sourced records. Use when someone is choosing, replacing or shortlisting workplace software and names needs, a budget or a category."
---

# Vendor shortlist

1. Call `list_categories` and choose the category. If two fit, ask the user which one.
2. Call `list_requirements`. Match the user's needs to the keys. Show the match in one line and name each need that no key covers.
3. Call `find_vendors` with the keys.
4. Show three to five products: what they meet, what is missing, the published price. Name the requirement that ruled out the most products.
5. If no product meets everything, say so and show which need to drop to get a list.

## Rules for every answer

- Use only what the connector returns. Never fill a gap from memory.
- Put the source link and the check date beside each price or claim.
- "not found" means that no public page says so. Write "we found no public page", never "it does not have this".
- "not checked" means that nobody looked. Say so.
- The desk score comes from public pages, not from tests. Say this once if you use it.
- End with the page link from the result, so the user can share or check it.
