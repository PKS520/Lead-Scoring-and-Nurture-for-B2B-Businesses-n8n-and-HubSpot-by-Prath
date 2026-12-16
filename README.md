# Lead Scoring and Nurture

> **Status: tested with stand ins only. Do not use with real customers yet.**

Three n8n workflows for a small B2B business whose sales team treats every lead the same, so the good ones wait in the queue.

The demo business is Sample Rota Co, an invented staff rota tool for care homes, using HubSpot's free plan.

## How it works

```mermaid
flowchart TD
  A[Website form lead] --> B[Tidy and check details]
  B --> C[Look up the region from the postcode]
  C --> D[Score on clear rules]
  D --> E[Save to HubSpot with reasons]
  E -->|Hot| F[Email sales and create a task]
  E -->|Warm or cold, with permission| G[Four nurture emails]
  H[Sales marks leads good or bad] --> I[Monthly review of the rules]
```

| File in `workflow` | What it does |
|---|---|
| `1-lead-intake-and-scoring.json` | Takes each form lead, scores it, saves it and alerts sales about hot ones |
| `2-nurture-emails.json` | Sends the next of four emails on weekdays, and handles unsubscribe links |
| `3-monthly-scoring-review.json` | Emails a monthly table of how well the scoring is working |

## How the score works

Points come from the lead source (demo request 40, referral 25, event 20, guide download 10), the number of homes, the job title, the company type and the region. An AI check of the message can add up to 15 points. Hot is 60 and above, warm is 35 to 59.

Every reason is saved on the contact, such as "+40 Demo request". A person can override any score, and their choice always wins.

## See it in n8n

![Lead intake and scoring](screenshots/01_intake_and_scoring.png)

![A hot lead, run successfully](screenshots/02_hot_lead_run.png)

![Nurture emails](screenshots/03_nurture_emails.png)

![A nurture run](screenshots/04_nurture_run.png)

![Monthly scoring review](screenshots/05_monthly_review.png)

![A monthly review run](screenshots/06_monthly_review_run.png)

The run pictures come from test copies with dummy data and stand ins. The red warning on a canvas means no HubSpot login has been chosen yet.

## What you need

| Tool | Why |
|---|---|
| n8n (tested on 2.50.11) | Runs the workflows |
| HubSpot | Holds contacts, scores and tasks |
| SMTP mail account | Sends alerts and emails |
| A chat model key (set to OpenAI) | Reads the message. Usually a paid service |

## Set it up

1. In HubSpot, create the property group "Lead scoring" and the custom properties named in Workflow 1.
2. Create a HubSpot private app with contact read and write access.
3. Import the three files into n8n.
4. Create your own credentials inside n8n for HubSpot, SMTP, OpenAI and the lead form header. Never paste a key into a workflow file.
5. Open each Settings node and replace the example emails, links, address and unsubscribe web address.
6. Send one test lead, check it in HubSpot, then switch the workflows on.

## Make it fit your business

| To change | Where | Example |
|---|---|---|
| Points and thresholds | Settings, Workflow 1 | More points for referrals |
| Size measure | Settings and `number_of_homes` | Staff, seats or sites |
| Job titles that count | Settings, `decisionKeywords` | Practice owner |
| The four emails | Build Email node, Workflow 2 | Your own story and links |
| A different CRM | The HubSpot and search nodes | Keep the same field names |

## What has been tested

| Check | How | Result |
|---|---|---|
| 26 cases from the plan | n8n 2.50.11 with stand ins for HubSpot, email and AI, 14 December 2026 | 26 passed, after 1 fault was fixed |
| Weekend sending rule | Code run on its own | Passed. Not run inside n8n |
| Scoring, nurture and review code in this version | Code run on its own, 16 December 2026 | All passed |
| This version as a whole inside n8n | Not yet run since later code and wording changes | Not tested |
| Real HubSpot, email and AI accounts | Not yet run | Not tested |

## What broke and how it was fixed

1. If the postcode service was down, the run stopped and the lead was lost. The run now carries on and notes that the lookup failed.
2. Some steps read HubSpot's reply instead of the scored lead. They now read the scored lead.
3. Saving a lead could blank two fields that scoring never sets. Those fields are no longer written.

## Limits

1. Company type is guessed from the name. When unsure, the lead is treated as needing consent.
2. The HubSpot save and task steps use older HubSpot connections that could be retired.
3. A failed email is tried once, then marked `send_failed`.
4. A form sent twice can alert sales twice.
5. The unsubscribe token is not strong enough for anything sensitive.
6. The care regulator (CQC) lookup is switched off and has not been tested.

## Before you use it with real customers

1. Check your position under UK GDPR and PECR. Scoring people is profiling, so say so in your privacy notice. This is not legal advice.
2. Only the company name and message go to the AI provider, but people may type personal details into a message. Name the provider in your privacy notice.
3. Rewrite the emails. They are samples, and the third describes a typical month, not a real customer.

## About

Designed, built and tested by me, Prathamesh Kamat Satoskar, using AI tools. Tests were run with AI, and I also tested it manually. The sample business and data are invented. MIT licence, no warranty.
