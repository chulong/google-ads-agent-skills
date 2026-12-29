---
name: check-conversion-tracking
description: Check whether Google Ads conversion data can be trusted before cutting spend or changing bids. Use when conversions drop to zero, look too high, differ from the CRM, or when someone asks if tracking works.
---

# Check conversion tracking

Needs the AdOps MCP server (`https://adops.optell.com/api/mcp`). This skill only reads data.

## Steps

1. Call `google_list_accounts` and choose the account. Ask if it is unclear.
2. Call `google_get_live_performance` with `level: "account"` and `days: 30`. Look at the daily trend:
   - **Zero conversions on every day with spend**: tracking may be missing or broken.
   - **Conversions stop on one date while clicks continue**: something probably changed on that date.
   - **More conversions than clicks**: small actions such as page views may be counted as conversions.
   - **A missing date or null value**: unknown, not zero.
3. If `google_get_conversion_health` is available, call it with `days: 30`. List which conversion actions count toward bidding, and any with no recent conversions. This tool reads synced data, so call `google_get_sync_status` and state how old it is.
4. If the user has connected GA4 and Google Tag Manager, call `google_audit_conversion_tracking`. It needs the `ga4:read` and `gtm:read` permissions. If they are missing, skip this step and say so.

## Verdict

Give one of these, with the evidence behind it:

- **Looks usable**: conversions arrive regularly and the counted actions match the business goal.
- **Check first**: you found a gap, a sudden change or a questionable action.
- **Broken or missing**: there is spend and clicks, but no conversions at all.
- **Unknown**: the data could not be read or is too old.

Then list what to check next, most likely cause first. Common causes are a removed tag, a changed thank-you page, a consent banner that blocks tags, or the wrong action set as primary.

Do not call tracking healthy only because a tag exists. A tag can be installed and still not fire.

Until the verdict is "Looks usable", advise against pausing keywords or cutting budgets because of missing conversions.
