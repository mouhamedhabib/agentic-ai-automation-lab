# Setup Guide

## Prerequisites

Provide your own n8n installation supporting the node types and versions in each export. No application version was supplied, so minimum n8n compatibility cannot be established from these files. There are no repository dependencies to install or build commands to run.

Provide access to the integrations required by the chosen project: Gmail/Sheets OAuth2, Airtable Personal Access Token, Ollama service with `llama3.2:latest`, Gemini API and Google Docs OAuth2 for ADV, or Gemini/Google Drive and local ChromaDB for RAG Chatbot. Node versions and exact field requirements are listed in each project README. An Ollama endpoint must be reachable from the n8n runtime; container-local `localhost` may not point to the host service. RAG Chatbot's native Windows procedure is in its dedicated [setup guide](../projects/rag-chatbot/docs/setup-guide.md).

## Import and restore configuration

1. Work in an isolated n8n environment. Import `projects/<project>/workflows/workflow.json` through the workflow import interface.
2. Inspect activation state before enabling anything. ADV retains its original `active: true`; the other four exports contain `false`. Import behavior was not tested.
3. Select newly configured credentials for every credential-bearing node. Placeholder references are not working credentials.
4. Select your own spreadsheet/document, sheet tab, Airtable base/table, and Docs folder where applicable. Resource locator IDs, cached URLs, and sheet IDs were sanitized. Re-select targets in the editor instead of using the placeholders.
5. Set controlled Gmail recipients and inspect subjects and body expressions. Generate or verify new form/chat/webhook routes in your instance; original webhook identifiers were replaced.
6. Match destination schemas exactly, including significant trailing spaces documented per project. Review the [security restoration table](security.md).
7. Save and review the configured graph. Address known limitations in a separate functional change before any deployment.

## Testing boundaries

The repository has been statically validated only. No credentials were verified, workflows imported into a running n8n instance, models queried, or remote resources accessed. Perform future tests with synthetic data, disposable destinations, and controlled recipients. A manual run can still send email, create documents, or modify a sheet/table.

Follow the test suggestions in the individual project READMEs. Record actual versions and outcomes in [future notes](future-notes/README.md). Do not represent expected mappings as observed results.

## Git boundary

Publish only the `agentic-ai-learning-journey` directory. Its sibling `local-backups` directory contains unsanitized originals and must remain private. The workspace previously resolved Git to `C:/`; never stage from that ancestor. Verify that `git rev-parse --show-toplevel` inside this repository resolves to this directory before any future staging. Publishing, committing, and pushing require separate authorization.
