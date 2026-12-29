# n8n: weekly keyword waste review

[Watch the walkthrough](https://youtu.be/L4Qn8iZqQn8)

Every Monday, this workflow finds Google Ads keywords that cost money but bring no conversions. AI sorts them into pause, watch or manual review. Pause suggestions become pending proposals in AdOps, and Slack gets a summary with review links.

## Try it without any account

1. Download [google-ads-keyword-waste-review.json](google-ads-keyword-waste-review.json).
2. In n8n, create a workflow and choose **Import from File**.
3. Run **Try with sample data**.
4. Open **Build Slack summary** to see the result.

## Use your own data

1. Create an [AdOps workspace](https://adops.optell.com/?utm_source=github&utm_medium=n8n&utm_campaign=waste_review) and connect Google Ads.
2. In AdOps, go to **Settings → Access and protections → MCP access** and create a token.
3. Add it as a **Bearer Auth** credential in the four AdOps nodes.
4. Connect OpenAI and Slack, then choose your channel in **Send to Slack**.
5. Describe your business in **Settings**.

In AdOps, keep **Approval mode** on **Review every change**, so Google Ads only changes after a person approves.

Tested with n8n 2.50.20 using sample data and mocked OpenAI and Slack steps. Please open an issue if something does not work with your setup.
