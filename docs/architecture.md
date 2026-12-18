# Architecture

This is a collection of independent n8n exports, not a deployed application. There is no supplied runtime, container configuration, custom script, shared code library, or local dataset.

| Project | Trigger | Processing | External side effects |
| --- | --- | --- | --- |
| Gmail automation | Every minute | Fan-out of trigger date | Gmail send; Sheets append |
| Hotel reservation | Form submission | Name and room mapping | Airtable record creation |
| Smart car | HTTP POST | Fan-out of body fields | Gmail send; Sheets append |
| Sentiment analytics v2 | Form submission | Ollama LLM chain; positional merge | Sheets append |
| ADV | Chat message | Gemini agent; memory; connected tools | Sheets reads; possible Gmail send and Docs creation |
| RAG Chatbot | New Drive file or chat message | PDF extraction, Gemini embeddings, Chroma retrieval, agent and memory | Drive reads; Chroma vector writes/reads; Gemini API calls |

Gmail automation and Smart car originally referenced the same spreadsheet with different tabs and shared credential references. Sharing a resource does not make them one project. Publication placeholders consistently represent shared resources, but each workflow can be configured independently after import.

Sentiment uses a fixed LLM chain rather than an agent tool loop. ADV uses an agent with six connected Sheets tools, Gmail, Docs creation, and memory. Its computer catalogue tool and Ollama model are disconnected. The travel prompt and tool configuration do not fully agree; see the [ADV limitations](../projects/adv/README.md).

RAG Chatbot contains separate ingestion and retrieval pipelines sharing the ChromaDB `rag_documents` collection. Its detailed topology, model roles, chunking/top-K caveats, and sequence diagrams are documented in the project [architecture](../projects/rag-chatbot/docs/architecture.md).

Node IDs, names, versions, positions, connections, expressions, prompts, field mappings, model names, and execution settings are preserved. Publication sanitization changes deployment bindings and removes private export metadata; it does not repair the known functional limitations.

There are no local file dependencies in the workflows. Moving exports therefore requires no relative runtime path changes. Remote resource bindings must be configured again after import.

[Setup](setup-guide.md) · [Security](security.md)
