# Gmail Automation

A scheduled notification and logging exercise that sends a fixed email and records its trigger time in Google Sheets.

## Status

Learning prototype; original and publication exports are inactive. Runtime functionality is unverified; this organization task used static inspection only.

## Workflow and execution flow

The Schedule Trigger runs every minute. Its main output branches directly to Gmail Send a message and Google Sheets Append row in sheet. Neither branch depends on completion of the other.

Canonical export: [workflows/workflow.json](workflows/workflow.json).

## Technologies and integrations

n8n Schedule Trigger v1.4, Gmail v2.2, Google Sheets v4.7; Gmail OAuth2 and Google Sheets OAuth2 credentials.

## Import and setup

1. Follow the repository [setup guide](../../docs/setup-guide.md) and import the canonical JSON through n8n's workflow import interface.
2. Keep the workflow inactive while configuring it. Rebind placeholder credentials in the editor.
3. Configure Gmail OAuth2 and Google Sheets OAuth2. Replace both placeholder recipients with controlled test addresses. Select your spreadsheet and Sheet1 tab, with a `Messages` column. Check the schedule timezone before enabling the one-minute interval.
4. Save and inspect the configured nodes before any deliberate test.

No environment-variable expressions are present in this workflow. Credentials belong in n8n's credential store; no `.env.example` is required. See [security and restoration](../../docs/security.md) for all sanitized field categories.

## Example input and output

Input: the Schedule Trigger output containing `Readable date`. Expected mapping: that value becomes the `Messages` cell and is interpolated into the fixed email body. The subject remains `Hello world`. This is a mapping example, not an observed execution.

## Testing

With controlled recipients and a disposable sheet, manually inspect one trigger item and confirm both branches map its `Readable date`. A live run would send email and append a row; perform it only as a deliberate separate test. Disable the schedule after testing.

## Known limitations

No deduplication, delivery confirmation, custom retry branch, or notification throttling is configured. A one-minute schedule can repeatedly email recipients. Sheet logging does not establish email delivery.

## Future improvements

Consider explicit error handling, configurable scheduling, and duplicate suppression in a future revision. These are suggestions, not implemented features.

[Repository overview](../../README.md) · [Architecture](../../docs/architecture.md)
