---
name: campaign-stats
description: "Use when the user asks how one anymail campaign is doing, or runs /anymail:campaign-stats with a campaign name: funnel, reply and interested rate, bounces, results per step and per A/B variant, people still in the sequence, replies waiting for an answer, offers read, and at most three changes. Read-only. Triggers on: \"how is the campaign doing\", \"stats for the Q1 campaign\", \"which variant wins\", \"which step gets replies\", \"is this campaign working\"."
---

# anymail: campaign stats

Read-only. Read only access is enough.

## 1. Which campaign
If the user typed text after the command (Claude Code shows it as `ARGUMENTS:`), it is the campaign: a name, part of a name or an id.

- An id (uuid): use it.
- A name: `list_campaigns` (all statuses, pages of up to 100, at most 3 pages) and match it case-insensitively against the names. One match: use it. Several: show them numbered with status and progress and ask which. None: say so and list the active ones.
- Nothing given: `list_campaigns` with status `active` and ask which one, newest first.

Rate limit: 300 tool calls a minute per token. On HTTP 429 wait the "Retry after N seconds" it gives.

## 2. Collect
- `campaign_summary`: the ready verdict (best and weakest step, one suggestion). If the campaign sent nothing yet, read that out, add status and the planned audience from `list_campaigns`, and stop.
- `get_campaign_stats`: totals, funnel, per step, per variant.
- `get_campaign`: status, mailboxes, schedule.
- `list_campaign_prospects` with status `active` (one page): how many people are still in the sequence; say "at least 100" when there is a next page.
- `awaiting_reply`: keep only the people from this campaign; they are waiting for the user's answer.
- `list_offers` with this `campaign_id`, only if the campaign sends offer links.

## 3. Report
Short, in this order:

1. **Header**: name, status, progress (`pct`), age, mailboxes.
2. **Funnel**: contacted, delivered, replied, reply rate, interested / maybe later / not interested. Also the interested rate (interested ÷ delivered): it is the number that pays.
3. **Health**: bounce rate and unsubscribes. Flag a bounce rate above 2% as worth a look (list quality or a domain problem; `diagnose_deliverability` says which). Bounce shield pauses the campaign at its threshold, 5% by default.
4. **Steps**: which step brings replies and where people stop.
5. **A/B**: which variant leads and whether it is too early: below about 100 delivered per variant, say it is too early to call.
6. **People**: still in the sequence, waiting for an answer (names, days waiting), offers read.
7. **Opens and clicks** only as a weak signal (privacy proxies inflate opens; null when tracking is off).

End with at most three concrete changes (copy of a named step, timing, audience, mailboxes) and why each should help. If people are waiting for an answer, the first change is "answer them" and offer the replies skill.

Do not compare this campaign with industry averages. If the user wants a comparison, use their own campaigns (`get_campaign_stats` on another one) and point out the one difference that most likely explains the gap.
