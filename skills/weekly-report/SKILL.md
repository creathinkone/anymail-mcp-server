---
name: weekly-report
description: "Use when the user wants a summary of all their anymail outreach for a period, or runs /anymail:weekly-report: every active campaign side by side, replies and interested people, offers read, hot accounts, deliverability problems, plan usage and the priorities for the next week. Read-only. Triggers on: \"weekly report\", \"how did outreach go this week\", \"summary for the team\", \"compare my campaigns\", \"what happened since Monday\", \"which accounts are hot\"."
---

# anymail: weekly report

Read-only. Read only access is enough.

If the user typed text after the command (Claude Code shows it as `ARGUMENTS:`), it is the period ("last 14 days", "since 1 December") or a scope ("only the DACH campaigns"). Default: the last 7 days. Turn the period into an ISO 8601 date for `since`.

Rate limit: 300 tool calls a minute per token. On HTTP 429 wait the "Retry after N seconds" it gives.

## Collect
- `list_campaigns` with status `active`, then `paused`. For each (at most 10; with more, ask which matter or take the 10 most recently updated): `campaign_summary` and `get_campaign_stats`.
- `list_replies` with `since`, once with classification `interested` and once `neutral` (pages up to 100). Count them per campaign.
- `awaiting_reply`: who is still waiting for an answer.
- `list_offers` with `updated_since`: offers opened or read in the period.
- `list_companies` with temperature `hot`; `daily_briefing` with `since` and mode `full` for what rose the most.
- `list_mailboxes`: mailboxes in `error`, `paused` or `frozen`, and domains failing SPF, DKIM or DMARC. Call `diagnose_deliverability` only if something is wrong.
- `get_plan`: contacted people this month against the plan.

## Report
One page, in this order:
1. **Headline**: two sentences on the period: interested replies, calls to book, the biggest problem.
2. **Campaigns** side by side in a table: status, delivered, reply rate, interested, bounce rate, one-word verdict. Totals for the week are counts of replies and offers in the period; campaign rates are lifetime (the stats have no date filter), so label them so.
3. **People**: interested replies with name and company; who is waiting for an answer and for how long.
4. **Offers**: who read which offer and how far.
5. **Accounts**: hot companies and why (recent engagement, not intent).
6. **Sending health**: mailboxes or domains with problems, bounce rates above 2%, paused campaigns and why.
7. **Plan**: usage against the limit; the overage is billed, campaigns are not stopped.
8. **Next week**: at most three priorities, most valuable first (usually: answer the people waiting, fix the weakest step of the best campaign, start the next segment).

Do not rank campaigns with very different audiences as if they were comparable. The user may paste the report into a team channel, so keep names of prospects only where an action is needed.
