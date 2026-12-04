---
name: anymail-research-to-campaign
description: "Use when the user brings a researched list (from Apollo, Clay, a CSV or a research note) and wants to turn it into an anymail campaign: check the list against anymail history, size the campaign to today's mailbox capacity, draft the sequence, score every email and start only after explicit approval. Triggers on: \"here is my Apollo list, build a campaign\", \"turn this Clay export into outreach\", \"I researched these companies, write to them\", \"check this list and start a sequence\"."
---

# anymail: from research to campaign

Turns an outside list into a campaign in a fixed order: `check_list` → draft → `check_message` on every email → human approval → `start_campaign`. Do not skip or reorder the steps. Uses the anymail MCP tools.

## Rules

- `start_campaign` sends real email to real people. Call it only after the user has seen the checked list, the full sequence with its scores and the audience size, and said "start" (or an equivalent) in this conversation. Approval to draft is not approval to send.
- Never write to an item `check_list` marks `suppressed` or `invalid`. Do not add `in_campaign` or `open_offer` items without asking: someone is already talking to them.
- No email goes into a step while `check_message` says `red`. A `yellow` step may stay only if the user accepts it after seeing the findings.
- Do not invent facts about the prospect (company, role, numbers). Use only what the list or anymail returned.
- Rate limit: 300 tool calls a minute per token. On HTTP 429 wait the "Retry after N seconds" it gives.

## Flow

### 1. Check the list
Collect the domains or email addresses from the user's list (up to 500 per call; split longer lists). Call `check_list`. Show the summary: how many are `new`, `warm`, `in_campaign`, `open_offer`, `suppressed`, `invalid`, and the remaining sending capacity for today. Propose the audience: `new` and `warm` items by default; list the excluded ones with the reason in one line each.

### 2. Size the campaign
Compare the audience with the capacity from `check_list` (and `list_mailboxes` for which mailboxes are active and healthy). If the audience is larger than a few days of capacity, propose a `daily_enroll_limit` or a smaller first batch. Say the numbers, not just "it fits".

### 3. Bring the people in
Items anymail does not know yet need prospects: switch to the anymail-import skill (or `create_prospect` for a handful). Then `create_campaign` as a draft with `mailbox_ids` and `prospect_ids`.

### 4. Draft the sequence
Write the steps with `add_step` as in the anymail-campaign skill: step 1 with a subject and 60-120 words, steps 2 and 3 shorter, empty subject, `delay_days` 3 and 4, plain text, one ask per email. Snippets such as `{{first_name}}` need a fallback (`{{first_name|there}}`).

### 5. Score every email
Before saving each step (and each A/B variant), call `check_message` with its subject and body; pass `prospect_id` of one real prospect from the audience when the greeting uses a name. Rewrite exactly the fragments named in the findings and call `check_message` again until the verdict is `green`, or `yellow` with findings the user accepts. Stop after three rewrites of one email and show the user what still fails.

### 6. Review with the user
Call `list_steps` and show: the audience (count and five example names, excluded items), mailboxes and capacity, the schedule, and every step with its naturalness score, spam risk and verdict. Apply changes with `update_step` or `update_variant`, scoring each changed email again with `check_message`.

### 7. Start
Only after explicit approval: `start_campaign`. On 409 (or 422 with `quality_gate_failed`), read the issues it returns, explain them in plain words and propose a fix; do not retry unchanged.
