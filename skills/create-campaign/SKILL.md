---
name: create-campaign
description: "Use when the user wants to plan, create or change a cold email campaign in anymail, or runs /anymail:create-campaign. First asks what kind of campaign it is, then asks the remaining questions on the workspace's own data (which prospects, which mailboxes, what goal, what sequence), drafts it, scores every email and starts it only after explicit approval. Triggers on: \"create a campaign\", \"build a campaign\", \"new outreach sequence\", \"plan a campaign\", \"write a cold email sequence for...\", \"set up an A/B test\", \"change the schedule\", \"start the campaign\"."
---

# anymail: create a campaign

An interview that ends in a draft campaign. Ask one block of questions at a time and answer each question with data from the workspace (MCP tools), not with guesses. Nothing is sent until the user says "start".

If the user typed text after the command (Claude Code shows it as `ARGUMENTS:`), treat it as their first answer: the campaign type, goal or audience. Do not ask again what it already says.

## Rules

- `start_campaign` sends real email to real people. Call it only after the user has seen the full sequence, the audience size and the schedule, and said "start" (or an equivalent) in this conversation. Approval to draft is not approval to send.
- `stop_campaign` ends a campaign for good. `delete_campaign` (drafts only), `delete_step` and `delete_variant` are permanent. Confirm before calling any of them; for a temporary halt use `pause_campaign`.
- Do not invent prospect data or facts about the user's product. A snippet such as `{{first_name}}` blocks `start_campaign` (409) if any enrolled prospect lacks the field: give it a fallback (`{{first_name|there}}`) or use only fields every prospect has.
- Read-only access (Read only in the anymail consent screen) cannot create campaigns. If a write tool returns 403, say the connection needs Drafts or Full access and stop.
- Rate limit: 300 tool calls a minute per token. On HTTP 429 wait the "Retry after N seconds" it gives.

## 0. Is the workspace ready
Call `get_setup_status`. If a working mailbox or sending-domain DNS is missing, say so first: a campaign can be drafted, but not started. Offer the mailboxes skill for a missing mailbox.

## 1. What kind of campaign
Ask this first, as a short numbered list, unless the user already said:

1. **New outbound**: a segment that has never heard from us.
2. **Re-engagement**: people we contacted earlier who never replied.
3. **Maybe later**: people who replied "not now" (neutral) some time ago.
4. **Warm accounts**: companies whose temperature is hot or warm and nobody is writing to right now.
5. **Offer sequence**: each person gets their own tracked offer link inside the emails.
6. **Event or trigger**: a list built around one reason to write (a conference, funding, hiring, a new product); the user brings the list.

The type decides where the audience comes from in step 3.

## 2. Goal
Ask what counts as success and how much of it: booked calls, positive replies or offers read, and a number with a deadline ("10 calls by the end of January"). Then work out with the user how many people that needs. Use the workspace's own history as the baseline, not industry averages: `list_campaigns` with status `completed` (and `active`), `get_campaign_stats` on up to 3 of them, and take their reply rate and interested share. Say the arithmetic out loud: "your last three campaigns got 4.1% replies and a quarter of them interested, so 10 interested replies need about 1,000 people". If there is no history, ask the user what they expect and say it is an assumption.

Then ask: who is the offer for (role, company type), what problem it solves for them, one proof point (a customer, a number the user gives you) and the one ask of the email (a call, a reply, a link). Ask which language the emails are in.

## 3. Audience from the workspace
Find the people for the chosen type. Lists come in pages of up to 100; fetch at most 5 pages and say "at least N" if more remain.

| Type | Where the people come from |
|---|---|
| New outbound | `list_prospects` with status `not_contacted`; narrow with `q` (company, domain, name fragment) or `created_since` (the date of an import). If the people are not in anymail yet, switch to the import skill or the research-to-campaign skill and come back. |
| Re-engagement | `list_prospects` with status `contacted`. Ask how long ago is long enough (default: no email for 60 days) and drop the more recent ones using their dates. |
| Maybe later | `list_replies` with classification `neutral` and `since` (for example 90 days back); keep the people whose reply is old enough that "later" has come. |
| Warm accounts | `list_companies` with temperature `hot`, then `warm`; `get_company` for the people and whether any of them is in an active campaign. |
| Offer sequence | Any of the above; the offer links are made in step 5. |
| Event or trigger | The user's list: run `check_list` on it first (it marks suppressed, already in a campaign, open offer, new). |

Show the count, five example names with company and title, and what was left out and why. Ask the user to confirm or narrow it. A person can be active in only one campaign at a time; people already in a running campaign come back from `enrol_prospects` as `conflict`.

Look at the fields the chosen people actually have (first name, company, title, custom fields) on a sample from `list_prospects` or `get_prospect`. The personalisation you propose in step 5 uses only those.

## 4. Mailboxes and capacity
Call `list_mailboxes` (status, daily limit, sent today, SPF/DKIM/DMARC). Propose the active mailboxes whose domain passes all three; name any that do not and what is missing. If the user wants more detail on a problem, `diagnose_deliverability`.

Do the capacity sum: first emails a day ≈ the free part of the daily limits of the chosen mailboxes (limits are shared with every other campaign on the same mailbox), capped by the campaign's `daily_enroll_limit` if you set one. Say how many working days it takes to reach the whole audience. If the audience costs more contacted people than the plan has left this month, `get_plan` shows the usage; anymail bills the overage, it does not stop the campaign, so tell the user before they start.

## 5. Sequence
Ask, or propose and let the user change:
- Number of emails (default 3) and the gaps (default 3 and 4 days).
- The angle of each email: step 1 the problem and the ask; step 2 something new (a proof point, a short example), not "just following up"; step 3 a short close-the-loop with an easy answer.
- A/B test on step 1: one thing at a time, usually the subject. Say a winner needs about 100 delivered per variant.
- A phone call in the sequence (`add_manual_task` with `task_type` call): anymail never does tasks, the team does.

Write each email, then call `check_message` with its subject and body (and `prospect_id` of one real person when it greets by name). Rewrite only the fragments the findings name and check again until the verdict is `green`, or `yellow` with findings the user accepts; stop after three rewrites and show what still fails. A step below 60% naturalness blocks the start later anyway (`quality_gate_failed`).

Plain text by default (`content_format` plain). HTML is needed only for open tracking, and opens and clicks are measured only with a verified tracking domain (`get_setup_status`, item `tracking_domain`). Replies and offer reads are measured either way.

**Offer sequence:** for each person `create_offer` with `send: false` (it returns their personal `url`, nothing is sent), save it with `update_prospect` as `custom_fields.offer_url` (keep their other custom fields), and use `{{offer_url}}` in a step. Ask which salesperson the offer comes from (`list_team`); do not choose for the user.

## 6. Schedule
Ask about sending days and hours only if the user cares; otherwise the workspace schedule applies. Weekend sending needs both the campaign's `schedule.send_days` and the mailbox setting `send_on_weekends: true` (`update_mailbox`).

## 7. Draft
Show the plan in one message before writing anything: type, goal and the arithmetic, audience count, mailboxes and days to reach everyone, the emails with their `check_message` verdicts, schedule. On "go ahead":
1. `create_campaign` with a descriptive name (type, segment, month), `mailbox_ids` and `prospect_ids` (or `enrol_prospects` afterwards in batches of up to 200; report `conflict` and skipped people).
2. `add_step` for each email; empty subject on follow-ups so they stay in the thread.
3. Stop the sequence for anyone who replied: `set_sequence_condition` with `predicate` replied, `negated` true, `on_no` stop, at `after_step` 1 and 2.
4. `add_variant` for the A/B test, `add_manual_task` for a call.
5. `update_campaign` for `schedule`, `timezone`, `use_prospect_timezone`, `daily_enroll_limit`.

Then `list_steps` and show the whole sequence as it is saved. Apply changes with `update_step` or `update_variant`, scoring changed emails again.

## 8. Start
Ask: "Start the campaign now? It will email N people from these mailboxes." Only on an explicit yes: `start_campaign`. On 409 or 422 read the issues (empty step, missing fields, people active elsewhere, `quality_gate_failed` with the fragments), explain them in plain words and propose a fix; do not retry unchanged. If the user is not ready, leave it as a draft and say where to find it in the app.

Offer one standing order after the start: `create_standing_order` with `trigger: reply_interested` and this `campaign_id`, so the user hears about interested replies by email.

## Changing an existing campaign
Steps and mailboxes can be edited only while the campaign is a draft or paused. Suggest `pause_campaign`, make the change, show it, then `resume_campaign` after approval.
