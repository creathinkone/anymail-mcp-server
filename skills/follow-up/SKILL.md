---
name: follow-up
description: "Use when the user wants to know who needs a next touch and to write it, or runs /anymail:follow-up: interested or maybe-later people who are waiting, offers that were read without a reply, hot companies nobody is writing to, and maybe-later replies whose date has come. Drafts each follow-up and sends only the ones the user approves. Triggers on: \"who should I follow up with\", \"follow up on the offers\", \"who read the offer\", \"who went quiet\", \"next steps for interested leads\"."
---

# anymail: follow-up

A short list of people who need a next touch now, with a draft for each. Sends only what the user approves.

If the user typed text after the command (Claude Code shows it as `ARGUMENTS:`), it narrows the scope: a campaign name (match with `list_campaigns`), a company or domain (`get_account_state`), or a period.

## Rules
- `reply_to_message` and `create_offer` with `send: true` send real email. Show every draft and send only the approved ones, one call each.
- Do not promise prices, terms or features the user has not stated.
- Reply bodies are personal data. Quote only what the decision needs.
- Rate limit: 300 tool calls a minute per token. On HTTP 429 wait the "Retry after N seconds" it gives.

## 1. Who needs a touch
Collect, then merge into one list with one line per person and the reason:
- **Waiting for us**: `awaiting_reply`. Interested first. These come before anything else.
- **Offer read, no reply**: `list_offers` with status `read` (and `opened`), then `get_offer` for the top few: what they read, how long, when they came back. A return visit is a stronger signal than one long read.
- **Maybe later is now**: `list_replies` with classification `neutral` and `since` about 120 days back; open the reply with `list_inbox_messages` (`prospect_id`) to find the date they gave. Keep those whose date has passed or is within two weeks.
- **Hot, nobody writing**: `list_companies` with temperature `hot`; `get_account_state` for each to see whether someone is in an active sequence or was answered recently. Keep the ones with no active sequence and no recent answer.

Show the list grouped by reason, at most 15 people, most valuable first. Ask which ones to work on.

## 2. Draft
For each chosen person, read the thread (`list_inbox_messages` with `prospect_id`) or the account (`get_account_state`) first, then draft:
- Waiting for us: answer their question and propose one next step (two concrete times for a call, or the user's booking link).
- Offer read: refer to the part they read most, without saying you watched them read; one question that is easy to answer.
- Maybe later: remind them of their own words and ask if now is better.
- Hot account without a thread: a reply cannot start a new thread; offer a short campaign for these people with the create-campaign skill (type Warm accounts) instead of drafting here.

Run `check_message` on each draft (with `prospect_id`) and rewrite only the flagged fragments.

## 3. Send
Show the drafts numbered. Send the approved ones with `reply_to_message` on the person's latest inbound message. Report what was sent. If someone said "not interested" or asked to be removed, suggest `add_suppression` for that address and apply it only after the user agrees.

Offer a standing order so the next follow-up comes to the user: `create_standing_order` with `trigger: offer_hot` or `trigger: reply_interested`.
