# Google Ads agent skills

Skills and workflows that help an AI agent review Google Ads accounts. The agent reads the data and suggests changes. A person approves them.

Works with Claude Code, Codex and other agents that support `SKILL.md` files and remote MCP servers.

## What's inside

| Name | Use it to |
| --- | --- |
| [find-wasted-keywords](skills/find-wasted-keywords/SKILL.md) | Find keywords that cost money but bring no conversions, and propose pauses |
| [check-conversion-tracking](skills/check-conversion-tracking/SKILL.md) | Check whether conversion data can be trusted before you change anything |
| [weekly-account-review](skills/weekly-account-review/SKILL.md) | Compare the last 7 days with the 7 days before and explain what changed |
| [n8n workflow](n8n/README.md) | Run the keyword review every Monday and send it to Slack |

## Set up

The skills read Google Ads through [AdOps](https://adops.optell.com/?utm_source=github&utm_medium=readme&utm_campaign=agent_skills), a remote MCP server. You need an AdOps workspace with a linked Google Ads account. There is a free plan.

### 1. Install the skills

```bash
npx skills add chulong/google-ads-agent-skills
```

Or copy the folders in `skills/` to your agent's skills folder, for example `~/.claude/skills/`.

### 2. Connect AdOps

Claude Code:

```bash
claude mcp add --transport http adops https://adops.optell.com/api/mcp
```

Then run `/mcp` in Claude Code and sign in.

For other clients, create a token in AdOps under **Settings → Access and protections → MCP access**, and add this to your MCP configuration:

```json
{
  "mcpServers": {
    "adops": {
      "type": "http",
      "url": "https://adops.optell.com/api/mcp",
      "headers": { "Authorization": "Bearer YOUR_ADOPS_MCP_TOKEN" }
    }
  }
}
```

Keep the token out of your repository.

### 3. Ask

- "Find keywords that waste money in my Google Ads account."
- "Can I trust my conversion data?"
- "Review my account for last week."

## What the agent can and cannot do

- Reading needs the `google-ads:read` permission. Proposing changes also needs `google-ads:propose`.
- Proposal tools create pending items in AdOps. They do not change Google Ads.
- Keep **Approval mode** on **Review every change** in AdOps. Other modes may apply changes without asking.
- Each proposal call uses one AdOps Agent run. The free plan includes 15 a month.

## License

[MIT](LICENSE)

Google Ads is a trademark of Google LLC. This project is not affiliated with Google or n8n.
