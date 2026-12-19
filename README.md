# anymail MCP server

Remote [Model Context Protocol](https://modelcontextprotocol.io) server for [anymail](https://anymail.watch), a cold email outreach tool. It lets an MCP client (Claude, Cursor, or anything that speaks Streamable HTTP) manage prospects, campaigns, replies, mailboxes and webhooks in your anymail workspace.

This repository is the public distribution of the anymail MCP server: the MCP Registry manifest, a plugin for Claude Code, Claude (web and desktop) and Cowork with 12 commands. The server itself is hosted by anymail and its source is proprietary.

| | |
|---|---|
| Endpoint | `https://app.anymail.watch/api/mcp` |
| Transport | Streamable HTTP, stateless |
| Auth | OAuth (sign in to anymail in the browser), or `Authorization: Bearer <token>` with a workspace API token (anymail → Settings → Integrations → API keys) |
| Scope | Exactly what the anymail REST API v1 allows: same validation, workspace isolation and rate limit |

## Install the plugin

The plugin connects the MCP server and adds the commands below. The same plugin works in Claude Code, in Claude on the web and desktop, and in Cowork.

Claude Code:

```
/plugin marketplace add creathinkone/anymail-mcp-server
/plugin install anymail@anymail
```

Or from the shell: `claude plugin install anymail --marketplace creathinkone/anymail-mcp-server`. Then run `/mcp`, select `plugin:anymail:anymail` and **Authenticate**: you sign in to anymail in the browser and pick the workspace and access level. No API key to copy.

Claude (web, desktop) and Cowork: **Customize**, **Plugins**, add the marketplace `creathinkone/anymail-mcp-server` and install `anymail`. Sign in to anymail when Claude asks to connect it. Skills need code execution turned on; on Team and Enterprise an admin may have to allow plugins.

## Install in Gemini CLI

```bash
gemini extensions install https://github.com/creathinkone/anymail-mcp-server
```

Gemini CLI connects to the hosted server and asks you to sign in to anymail on first use.

## Commands

Type `/` and pick a command, or just ask in plain words ("how is the Q1 campaign doing?"): the matching one loads by itself. In Claude Code the commands are namespaced by the plugin, for example `/anymail:campaign-stats Q1 DACH`. Each command asks for what is missing and answers its own questions with data from your workspace (campaigns, prospects, mailboxes, replies). Nothing sends email or cannot be undone without your OK in the chat.

| Command | What it does |
|---|---|
| `/anymail:create-campaign` | Asks what kind of campaign (new outbound, re-engagement, maybe later, warm accounts, offer sequence, event), the goal and how many people that needs based on your past campaigns, then picks prospects and mailboxes from the workspace, writes and scores the sequence, and starts it only when you say so. |
| `/anymail:campaign-stats <campaign>` | One campaign: funnel, reply and interested rate, bounces, steps, A/B variants, people still in the sequence, replies waiting for you, offers read, three changes. Read-only. |
| `/anymail:weekly-report [period]` | All active campaigns side by side, interested replies, offers read, hot accounts, sending problems, plan usage, three priorities for next week. Read-only. |
| `/anymail:follow-up [campaign or company]` | Who needs a next touch now (waiting for you, offer read without a reply, maybe later whose date has come, hot accounts) with a draft for each; sends the approved ones. |
| `/anymail:offer <person or company>` | Writes an offer as a tracked page, shows the link and the email, sends after your OK. Also: who read which offer. |
| `/anymail:replies [campaign]` | Unread replies in groups, classification fixes with your OK, drafts for the interested ones, sends the approved ones. |
| `/anymail:research-to-campaign` | A list from Apollo, Clay or a CSV: checked against anymail history and today's capacity, sequence scored with `check_message`, started after approval. |
| `/anymail:import` | A pasted list or CSV into prospects: maps fields, skips duplicates and bad rows, enrols in batches of up to 200. |
| `/anymail:mailboxes` | Connects one mailbox or imports up to 100 with SMTP/IMAP, signatures and sending settings: dry run first, then a domain check. |
| `/anymail:hygiene` | Blocks addresses or domains, checks SPF/DKIM/DMARC and mailbox limits, pauses campaigns, handles GDPR erasure. |
| `/anymail:context` | When a company, domain or email comes up, checks the account quietly and speaks up only if it is hot, suppressed or reading your offer. Read-only. |
| `/anymail:pipeline` | A full outbound loop with other connected tools: find and enrich people (FullEnrich, Clay, Apollo...), import, launch, hand interested replies to your CRM. |

Upgrading from 1.x: the commands lost their `anymail-` prefix (the plugin name already says it), `anymail-campaign` is now `create-campaign` and `anymail-report` is split into `campaign-stats` and `weekly-report`.

The server's own [MCP prompts](https://developers.anymail.watch/mcp-server/#prompts) work without the plugin, for example `/mcp__anymail__campaign_report` in Claude Code.

## Connect the MCP server only

Claude Code:

```bash
claude mcp add --transport http anymail https://app.anymail.watch/api/mcp \
  --header "Authorization: Bearer <token>"
```

Cursor (`.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "anymail": {
      "url": "https://app.anymail.watch/api/mcp",
      "headers": { "Authorization": "Bearer <token>" }
    }
  }
}
```

Full guide, other clients and the complete tool list: https://developers.anymail.watch/mcp-server/

## Tools and access

The server has 71 tools, 35 of them read only, and 7 prompts. An agency connects once from a personal account and passes `workspace_id` to act on a client (`list_workspaces`, `list_agency_clients`, `create_client_report_link` for a read-only client report link).

Read: `list_prospects`, `get_prospect`, `search_prospects`, `list_campaigns`, `get_campaign`, `get_campaign_stats`, `list_replies`, `list_inbox_messages`, `list_mailboxes`, `list_webhooks` and more.
Write: `create_prospect`, `create_campaign`, `start_campaign`, `pause_campaign`, `enrol_prospects`, `reply_to_message`, `classify_reply`, `create_webhook` and more.
Every write tool is marked with `destructiveHint`, so the client asks before a change. Tools that send email or reach another service, such as `start_campaign`, `reply_to_message` and `create_offer`, are also marked with `openWorldHint`.

When you sign in you pick what the assistant can do: **Read only**, **Drafts** (the default: it adds prospects and prepares campaigns, a person on your team starts and sends) or **Full** (it can also start campaigns, send replies and offers), with an optional limit of new contacts per day. API tokens have the same three levels.

## Checking the commands

`scripts/check-tools.py` verifies that every tool a command mentions exists on the server:

```bash
ANYMAIL_API_TOKEN=<token> python3 scripts/check-tools.py
```

## License

The files in this repository are MIT licensed.
