# RAG Chatbot

A local retrieval-augmented generation (RAG) workflow that indexes newly created Google Drive PDFs in ChromaDB and answers grounded questions about the indexed financial documents through n8n chat.

## Status

Learning prototype; the source export is active and that activation flag is retained. Manual development evidence confirms one PDF ingestion, eight stored chunks, semantic retrieval, correct annual Apple net-sales extraction, and rejection of an unrelated Samsung question. Memory follow-ups, update handling, duplicate prevention, broader retrieval accuracy, and production readiness remain unverified.

Keep the imported workflow inactive until credentials, model availability, the Drive folder, and both pipelines have been reviewed. The publication export contains placeholders and is not runnable without local configuration.

## Pipelines

The workflow contains two independent trigger paths that share the ChromaDB collection `rag_documents`:

1. **Knowledge-base ingestion:** Google Drive Trigger → Download file → Extract from File → Chroma Vector Store, with Default Data Loader1 and Embeddings Google Gemini attached to the vector store.
2. **RAG chat:** When chat message received → AI Agent. The agent uses Google Gemini Chat Model, Simple Memory, and Answer questions with a vector store. That tool uses Chroma Vector Store1, Embeddings Google Gemini1, and Google Gemini Chat Model1.

The embedding nodes explicitly use `models/gemini-embedding-001`. The secondary chat model explicitly uses `models/gemini-3.8-flash`. The primary agent model has no model name stored in the export and must be selected or verified after import. Model availability and billing are provider/account dependent; this project makes no free-tier guarantee.

Canonical export: [workflows/workflow.json](workflows/workflow.json).

## Technologies

- n8n installed with npm and running locally on port 5678
- ChromaDB installed in a Python virtual environment and running locally on port 8000
- Google Gemini API for embeddings and chat generation
- Google Drive OAuth2 for folder polling and PDF download
- n8n LangChain agent, memory, loader, vector-store, embedding, and chat-model nodes

## Documentation

- [Architecture](docs/architecture.md): pipeline boundaries, retrieval, memory, grounding, and Mermaid diagrams
- [Setup guide](docs/setup-guide.md): reproducible Windows PowerShell setup and import configuration
- [Node reference](docs/node-reference.md): all 16 nodes, settings, inputs, and outputs
- [Troubleshooting](docs/troubleshooting.md): observed errors, confirmed facts, and hypotheses
- [Testing](docs/testing.md): confirmed manual results, pending tests, and a validation checklist

## Learning objectives

- Build separate ingestion and retrieval paths in one n8n workflow.
- Convert PDF text into embeddings and persist it in a local vector database.
- Use semantic retrieval as an AI agent tool instead of relying on model memory.
- Preserve conversational context while keeping document evidence as the factual source.
- Understand the distinction between RAG and model fine-tuning.

## Security and limitations

The publication export replaces the Google Drive folder identifier, credential references, and chat webhook identifier, and removes workflow/instance metadata. No API key, token, personal data, private URL, or pinned execution payload remains in the canonical export. Rebind every placeholder locally; never store actual secrets in workflow JSON.

No explicit text splitter or top-K value is present in the export, so chunking and retrieval count depend on the installed node version's defaults. New-file polling does not implement duplicate detection or document replacement. PDF extraction may lose table structure or repeated headers, which can weaken financial retrieval.

[Repository overview](../../README.md) · [Repository security](../../docs/security.md)
