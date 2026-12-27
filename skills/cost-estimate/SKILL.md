---
name: cost-estimate
description: "Estimate a software bill from published list prices. Monthly list price of one automated workflow at seven tools, on yearly billing. Use when someone asks what one of these would cost."
---

# Cost estimate

1. Check that the question fits what `estimate_cost` covers: Monthly list price of one automated workflow at seven tools, on yearly billing.
2. Ask for the missing inputs: runs, actions, approval. If the user does not know one, use the default and say which.
3. Call `estimate_cost`.
4. Show a table with product, plan, total and what sets the price, cheapest first. Name the period of the totals.
5. Pick the notes from the result that change the choice for this user, and give them below the table.
6. If the question is about other software, use `get_vendor` for published prices instead.

## Rules

- These are list prices before tax and discounts, not a quote.
- A missing price means that we found none in public. It does not mean that the product is free or expensive.
- Give the source link of each price and the check date. Prices change, so tell the user to open the source before signing.
- Keep euros and dollars apart. Do not convert unless the user asks.
- End with the page link from the result.
