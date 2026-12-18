# Security and Configuration Restoration

## Findings in original exports

No literal API key, password, or access token was observed during inspection. Originals contain personal email recipients, a personal form placeholder, credential IDs/names, spreadsheet and Airtable resource identifiers, Google Docs folder identifiers, cached resource URLs, webhook identifiers, and workflow/instance metadata. Credential references are not the credentials themselves.

Locations: Gmail automation and Smart car (including their duplicates) contain recipients and Sheets bindings; Hotel Reservation contains Airtable bindings; Sentiment analytics v2 contains Sheets/Ollama credential references; ADV contains Gmail, Sheets, Docs, Gemini/Ollama references and private destinations. All exports contain instance/workflow metadata. Sensitive values are intentionally not reproduced here.

The later RAG Chatbot source contained a Google Drive folder locator and cached URL, Google Drive/Chroma/Gemini credential references, a chat webhook ID, and workflow/instance metadata. It contained no literal API key, authentication token, personal data, private execution payload, or non-empty pinned data. Its publication export applies the same placeholder/removal policy.

## Publication transformations

| Field category | Publication treatment | Restore after import |
| --- | --- | --- |
| Gmail `sendTo` | Reserved `example.invalid` recipients; recipient count preserved | Controlled test recipients, then intended destinations |
| Form display placeholders | `Example Customer` | Optional display text; keep field labels unchanged |
| Credential reference IDs/names | Generic placeholders; credential types retained | Select local credentials in each node |
| Resource locator values and Docs folder ID | Consistent `REPLACE_RESOURCE_*` placeholders | Select your own documents, bases, tables, and folders |
| Sheet locator values | Synthetic numeric IDs; existing locator mode/type retained | Re-select the intended tab in the editor |
| Cached resource URLs | Removed | Recreated by selecting targets locally |
| Cached document/base/table names | Generic configuration labels | Recreated by selecting targets locally |
| Webhook IDs and explicit webhook path | Deterministic replacement UUIDs | Generate or verify routes on your own instance |
| Top-level workflow ID, version ID, and metadata | Removed | Let the local instance assign its metadata |

Sheet display names are retained to describe intended tabs; they are not access credentials. Node IDs remain unchanged to preserve graph identity. Connections, expressions, system prompts, model configuration, schemas, schedule interval, and activation flags are unchanged. In particular, ADV retains `active: true`. Do not enable it before reviewing its connected Gmail and document-creation capabilities.

## Local originals and publication

Untouched originals, duplicate exports, prior empty documentation, and prior empty directories reside in the sibling local backup `../local-backups/repository-organization-2026-11-11/` relative to the repository root. A private manifest records original SHA-256 hashes. This backup is outside the publishable directory; do not upload the surrounding workspace or backup.

Store actual credentials in n8n's credential store. Keep runtime databases, logs, credentials, caches, and private exports out of version control using the supplied `.gitignore`. No environment-variable configuration is referenced by these exports, so no `.env.example` was created.

`.gitignore` does not erase previously committed information. Ancestor Git history was not scanned. If any original secrets were shared elsewhere, review that history and rotate actual compromised credentials through their providers. Avoid publishing customer names, phone numbers, reviews, or booking conversations in later test notes.
