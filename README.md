# n8n Lead Intake + SLA Alerts

Two free [n8n](https://n8n.io) workflows that make missed leads visible.

**No paid API. No AI. No subscription.** A Google account is the whole
requirement.

- **Lead Intake** — a webhook that receives an inquiry, tidies the fields, and
  appends a row to your Google Sheet.
- **SLA Alerts** — every 15 minutes, finds leads older than 5 min / 1 h / 24 h
  that were never answered, and emails you once per level.

```
inquiry in  ->  logged to your sheet  ->  (nobody replies)  ->  you get emailed
```

## What it does not do

It does **not** reply to anyone. It never sends anything to your customer. It
logs the lead and tells you when you are late. The reply is yours to write.

That is deliberate. Most reply automations send an unreviewed message
immediately, and an unreviewed wrong reply costs more than a slow one.

## Files

| File | What it does |
|---|---|
| [`workflows/01_lead_intake.json`](workflows/01_lead_intake.json) | Webhook -> tidy fields -> append a row to your Google Sheet |
| [`workflows/02_sla_alerts.json`](workflows/02_sla_alerts.json) | Check every 15 min -> email you once per escalation level |

## What you need

- n8n (self-hosted or cloud)
- A Google account (Sheets for the log, and email for the alerts)

That is the full list. No AI key, no Telegram, no paid plan.

## Setup (about 15 minutes)

### 1. Make the sheet

Create a Google Sheet with one tab named exactly `Leads` and this header row in
row 1:

```
id, received_at, name, email, phone, message, source, status, reply_received, draft, sent_at, alerted
```

### 2. Copy the sheet id

It is the long string in the sheet URL:

```
https://docs.google.com/spreadsheets/d/THIS_LONG_PART/edit
```

### 3. Import the workflows

In n8n: **Workflows -> Add workflow -> Import from File**, and pick
`01_lead_intake.json`. Repeat for `02_sla_alerts.json`.

### 4. Point them at your sheet

Open the **Log Lead** node in `01`, and the **Read Leads** and **Mark Alerted**
nodes in `02`. Wherever you see `PASTE_YOUR_GOOGLE_SHEET_ID`, paste the id from
step 2.

### 5. Connect your credentials

- **Google Sheets** nodes: pick or create a Google Sheets credential.
- **Email SLA Alert** node: pick or create an SMTP credential, and set the from
  and to addresses to your own email.

### 6. Activate and test

Toggle both workflows **Active**, then send yourself a test lead:

```bash
curl -X POST https://YOUR-N8N-HOST/webhook/speed-to-lead \
  -H "Content-Type: application/json" \
  -d '{"name":"Test","email":"you@example.com","phone":"+000","message":"hello","source":"test"}'
```

A row should appear in your sheet within seconds. Wait 5 minutes without
touching the row and the SLA alert should email you.

## How the escalation works

| Age of the lead | Alert level |
|---|---|
| 5 minutes | `5m` |
| 1 hour | `1h` |
| 24 hours | `24h` |

You get one alert per level, so the most you receive for one unanswered lead is
three. The `alerted` column records the highest level sent.

A row counts as unanswered while `sent_at` is empty and `status` is not
`sent`, `replied`, `closed` or `lost`. Fill in `sent_at` by hand when you
answer, and the alerts stop for that lead.

## Honest limits

- It alerts **you**. Only you can speed up your own reply.
- The check runs every 15 minutes, so a "5 minute" alert can arrive up to
  15 minutes late.
- It needs n8n running. If n8n is off, nothing is logged and nothing alerts.
- No dedupe: a customer who writes twice gets two rows.
- It uses Google Sheets and email only. Nothing else.

## Tested

Both workflows import cleanly on n8n 2.42.5. The intake webhook was run live
(Webhook -> Normalize Lead -> Google Sheets) and the escalation path was run
end to end.

## If you want the reply written too

There is a paid kit, **Speed-to-Lead Desk**, that adds an AI draft written from
the customer's real message, sent to your Telegram so you approve it with a
single command before it goes out. The same SLA alerts are included.

You do not need it for these workflows to be useful. They stand on their own,
and you can use them forever without buying anything.

## Licence

MIT. See [LICENSE](LICENSE).
