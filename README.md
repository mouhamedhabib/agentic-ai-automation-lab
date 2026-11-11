# Agentic AI Learning Journey

A learning portfolio of five n8n automation projects, covering scheduled notifications, form processing, webhook events, local sentiment classification, and a Tunisian travel assistant prototype. The repository contains inspected workflow exports and documentation; external integrations have not been tested during organization.

## Projects

| Project | Purpose | Integrations | Status |
| --- | --- | --- | --- |
| [Gmail automation](projects/gmail-automation/README.md) | Send scheduled emails and log trigger dates | Gmail, Google Sheets | Prototype; inactive export |
| [Hotel reservation](projects/hotel-reservation/README.md) | Store a room request submitted through a form | n8n Forms, Airtable | Prototype; inactive export |
| [Smart car](projects/smart-car/README.md) | Notify and log a car-sale webhook event | Webhook, Gmail, Google Sheets | Prototype; inactive export |
| [Sentiment analytics v2](projects/sentiment-analytics-v2/README.md) | Classify review sentiment and log the result | n8n Forms, Ollama, Google Sheets | Prototype; inactive export |
| [ADV](projects/adv/README.md) | Tunisian AI Travel & Umrah Assistant | Gemini, Google Sheets, Gmail, Google Docs; disconnected Ollama | Prototype with conflicting configuration; active flag retained |

## Technologies and prerequisites

These exports use n8n core nodes and `@n8n/n8n-nodes-langchain` nodes. AI configuration includes Ollama `llama3.2:latest` for sentiment and Gemini for ADV. ADV also retains a disconnected `gemma3:4b` Ollama node.

Use an n8n installation that supports the exported node versions, provider credentials, and your own Sheets/Airtable resources. No n8n application version or deployment configuration was supplied. Read the [setup guide](docs/setup-guide.md) before importing.

## Structure

```text
projects/
  gmail-automation/{README.md,workflows/workflow.json}
  hotel-reservation/{README.md,workflows/workflow.json}
  smart-car/{README.md,workflows/workflow.json}
  sentiment-analytics-v2/{README.md,workflows/workflow.json}
  adv/{README.md,workflows/workflow.json}
docs/
  README.md
  repository-audit.md
  architecture.md
  setup-guide.md
  security.md
  future-notes/README.md
README.md
.gitignore
```

## Configuration and security

Each project has one canonical publication export. Personal recipients, resource identifiers, credential references, and private metadata have been sanitized. Configure placeholders in the n8n editor after import; these files are not ready to run as supplied. Node IDs, wiring, expressions, prompts, and processing settings remain unchanged. Original exports are retained in a separate local backup outside this repository.

ADV retains its original `active: true` flag. Inspect it in an isolated environment and keep it inactive until configuration and side effects have been reviewed. See [security](docs/security.md) for the sanitization policy and publication precautions.

## Documentation and development status

Start with the [documentation index](docs/README.md), [architecture](docs/architecture.md), and [repository audit](docs/repository-audit.md). [Future learning notes](docs/future-notes/README.md) provide a place for later observations.

All projects are learning prototypes. Static JSON and preservation checks were performed; no workflows were executed, emails sent, or remote data changed. Production readiness, classification accuracy, live availability, and booking correctness are unverified. No license has been selected.
