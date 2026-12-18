# Agentic AI Learning Journey

A learning portfolio of six n8n automation projects, covering scheduled notifications, form processing, webhook events, local sentiment classification, a Tunisian travel assistant, and a local vector-backed financial RAG chatbot. The repository contains inspected workflow exports and developer documentation. Most projects have static validation only; the RAG chatbot additionally has the limited manual results documented in its test record.

## Projects

| Project | Purpose | Integrations | Status |
| --- | --- | --- | --- |
| [Gmail automation](projects/gmail-automation/README.md) | Send scheduled emails and log trigger dates | Gmail, Google Sheets | Prototype; inactive export |
| [Hotel reservation](projects/hotel-reservation/README.md) | Store a room request submitted through a form | n8n Forms, Airtable | Prototype; inactive export |
| [Smart car](projects/smart-car/README.md) | Notify and log a car-sale webhook event | Webhook, Gmail, Google Sheets | Prototype; inactive export |
| [Sentiment analytics v2](projects/sentiment-analytics-v2/README.md) | Classify review sentiment and log the result | n8n Forms, Ollama, Google Sheets | Prototype; inactive export |
| [ADV](projects/adv/README.md) | Tunisian AI Travel & Umrah Assistant | Gemini, Google Sheets, Gmail, Google Docs; disconnected Ollama | Prototype with conflicting configuration; active flag retained |
| [RAG Chatbot](projects/rag-chatbot/README.md) | Index Google Drive PDFs and answer grounded financial questions | Gemini, Google Drive, local ChromaDB, n8n LangChain nodes | Learning prototype; active flag retained; limited manual tests passed |

### RAG Chatbot project profile

The RAG Chatbot combines a Google Drive PDF ingestion path with an agentic retrieval path over the shared ChromaDB collection `rag_documents`. Its main features are automated new-file ingestion, PDF text extraction, Gemini embeddings, semantic vector search, conversational memory, and a financial grounding prompt. The stack is native Windows n8n/npm, Python-hosted ChromaDB, Google Drive OAuth2, and the Google Gemini API. See the [project documentation](projects/rag-chatbot/README.md), [architecture](projects/rag-chatbot/docs/architecture.md), and [test record](projects/rag-chatbot/docs/testing.md).

Learning objectives include separating ingestion from retrieval, using a vector-store tool for grounded answers, understanding RAG versus fine-tuning, and evaluating chunking, table extraction, session memory, and out-of-scope behavior. Confirmed manual evidence is deliberately narrow: one PDF produced eight chunks, semantic retrieval returned the tested Apple annual net-sales figures, and an unrelated Samsung question was rejected. Production readiness and the pending tests listed in the project documentation are not claimed.

## Technologies and prerequisites

These exports use n8n core nodes and `@n8n/n8n-nodes-langchain` nodes. AI configuration includes Ollama `llama3.2:latest` for sentiment, Gemini for ADV, and Gemini embeddings/chat models with local ChromaDB for the RAG Chatbot. ADV also retains a disconnected `gemma3:4b` Ollama node.

Use an n8n installation that supports the exported node versions, provider credentials, and your own Sheets/Airtable resources. No n8n application version or deployment configuration was supplied. Read the [setup guide](docs/setup-guide.md) before importing.

## Structure

```text
projects/
  gmail-automation/{README.md,workflows/workflow.json}
  hotel-reservation/{README.md,workflows/workflow.json}
  smart-car/{README.md,workflows/workflow.json}
  sentiment-analytics-v2/{README.md,workflows/workflow.json}
  adv/{README.md,workflows/workflow.json}
  rag-chatbot/
    README.md
    workflows/workflow.json
    docs/{architecture.md,setup-guide.md,node-reference.md,troubleshooting.md,testing.md}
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

Each project has one canonical publication export. Personal recipients, resource identifiers, credential references, and private metadata have been sanitized. Configure placeholders in the n8n editor after import; these files are not ready to run as supplied. Node IDs, wiring, expressions, prompts, and processing settings remain unchanged. Originals from the initial five-project organization are retained in a separate local backup outside this repository; the RAG source export was reorganized into its canonical sanitized path.

ADV retains its original `active: true` flag. Inspect it in an isolated environment and keep it inactive until configuration and side effects have been reviewed. See [security](docs/security.md) for the sanitization policy and publication precautions.

RAG Chatbot also retains `active: true`. Keep it inactive after import until the Drive folder, credentials, model availability, Chroma collection, and polling side effects have been reviewed.

## Documentation and development status

Start with the [documentation index](docs/README.md), [architecture](docs/architecture.md), and [repository audit](docs/repository-audit.md). [Future learning notes](docs/future-notes/README.md) provide a place for later observations.

All projects are learning prototypes. Static JSON and preservation checks apply repository-wide. No workflow was executed as part of this documentation integration. Historical manual RAG results are recorded separately and do not establish production readiness. Classification accuracy, live availability, booking correctness, broad retrieval accuracy, and production readiness remain unverified. No license has been selected.
