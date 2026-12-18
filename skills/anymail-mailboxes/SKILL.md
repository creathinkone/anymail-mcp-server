---
name: anymail-mailboxes
description: "Use when the user wants to connect sending mailboxes to anymail: one mailbox or a list or CSV of many (up to 100 per call), with SMTP/IMAP details, sender name, HTML signature, daily limit, pace, sending window and time zone, or wants to change these settings, add HTML signatures to existing mailboxes, or undo an import. Runs a dry run first, shows a per-row report, then imports and checks the domains. Triggers on: \"add a mailbox\", \"connect these inboxes\", \"import mailboxes\", \"upload this mailbox CSV\", \"move my mailboxes from Woodpecker\", \"set signatures\", \"change the sending limit\"."
---

# anymail mailboxes

Gets sending mailboxes into anymail ready to send: connected, with a signature, a safe limit and pace. Nothing is emailed by this skill.

## Rules

- Passwords travel through this conversation. Ask for **app passwords** (Gmail and Microsoft 365 require them), never the main account password, and suggest revoking them if the chat is shared. Google or Microsoft sign-in (OAuth) is not possible here: send the user to the app for those.
- Never guess hosts or ports. Ask, or use the values the user's provider documents.
- Always run `import_mailboxes` with `dry_run: true` first and show the report before the real run, even for two mailboxes.
- New mailboxes start low: a daily limit of 20 to 30 and a gap of 4 to 15 minutes (`min_interval_sec` 240, `max_interval_sec` 900) unless the user says otherwise. Raise slowly over weeks.
- Deleting a mailbox stops its sending. Confirm before `delete_mailbox`.

## Flow

### 1. Collect
For each mailbox: `email`, `password`, `host` (or `smtp_host` + `imap_host`), ports if not 587/993, `username` if not the address, `from_name`, `signature` (HTML or text), and any settings the user wants: `daily_limit`, `min_interval_sec` + `max_interval_sec` (both), `window_start_hour` + `window_end_hour` (both) and `send_on_weekends`, `timezone` (IANA), `bcc`, `save_to_sent`.
Values shared by all rows (host, limit, pace, signature template) go to `defaults` once. A Woodpecker CSV can be used as is: `smtp_email`, `smtp_password`, `smtp_server`, `imap_server`, `smtp_from_name`, `footer`, `daily_sending_limit`, `sending_wait_time_from/to` are understood.

### 2. Dry run
Call `import_mailboxes` with `dry_run: true` (one mailbox can also go through `create_mailbox`, but the dry run is only in the import). Show a short table: address, `would_create` / `would_update` / `skipped` / `invalid` with the field and reason, and any `warnings` about removed signature parts. Fix invalid rows with the user.

### 3. Import
Call again without `dry_run`. Up to 100 rows per call; a longer list goes in several calls. Mailboxes already connected are `skipped`; to change their settings use `on_conflict: "update"` (a password in such a row also replaces the credentials after a new connection test). Report `created`, `updated`, `skipped`, `failed` with the mail server's message, and keep the `mailbox_id` of every created row: that is how the import is undone.

### 4. Check the domains
Call `list_domains` and report SPF, DKIM and DMARC per domain of the new mailboxes. `missing` needs a DNS fix before sending; `unknown` means not checked yet (the check runs hourly), not missing. Remind the user that warm-up is set up in the app.

### 5. Later changes
`update_mailbox` changes one mailbox: send only the fields that change. For a signature on many existing mailboxes, run `import_mailboxes` with `on_conflict: "update"` and rows of `email` + `signature` (no password needed).

### Undo
`delete_mailbox` for each `mailbox_id` the import created, after the user confirms.
