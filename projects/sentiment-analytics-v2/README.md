# Sentiment Analytics v2

A review-classification exercise that asks a local language model for a sentiment label and logs it with the reviewer name.

## Status

Learning prototype; original and publication exports are inactive. Runtime functionality is unverified; this organization task used static inspection only.

## Workflow and execution flow

On form submission branches into Merge input 0 and Basic LLM Chain. The chain reads `your review ` and uses Ollama Chat Model (`llama3.2:latest`). Its output reaches Merge input 1. Merge combines items by position; Google Sheets then appends `name` from `name ` and `review` from the LLM output `text`.

Canonical export: [workflows/workflow.json](workflows/workflow.json).

## Technologies and integrations

n8n Form Trigger v2.6, Merge v3.2, Google Sheets v4.7, LangChain Basic LLM Chain v1.9, and Ollama Chat Model v1; Ollama API and Google Sheets OAuth2 credentials.

## Import and setup

1. Follow the repository [setup guide](../../docs/setup-guide.md) and import the canonical JSON through n8n's workflow import interface.
2. Keep the workflow inactive while configuring it. Rebind placeholder credentials in the editor.
3. Provide an Ollama service reachable from the n8n runtime with `llama3.2:latest` available. Configure its endpoint using the Ollama credential. Configure Google Sheets OAuth2, select your spreadsheet and Sheet1 tab, and provide `name` and `review` headers. Preserve the form keys `name ` and `your review `, including trailing spaces.
4. Save and inspect the configured nodes before any deliberate test.

No environment-variable expressions are present in this workflow. Credentials belong in n8n's credential store; no `.env.example` is required. See [security and restoration](../../docs/security.md) for all sanitized field categories.

## Example input and output

Illustrative form item: `{"name ": "Example Customer", "your review ": "The service was excellent."}`. The prompt requests exactly `Positive`, `Negative`, or `Neutral`. If the model returns `Positive` in `text`, the appended row maps `name` to the customer and `review` to `Positive`. This conditional example is not an accuracy claim.

## Testing

Inspect both Merge inputs and the sheet mappings. In a later controlled test, use positive, negative, and neutral dummy reviews with a disposable sheet; check actual model output, item alignment, and label formatting. No model request or sheet write was made during preparation.

## Known limitations

The prompt requests a single label, but no parser or strict output validator enforces it. The original review is not mapped into the sheet; the `review` column stores the label. Combining by position assumes aligned items. Accuracy, language coverage, latency, and external compatibility have not been tested.

## Future improvements

Consider structured output validation, preserving the source review, and an evaluated review dataset in a future revision. These are suggestions, not implemented features.

[Repository overview](../../README.md) · [Architecture](../../docs/architecture.md)
