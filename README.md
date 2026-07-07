# n8n Automation Assessment

Two n8n workflows built for a technical assessment: given a plain-language process description, turn it into a working automation using mock data only (no real credentials, no real external systems). Every workflow is designed to handle failure paths, not just the happy path.

## Contents

| Workflow | File | Notes |
|---|---|---|
| 1. Contact form → CRM sheet → welcome email → Slack | [`workflows/workflow1_contact_form.json`](workflows/workflow1_contact_form.json) | [`docs/workflow1-notes.md`](docs/workflow1-notes.md) |
| 2. Multi-source lead intake → scoring → routing | [`workflows/workflow2_lead_scoring.json`](workflows/workflow2_lead_scoring.json) | [`docs/workflow2-notes.md`](docs/workflow2-notes.md) |

## How to run these

1. Open n8n (self-hosted or [n8n.cloud](https://n8n.io)).
2. **Workflows → Import from File**, select the `.json` file.
3. All external systems (Google Sheets, Gmail, WhatsApp, Slack, a calendar API) are simulated with **Code nodes and static JSON** — nothing here needs real credentials. You can execute the workflow immediately via "Execute Workflow" / by triggering the webhook nodes with any JSON body (mock fallback data is used automatically if the body is empty).
4. Open the browser console / n8n execution log to see the simulated `Slack` posts (they're `console.log` calls standing in for a real Slack node).

## Design principles used across both workflows

- **Validate before doing anything else.** Bad input (missing email, no contact method) is caught immediately and routed to a logging/alerting branch rather than crashing the workflow or silently continuing.
- **Simulated failures are real failures.** Each "external system" Code node has a random failure chance built in (`Math.random() < rate`) and uses n8n's `continueErrorOutput` so the workflow demonstrably handles a Google Sheets outage, an SMTP timeout, a Slack API error, etc. — not just a clean run.
- **Failures are logged, not silent.** Every failure branch produces a structured log entry and a mock Slack alert so nothing gets dropped without a trace — directly addressing the "sometimes I miss submissions" and "spend all Monday doing this manually" pain points in the original briefs.
- **Merge-back pattern.** After a fallible step, both the success and failure branches merge back into the main flow so one failed step (e.g. Slack post) doesn't stop everything else that already succeeded (e.g. the sheet write and the welcome email).

## Repo structure

```
.
├── README.md
├── workflows/
│   ├── workflow1_contact_form.json
│   └── workflow2_lead_scoring.json
└── docs/
    ├── workflow1-notes.md
    └── workflow2-notes.md
```
