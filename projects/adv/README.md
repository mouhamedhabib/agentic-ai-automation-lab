# ADV — Tunisian AI Travel & Umrah Assistant

A chat assistant prototype intended to answer hotel and Umrah questions in Tunisian Darija, Arabizi, Arabic, French, or English, using agency spreadsheet data. These language behaviors are prompt instructions and have not been evaluated.

## Status

Tunisian AI Travel & Umrah Assistant prototype with known configuration conflicts. Original and publication exports retain `active: true`; this does not demonstrate a running deployment. Runtime functionality is unverified; this organization task used static inspection only.

## Workflow and execution flow

When chat message received feeds AI Agent. Google Gemini Chat Model provides the connected language model; Simple Memory retains a configured context window of 50. Six connected Google Sheets tools, one Gmail tool, and a Google Docs creation tool are attached to the agent. One computer-catalogue Sheets tool and the Ollama `gemma3:4b` model remain disconnected. The system prompt requests customer confirmation before sending a booking-request email, and explicitly states that an email does not confirm a reservation.

Canonical export: [workflows/workflow.json](workflows/workflow.json).

## Technologies and integrations

LangChain Chat Trigger v1.5, Agent v3.1, Simple Memory v1.4, Gemini Chat Model v1.2, disconnected Ollama Chat Model v1; Gmail Tool v2.2, Google Sheets Tool v4.7, and Google Docs Tool v2. Gemini API, Google Sheets OAuth2, Gmail OAuth2, Google Docs OAuth2, and disconnected Ollama API credential references are retained as placeholders.

## Import and setup

1. Follow the repository [setup guide](../../docs/setup-guide.md) and import the canonical JSON through n8n's workflow import interface.
2. Keep the workflow inactive while configuring it. Rebind placeholder credentials in the editor.
3. Import into an isolated n8n environment and keep the workflow inactive while reviewing it: the original `active: true` flag is retained. Configure Gemini credentials and inspect the available model selection; no explicit Gemini model is selected in the export. Bind Google Sheets, Gmail, and Google Docs credentials. Replace each document, sheet, folder, and recipient placeholder using your own test resources. Review every connected tool and the conflicts below before considering execution. Ollama is unnecessary for the connected agent path unless you later change its wiring.
4. Save and inspect the configured nodes before any deliberate test.

No environment-variable expressions are present in this workflow. Credentials belong in n8n's credential store; no `.env.example` is required. See [security and restoration](../../docs/security.md) for all sanitized field categories.

## Example input and output

Illustrative chat input: `Fama offre 3omra?`. Intended prompt behavior is to query the Umrah catalogue and answer from returned data, with no invented prices or availability. No actual response is supplied because the agent was not executed. A booking request is intended to collect name and phone, summarize the offer, and request confirmation before using Gmail; this is prompt guidance, not a deterministic approval gate.

## Testing

First inspect tool connections and target resources without executing. Before a future live test, resolve the configuration conflicts, use synthetic catalogues and controlled recipients, and evaluate greetings, missing data, tool failures, package inclusions, and booking confirmation behavior. Chat execution can send email or create documents. No chat, model invocation, email, or document creation was performed during organization.

## Known limitations

The Gmail subject remains `customer p request`, and its AI-generated message instruction requests a device-purchase notification rather than a travel booking request.

- The disconnected Sheets tool targets a computer catalogue. It is retained as part of the original export.
- Connected Sheets tools 3 and 5 both target `Catalogue Omra`; the latter lacks the former's manual tool description.
- The prompt references `Catalogue Hotels` and `Departures`, but no configured tools target those sheets.
- The connected Google Docs tool creates a document. It does not read the knowledge document described by the prompt.
- Confirmation before sending email is an instruction to the model, not a separate approval control.
- Gemini is connected while Ollama is disconnected. The memory implementation does not establish durable storage.
- Live prices, availability, model behavior, and multilingual quality are unverified.

## Future improvements

In a separately approved functional revision, align Gmail instructions, tool descriptions and data targets; replace or remove the Docs creation tool as appropriate; add explicit approval controls and evaluate tool selection. These are suggestions, not implemented features.

[Repository overview](../../README.md) · [Architecture](../../docs/architecture.md)
