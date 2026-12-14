# AI enquiry triage

**Live demo:** https://caratacus888.github.io/ai-enquiry-triage/

A working prototype that makes sure no customer enquiry gets lost in a busy shared inbox. Claude reads every incoming email and turns it into structured data; fixed business rules then decide where it goes, draft a reply and alert the right person.

Built for a practical assessment against a fictional client: **Tarnwick Climate Services**, a commercial heating and air-conditioning firm in Leeds.

![The triage demo: inbox on the left, the AI's reading and the routing decision on the right](docs/screenshot.png)

## The problem

- The shared sales mailbox gets **about 60 emails a day**, but only **8–10 are genuine new enquiries**. The rest is supplier marketing, tender alerts, job applicants and existing customers chasing repairs.
- Estimators sort it between site visits, so a first reply takes **2–3 days**, and some enquiries never get one.
- An unread email recently cost the business a **£40,000 job**.

**Goal:** every genuine enquiry acknowledged within the hour and in front of the right estimator, without anything going out that a person wouldn't approve.

## How it works

```
New email ─▶ Claude reads it ─▶ Existing-customer check ─▶ Fixed rules route it ─▶ Act
             (structured JSON)   (email → domain →          (who gets it, and why)   (lead, draft reply,
                                  name + postcode)                                     text to estimator)
```

1. **AI reads, it doesn't decide.** Claude extracts the facts from each message (category, contact, site, job type, likely size, what's installed, what's missing, its confidence) and returns them as JSON.
2. **Existing-customer check.** Matches on exact email, then company email domain (free email providers are skipped for this step), then company name and site postcode. Anything less than a sure match is held for a person, to avoid duplicate records.
3. **Fixed rules route it.** Plain, readable code makes every decision, so it's predictable, testable and easy to change:

| Message | Goes to |
|---|---|
| New enquiry, likely under £5k | Small works coordinator, whatever the job type |
| New enquiry, air conditioning | Air-conditioning estimator |
| Heating, ventilation, design & build | Heating & ventilation estimator |
| Job type unclear, or AI confidence under 70% | Sales manager to check |
| Breakdown from a non-customer | Reply with the office phone number |
| Existing customer's service or repair | Forwarded to the service desk |
| Job application | Office manager |
| Supplier marketing, tender alerts | Filed away; nobody disturbed |

4. **Act.** A lead is created, an acknowledgement is drafted asking only for the details that are missing (or a call-back task is created if there's no email address), and the right estimator gets a text. If an acknowledgement still hasn't gone out after 45 minutes, they get a reminder; at 60 minutes, the sales manager is alerted.

## Safeguards

- **Drafts only for the first month.** Every outgoing email is saved for a person to approve and send. One switch turns on auto-send later.
- **No prices, ever.** Replies are built from templates, not free AI text, and a final check blocks any email containing a £ figure.
- **No promises out of hours.** Acknowledgements sent outside office hours never promise a visit time, and texts to estimators wait until 8am.
- **No duplicate customers.** Partial matches always go to a person.

## Tested

Each of the 10 sample messages has an expected outcome agreed from the client brief (category, owner, customer match, and whether a reply or call-back is produced). The demo's **Run tests** button checks them all; they pass 10/10. The idea is that these run before any prompt or rule change goes live.

## What's in this repo

| File | What it is |
|---|---|
| [`index.html`](index.html) | The interactive demo: one self-contained page, no build step |
| [`n8n-workflow.json`](n8n-workflow.json) | How it would run for real in n8n: Outlook trigger → Claude → job system → draft reply → SMS, plus the 45-minute reminder. Import it into n8n; credentials are placeholders |
| [`docs/summary.pdf`](docs/summary.pdf) | One-page summary of the problem, design, assumptions and rollout plan |

## Trying the demo

Open the [live demo](https://caratacus888.github.io/ai-enquiry-triage/), press **Run triage**, then click any message to see what the AI pulled out, where it went and why, the draft reply and the estimator's text. Other things to try:

- The **Dana / Marek / Jo** tabs show each estimator's texts.
- The **Data** tab turns every triaged message into a clean table row, with summary figures, example SQL queries and **Export to CSV** for Excel, a SQL database or Power BI.
- On the J Wood enquiry, **approve the draft**, then **simulate the customer's reply**: the lead fills in and re-routes automatically.
- **Show AI output** at the bottom of any message shows Claude's raw JSON.

The 10 sample readings were generated in advance by Claude using the same prompt as the n8n workflow; the routing, customer check, replies and tests all run live in the page.

## Assumptions

- Office hours Mon–Fri 08:00–17:30. Phone numbers and email addresses are placeholders.
- The web form and reception's phone messages arrive in the same Microsoft 365 mailbox.
- The client's job management system has an API to search customers and create leads (the brief didn't name it).

## Next steps

Run it silently alongside the team for a week and compare its routing with what the estimators actually did; then go live in draft-only mode. Later: read attached photos and PDFs, and send the sales manager a daily 8am summary.

---

Built with Claude Code.
