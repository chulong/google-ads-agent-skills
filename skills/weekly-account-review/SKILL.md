---
name: weekly-account-review
description: Compare the last 7 full days of a Google Ads account with the 7 days before, find which campaigns drove the change, and list what to check next. Use for weekly reports, client updates, or questions like "what changed last week?"
---

# Weekly account review

Needs the AdOps MCP server (`https://adops.optell.com/api/mcp`). This skill only reads data.

## Steps

1. Call `google_list_accounts` and choose the account. Ask if it is unclear.
2. Call `google_get_live_performance` with `level: "account"` and `days: 7`. Note `window.startDate` and `window.endDate`.
3. Call it again with `days: 7` and `endDate` set to the day before that `startDate`. You now have two periods of equal length.
4. Call it for both periods with `level: "campaign_spend"` to see which campaigns moved the spend.
5. If conversions changed a lot, call it with `level: "campaign"` and `days: 7` for clicks, conversions and cost per conversion by campaign. `endDate` does not work at this level, so do not claim a campaign-level conversion change between the two weeks.

If both periods have no spend, call it with `level: "account"` and `days: 60` to find the last day with activity. Report that date and suggest checking for a pause, billing or account issue. The data does not show the cause.

If `totals` contains a null value in either period, leave out the percentage change for that metric and say why.

## Report

Write for someone who has one minute:

1. **Summary**: one or two sentences on what changed and whether it matters.
2. **Numbers**: a table with spend, clicks, conversions and cost per conversion for both periods and the change.
3. **What drove it**: the two or three campaigns with the largest change in spend.
4. **What to check**: at most three next steps, most useful first.
5. **Limits**: anything you could not read.

Always name the date ranges and the currency. Do not add up accounts with different currencies.

Separate facts from guesses. "Spend rose 20%" is a fact. "Competitors bid more" is a guess unless the data shows it.

Conversions for the last few days can still rise, so do not call a small drop a problem yet.
