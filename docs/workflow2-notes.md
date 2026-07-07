# Workflow 2 — Multi-Source Lead Intake → Scoring → Routing

## Brief

> "Our sales team gets leads from three places — a web form, a shared Gmail inbox, and occasionally someone just messages us on WhatsApp. Each lead needs to be checked against our existing client list, scored based on company size and industry, categorised as hot, warm, or cold, and then either immediately booked into the sales calendar if hot, emailed a brochure if warm, or added to a drip list if cold."

## Flow

```
Web Form Webhook ──────────────┐
Gmail Poll (schedule) → filter │
  non-leads (newsletters etc.) ┼─ Normalize (common schema) → Merge
WhatsApp Webhook ───────────────┘
        → Validate (has name + a contact method)
            ├─ invalid → log + alert → end
            └─ valid → Mock: Check Existing Client List
                          ├─ existing client → notify account manager (skip scoring)
                          └─ new → Score Lead (company size + industry)
                                     → Categorize: hot / warm / cold
                                         ├─ hot  → Book Calendar (fails → manual booking queue)
                                         ├─ warm → Send Brochure (fails → flagged for manual email)
                                         └─ cold → Add to Drip List
                                     → Done
```

## How the mock data is structured

Each source gets its own normalizer Code node that maps wildly different raw shapes into **one common lead schema** (`source`, `name`, `email`, `phone`, `company`, `companySize`, `industry`, `rawMessage`, `receivedAt`) before anything downstream ever touches it:

- **Web form** — already structured JSON, mapped almost 1:1.
- **Gmail** — free-text email body; I filter out obvious non-leads (`no-reply@`, "newsletter" in sender/subject) before parsing, then extract company size and a company-name guess (from the sender's email domain) with regex heuristics.
- **WhatsApp** — the least structured of all: just a phone number, a display name, and free text. Size and industry are pulled from the message text with the same regex/keyword approach; there's usually no email at all.

## One edge case I noticed

A **"hot" lead with no email or phone captured** — which happens on WhatsApp when the free-text extraction doesn't find enough detail, or on a malformed Gmail lead where the sender header doesn't parse cleanly. The workflow can't auto-book a calendar slot for someone it can't contact, so instead of failing silently or crashing the run, that case throws inside the "Book Calendar" node and falls into a `Fallback: Manual Booking Queue` branch that Slack-alerts the sales team to follow up directly — since a hot lead going unbooked for a day is worse than any other failure in this workflow.

## What I'd change for production

- **Cross-channel deduplication.** Right now dedup only checks against the existing *client* list, not against other leads that came in *today* through a different channel — the same person messaging on WhatsApp and also filling out the web form would currently be scored and routed twice.
- **Real NLP instead of regex/keyword matching** for the Gmail and WhatsApp free-text extraction — the current heuristics work for the mock examples but will miss a lot of real-world phrasing (e.g. "we're a team of around fifty" instead of "50 people").
- **A real calendar integration with actual availability**, rather than a static mock slot list, so the "no slots available" failure path reflects reality instead of always succeeding.
