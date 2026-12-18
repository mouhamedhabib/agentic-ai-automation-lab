# Node Reference

The export contains 16 nodes: 14 functional nodes and two sticky notes. Node names below match the workflow exactly, including numeric suffixes.

## Knowledge-base pipeline

| Node | Type/version | Inputs and configuration | Output and purpose |
| --- | --- | --- | --- |
| Google Drive Trigger | Google Drive Trigger v1 | Polls every minute; watches a configured folder for `fileCreated`; Google Drive OAuth2 | Emits metadata for each detected new file and starts ingestion. |
| Download file | Google Drive v3 | Receives the trigger item; downloads file ID `{{$json.id}}`; Google Drive OAuth2 | Produces binary file data for extraction. |
| Extract from File | Extract From File v1.2 | PDF operation; receives the downloaded binary | Extracts PDF content into JSON, including the `text` consumed downstream. |
| Default Data Loader1 | Default Data Loader v1.1 | Expression-data mode; loads only `{{$json.text}}`; attached through `ai_document` | Converts extracted text into LangChain documents for insertion. No explicit splitter is attached. |
| Embeddings Google Gemini | Google Gemini Embeddings v1 | Explicit model `models/gemini-embedding-001`; Gemini credential; attached through `ai_embedding` | Converts ingestion document chunks into embedding vectors. |
| Chroma Vector Store | ChromaDB Vector Store v1.3 | Insert mode; collection `rag_documents`; batch size 10; `clearCollection: false`; receives extracted main item, documents, and embeddings | Writes documents/vectors to the local Chroma collection without clearing existing records. |

The main connection from **Extract from File** activates **Chroma Vector Store**. The loader and embedding nodes are AI sub-node dependencies rather than sequential main-path nodes.

## RAG chatbot pipeline

| Node | Type/version | Inputs and configuration | Output and purpose |
| --- | --- | --- | --- |
| When chat message received | Chat Trigger v1.5 | Default options; sanitized webhook ID | Emits the user's message/session to the agent. |
| AI Agent | Tools Agent v3.1 | Receives chat messages, a language model, memory, and vector-store tool; contains the financial grounding system message | Chooses when to call retrieval and produces the final response. |
| Google Gemini Chat Model | Google Gemini Chat Model v1.2 | Default options; no exported `modelName`; connected through `ai_languageModel` | Primary reasoning/generation model for the agent. The actual model must be verified after import. |
| Simple Memory | Window Buffer Memory v1.4 | No explicit parameters; connected through `ai_memory` | Supplies recent session conversation to the agent. Window size and isolation rely on node/runtime defaults. |
| Answer questions with a vector store | Vector Store Question Answer Tool v1.1 | Tool description restricts it to Apple's indexed financial statements; receives vector store and language model | Gives the agent a callable retrieval/answering tool. |
| Chroma Vector Store1 | ChromaDB Vector Store v1.3 | Collection `rag_documents`; default options; connected through `ai_vectorStore` | Performs semantic retrieval over the shared collection. No explicit top-K is exported. |
| Embeddings Google Gemini1 | Google Gemini Embeddings v1 | Explicit model `models/gemini-embedding-001`; connected through `ai_embedding` | Embeds retrieval queries for similarity search. |
| Google Gemini Chat Model1 | Google Gemini Chat Model v1.2 | Explicit expression `models/gemini-3.8-flash`; connected through `ai_languageModel` | Secondary model used inside the vector-store QA tool to synthesize retrieved context. Availability is unverified. |

## Canvas-only nodes

| Node | Purpose |
| --- | --- |
| Sticky Note | Labels the knowledge-base area. |
| Sticky Note1 | Labels the RAG chatbot area. |

## System prompt behavior

The agent is instructed to retrieve before answering financial questions, ground factual claims in stored documents, avoid invented figures/dates, identify insufficient evidence, distinguish quarterly from annual results, retain source currency/units/periods, use conversation history for follow-ups, match the user's language, and remain concise. These are prompt-level controls, not independently enforced validators.
