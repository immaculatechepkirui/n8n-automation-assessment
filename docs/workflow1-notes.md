# Workflow 1 — Contact Form → Sheet → Welcome Email → Slack

## Brief

> "Every time someone fills out our contact form, I manually check if they're already in our Google Sheet, add them if they're not, send them a welcome email, and post a message in our team Slack channel with their details. Sometimes I miss submissions and people don't hear back for days."

## Flow

```
Webhook (form submitted)
  → Validate Submission
      ├─ invalid → Log + Slack alert (#form-errors) → end
      └─ valid → Mock: Query Google Sheet
                    → Already in sheet?
                        ├─ yes → skip re-adding (still continues to email/Slack,
                        │        in case a previous welcome email failed)
                        └─ no  → Mock: Add Row to Sheet (can fail → logged, still continues)
                    → Mock: Send Welcome Email (can fail → logged, still continues)
                    → Mock: Post to Team Slack (can fail → logged)
                    → Done
```

## Decisions worth calling out

- **Duplicates still get a welcome-email/Slack pass, not a hard skip.** If someone is already in the sheet, I don't re-add their row, but I still let them flow through the email + Slack steps. Rationale: if the sheet write succeeded last time but the welcome email failed, a hard "skip if duplicate" would mean that person *never* gets welcomed — which is the exact bug the brief describes.
- **Each external-system step degrades independently.** The sheet write, the welcome email, and the Slack post each have their own simulated failure and their own logging branch, and all merge back into the main line. This means a Slack outage doesn't retroactively "undo" a successful sheet write and email — each step's success is preserved even if a later one fails.
- **Validation happens before any external call.** Malformed input (missing name/email, bad email format) is rejected immediately with a Slack alert rather than being written to the sheet and only failing later at the email step, which would leave a half-processed record behind.

## What I'd change for production

- Replace the mock Google Sheets lookup with a real **Google Sheets node** (or a proper CRM API) and add row-level locking / an idempotency key so concurrent submissions from the same person can't race past the duplicate check.
- Swap the `console.log` Slack calls for a real **Slack node** with a retry policy (n8n's built-in node retry, not just error logging).
- Add a scheduled "reconciliation" workflow that re-scans the failure log and retries anything still unresolved after N minutes, instead of relying purely on the alert being read by a human.
