# Repository Audit

Audit and organization date: 2026-11-11. Initial inspection was read-only; organization followed explicit user approval. Five project identities were identified from actual nodes and connections, not filenames alone.

## Initial inventory

There were 12 files: eight valid n8n workflow exports and four zero-byte READMEs. No scripts, datasets, dependency manifests, runtime configs, or image assets were present.

| Original workspace-relative path | Classification |
| --- | --- |
| `agentic-ai-learning-journey\README.md` | Empty README |
| `agentic-ai-learning-journey\assets\ADV.json` | n8n workflow export |
| `agentic-ai-learning-journey\01-n8n-fundamentals\basic-workflows\gmail-automation\README.md` | Empty README |
| `agentic-ai-learning-journey\01-n8n-fundamentals\basic-workflows\gmail-automation\workflow.json` | n8n workflow export |
| `agentic-ai-learning-journey\01-n8n-fundamentals\basic-workflows\hotel-reservation\README.md` | Empty README |
| `agentic-ai-learning-journey\01-n8n-fundamentals\basic-workflows\hotel-reservation\workflow.json` | n8n workflow export |
| `agentic-ai-learning-journey\01-n8n-fundamentals\basic-workflows\smart-car\README.md` | Empty README |
| `agentic-ai-learning-journey\01-n8n-fundamentals\basic-workflows\smart-car\workflow.json` | n8n workflow export |
| `gmail automation.json` | n8n workflow export |
| `Hotel Reservation.json` | n8n workflow export |
| `sentiment analytics v2.json` | n8n workflow export |
| `Smart car.json` | n8n workflow export |

The root Gmail automation, Hotel Reservation, and Smart car exports are byte-identical SHA-256 duplicates of their nested `workflow.json` copies. There are five unique workflow contents. Gmail automation has 3 nodes, Hotel Reservation 2, Smart car 3, Sentiment analytics v2 5, and ADV 14.

Empty directories included `Workflows basic`, the nested `ADV` and `notes` folders, and an empty image-assets folder. These were preserved in the private backup, with no corresponding publication directories created.

## Organization implemented

The original nested tree and four root exports were moved into a separate local backup without deleting originals. The original empty `Workflows basic` directory was moved there as well. A new publishable tree at the same `agentic-ai-learning-journey` path contains one sanitized canonical export and one README per project. See the [root README](../README.md) for the final structure.

ADV is documented as a Tunisian AI Travel & Umrah Assistant prototype. Its conflicting device-purchase Gmail instruction, disconnected computer catalogue, duplicate Umrah tool target, missing prompt-referenced sheet targets, and connected Docs creation tool remain unchanged and are described in its [README](../projects/adv/README.md).

## Security

The original exports exposed personal recipients and deployment-specific identifiers, but no literal authentication secrets were observed. Publication copies replace destination/credential identifiers and remove private metadata and cached URLs. See [security](security.md) for exact categories and import restoration requirements. Unsanitized originals remain outside this repository; no original export was overwritten.

## Validation

- All 12 original files were hashed before relocation and verified byte-for-byte afterward; hashes are in the private backup manifest.
- All eight original JSON files and five publication JSON files parse successfully.
- Each project has exactly one canonical workflow export.
- Node IDs and names are unique within each original export; all connection endpoints resolve to existing nodes.
- Publication connections, node IDs/names/types/versions/positions, expressions, prompts, execution settings, and activation flags match the corresponding original.
- Every structural JSON difference is restricted to the security field categories documented in security.md; no workflow repair or rewiring was performed.
- Local relative Markdown links resolve; workflow inspection found no local runtime file dependencies.
- Private original identifier values and email recipients are checked against publication file contents.
- No workflow, model, email, form, webhook, or remote-data action was executed. Import compatibility and runtime behavior remain unverified.

| Project | Sanitized or removed JSON paths |
| --- | --- |
| gmail-automation | 14 |
| hotel-reservation | 13 |
| smart-car | 16 |
| sentiment-analytics-v2 | 14 |
| adv | 64 |

At the time of the initial five-project audit, all five projects remained prototypes and no test evidence supported production readiness. Source `pinData` was empty. No license, environment template, or third-party dependency was added. No commit or push was performed. The ancestor repository was not modified.

An empty Git repository was initialized only inside `agentic-ai-learning-journey`. Its verified Git root is that directory, so Git discovery there no longer resolves to `C:/`. No files were staged. The local backup also includes the organization script and a field-path-only sanitization manifest for review; neither belongs to the public repository.

## Remaining work

Restore deployment bindings in a local n8n instance, verify node compatibility and destination schemas, review ADV conflicts, and perform deliberate controlled tests. A future functionality change should be separate from this organization. Add observed outcomes to [future notes](future-notes/README.md).

## RAG Chatbot integration addendum — 2026-12-18

A sixth source export, `projects/ragChatBot.json`, was audited and reorganized as `projects/rag-chatbot/workflows/workflow.json` with project-specific documentation. It contains 16 nodes and two independent trigger paths: Google Drive PDF ingestion and agentic chat retrieval. Both paths use the ChromaDB collection `rag_documents` and Gemini embedding model `models/gemini-embedding-001`. The secondary tool chat node exports `models/gemini-3.8-flash`; the primary agent chat node has no explicit model field.

Security review found credential references, a Drive folder ID/cached URL, chat webhook ID, and top-level workflow/instance metadata, but no literal credentials, personal information, or pinned execution data. The publication copy replaces/removes those deployment-specific fields while preserving node IDs/types/versions/positions, connections, prompts, model expressions, collection settings, activation state, and execution settings.

The integration adds the project README plus architecture, setup, node-reference, troubleshooting, and testing pages. Manual results supplied for this project are recorded as historical evidence; no workflow was executed during repository integration. JSON parsing, graph integrity, Markdown links, and secret-pattern checks are part of the final validation for this addendum.
