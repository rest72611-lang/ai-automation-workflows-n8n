# AI Automation Workflows with n8n

A portfolio repository with real n8n automation workflows for business operations, lead handling, email flows, Google Sheets integrations, webhooks, API calls, and AI-based recommendations.

This repository is designed to show practical automation skills beyond standard Full Stack development: working with webhooks, external APIs, Gmail, Google Sheets, Google Docs, OpenAI, and AI Agent flows.

## Highlights

- Built automation workflows using **n8n**
- Integrated **Gmail**, **Google Sheets**, **Google Docs**, **Webhooks**, **HTTP APIs**, and **OpenAI**
- Created AI-assisted workflows for candidate evaluation and lead handling
- Used event-based triggers such as forms, webhooks, and Google Sheets updates
- Organized workflows as importable JSON files for easy reuse and review

## Workflows

| File | Workflow | What it does |
|---|---|---|
| `01-send-email.json` | Send Email | Sends an email through Gmail from a manual trigger. |
| `02-read-google-sheet.json` | Read Google Sheet | Reads data from Google Sheets, prepares HTML content, and sends it by email. |
| `03-listen-on-google-sheet.json` | Listen on Google Sheet | Listens to changes in Google Sheets and triggers an email flow. |
| `04-google-form-trigger.json` | Google Form Trigger | Uses a Google Sheets trigger connected to form responses and sends an email notification. |
| `05-n8n-form.json` | n8n Form | Captures form submissions directly in n8n and sends an email. |
| `06-weather-api.json` | Weather API | Calls an external weather API, checks conditions, and sends a message based on the result. |
| `07-check-flights.json` | Check Flights | Calls a flights API, filters results, splits data, and sends matching results by email. |
| `08-landing-page-webhook.json` | Landing Page Webhook | Receives landing page leads through a webhook and sends an email notification. |
| `01-n8n-form-to-google-sheet.json` | n8n Form to Google Sheet | Captures n8n form submissions and appends them into Google Sheets. |
| `02-candidate-and-ai-recommendation.json` | Candidate and AI Recommendation | Receives candidate data, uses OpenAI to generate a recommendation, and saves the result in Google Sheets. |
| `03-college-leads-ai-agent.json` | College Leads AI Agent | Uses an AI Agent with OpenAI, Google Docs tools, and Gmail tools to handle college lead flows. |

## Tech Stack

- n8n
- Webhooks
- Gmail
- Google Sheets
- Google Docs
- OpenAI / AI Agent
- HTTP APIs
- JSON workflow exports

## Repository Structure

```txt
ai-automation-workflows-n8n/
├── README.md
├── workflows/
│   ├── 01-send-email.json
│   ├── 02-read-google-sheet.json
│   ├── 03-listen-on-google-sheet.json
│   ├── 04-google-form-trigger.json
│   ├── 05-n8n-form.json
│   ├── 06-weather-api.json
│   ├── 07-check-flights.json
│   ├── 08-landing-page-webhook.json
│   ├── 01-n8n-form-to-google-sheet.json
│   ├── 02-candidate-and-ai-recommendation.json
│   └── 03-college-leads-ai-agent.json
├── docs/
│   └── import-guide.md
└── screenshots/
    └── add-workflow-screenshots-here.md
```

## How to Import a Workflow into n8n

1. Open n8n.
2. Click **Import workflow**.
3. Select one of the JSON files from the `workflows` folder.
4. Reconnect your own credentials for Gmail, Google Sheets, Google Docs, OpenAI, or external APIs.
5. Test the workflow manually before activating it.

## Security Notes

Credentials are not included in this repository. Any workflow requiring Gmail, Google Sheets, Google Docs, OpenAI, or external APIs must be connected with your own credentials inside n8n.

## Portfolio Value

This project demonstrates the ability to build practical automation systems that connect business data, APIs, AI services, and event-driven workflows. It is especially relevant for roles involving Full Stack development, AI automation, CRM integrations, technical implementation, and internal operations tooling.
