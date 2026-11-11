# Smart Car

A car-sale notification exercise that accepts an event over HTTP and sends the sale details to Gmail and Google Sheets.

## Status

Learning prototype; original and publication exports are inactive. Runtime functionality is unverified; this organization task used static inspection only.

## Workflow and execution flow

A POST Webhook branches to Gmail Send a message and Google Sheets Append row in sheet. Both consume the webhook body directly. `body.byes` maps to sheet `name`, `body.price` to `price `, and `body.car` to `type`.

Canonical export: [workflows/workflow.json](workflows/workflow.json).

## Technologies and integrations

n8n Webhook v2.2, Gmail v2.2, Google Sheets v4.7; Gmail OAuth2 and Google Sheets OAuth2 credentials.

## Import and setup

1. Follow the repository [setup guide](../../docs/setup-guide.md) and import the canonical JSON through n8n's workflow import interface.
2. Keep the workflow inactive while configuring it. Rebind placeholder credentials in the editor.
3. Configure Gmail OAuth2 and Google Sheets OAuth2. Select your spreadsheet and Sheet2 tab with exact headers `name`, `price ` (trailing space), and `type`. Set a controlled recipient. Use your imported webhook test URL; the original route has been replaced with a publication placeholder UUID. Review endpoint authentication before any deployment.
4. Save and inspect the configured nodes before any deliberate test.

No environment-variable expressions are present in this workflow. Credentials belong in n8n's credential store; no `.env.example` is required. See [security and restoration](../../docs/security.md) for all sanitized field categories.

## Example input and output

Illustrative POST JSON body: `{"car": "Example model", "price": 10000, "byes": "Example Customer"}`. n8n exposes this under `body`. Expected mapping: one email containing these values and a sheet row with the mapped name, price, and type. The spelling `byes` is preserved.

## Testing

Inspect body expressions and sheet headers first. A later deliberate POST to a configured test webhook will send an email and append a row; use dummy data, a controlled recipient, and a disposable sheet. No POST was sent during organization.

## Known limitations

No authentication setting, payload validation, sale verification, deduplication, or custom error path is configured. The workflow reports an incoming event; it does not independently verify a sale. Branches can succeed or fail independently.

## Future improvements

Consider endpoint authentication, schema validation, and idempotency in a separate functional revision. These are suggestions, not implemented features.

[Repository overview](../../README.md) · [Architecture](../../docs/architecture.md)
