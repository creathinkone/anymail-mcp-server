---
name: offer
description: "Use when the user wants to write and send an offer to one prospect through anymail, or to see how their offers are read, or runs /anymail:offer with a person or company: finds the prospect, asks for the content and the salesperson, writes the offer as a tracked page, shows the link and the email, and sends only after explicit approval. Triggers on: \"send an offer to...\", \"write a proposal for Acme\", \"prepare a quote\", \"did they read the offer\", \"which offers were read\"."
---

# anymail: offer

An offer in anymail is a tracked page for one person: anymail records opens, reading time per section and return visits. The email carries the link.

If the user typed text after the command (Claude Code shows it as `ARGUMENTS:`), it is the person (email, name) or the company, and maybe what the offer is about.

## Rules
- `create_offer` with `send: true` emails a real person. First create it with `send: false`, show the page link, the subject, the cover message, the recipient and the salesperson, and send only after the user says so.
- Prices, terms and validity come from the user. Never invent them.
- The page is sanitised (no scripts): plain semantic HTML with inline CSS.
- 409 means the person is on the suppression list or no mailbox can send; explain which and stop.
- Rate limit: 300 tool calls a minute per token. On HTTP 429 wait the "Retry after N seconds" it gives.

## Write and send an offer
1. **Who**: `search_prospects` with the name, email or company. Several matches: ask which. Not in anymail: offer `create_prospect` with the details the user gives. Then `get_account_state` for the account: replies, earlier offers, temperature. If an earlier offer is open (`list_offers` with `prospect_id`), say so before writing a new one.
2. **What**: ask, in one message, for what is offered, price and terms, validity date, the next step the reader should take, and the language. Use the person's reply history for the intro if there is one.
3. **From whom**: `list_team`, show names and titles, ask who the offer comes from. Do not choose.
4. **Write** the page: title, a short intro about their company and the need they stated, what is offered, a table with price and terms, validity, one next step. Write the email: a short subject and a 2-3 sentence cover message in their language. Run `check_message` on the email with `prospect_id`.
5. **Preview**: `create_offer` with `send: false`, `contact` set to the salesperson. Give the user the link to review the page and show the email.
6. **Send**: only on an explicit yes, `create_offer` again with `send: true` and the same content (the preview link is not reused). Report that it was sent and that reading is tracked.
7. Offer a standing order: `create_standing_order` with `trigger: offer_hot` and the company's `domain`, so the user hears when the reader comes back.

## How are my offers doing
`list_offers` (filter by `status`, `prospect_id` or `campaign_id`), then `get_offer` for the ones that matter: who read, how far, how long per section, return visits. Suggest the follow-up skill for offers read without a reply.
