# Architecture

## Pipeline separation

The workflow has two entry points. The ingestion path runs when Google Drive reports a newly created file in the configured folder. It downloads the file, extracts PDF text, turns that text into LangChain documents, embeds those documents, and inserts the vectors into ChromaDB. The chat path runs when a user submits a chat message. It lets an AI agent call a retrieval tool, which searches the same collection and supplies relevant document context for answer generation.

```mermaid
flowchart LR
  subgraph I[Knowledge-base ingestion]
    GDT[Google Drive Trigger] --> D[Download file]
    D --> E[Extract from File: PDF]
    E --> VS[Chroma Vector Store: insert]
    L[Default Data Loader1: json.text] -. documents .-> VS
    IE[Gemini embeddings] -. vectors .-> VS
  end

  subgraph C[RAG chat]
    CT[Chat Trigger] --> A[AI Agent]
    PM[Primary Gemini chat model] -. language model .-> A
    M[Simple Memory] -. conversation context .-> A
    T[Vector-store question tool] -. tool .-> A
    RVS[Chroma Vector Store1: retrieve] -. vector store .-> T
    RE[Gemini embeddings] -. query vector .-> RVS
    SM[Secondary Gemini chat model] -. tool language model .-> T
  end

  VS <--> COL[(ChromaDB collection\nrag_documents)]
  RVS <--> COL
```

The two Chroma nodes are different n8n nodes but reference the same collection name, `rag_documents`, through the same credential type. This shared collection is the handoff between ingestion and retrieval.

## Ingestion and chunking

`Extract from File` converts downloaded PDF binary data into JSON text. `Default Data Loader1` reads only `{{$json.text}}`; this text-only handoff avoids passing nested PDF metadata that the vector-store path rejected during development. The loader supplies documents to the insert-mode Chroma node, while `Embeddings Google Gemini` supplies vectors created with `models/gemini-embedding-001`.

No explicit text-splitter node or chunk-size/overlap setting exists in the export. Chunking therefore uses behavior supplied by the installed Default Data Loader/vector-store node versions. A manual run produced eight stored chunks, but eight is an observed result for that document, not a guaranteed configuration. Financial tables are especially sensitive: splitting or PDF linearization can separate a heading from its values or omit repeated column headers.

The Chroma insert node uses an embedding batch size of 10 and `clearCollection: false`. It appends rather than clearing the collection. The workflow does not assign stable source IDs, test for an existing file, or delete old chunks, so replaying the same file may duplicate content.

## Retrieval and answer generation

Semantic search embeds the user's query with the same embedding model family used during ingestion and compares it to stored vectors. The closest vectors are returned as context. The export does not set a top-K value on `Chroma Vector Store1`; the effective retrieval count is the default of the installed n8n node version and should be verified in the editor/runtime before making accuracy claims.

The agent's system message requires knowledge-base retrieval for financial questions, forbids invented facts, preserves source units/reporting periods, and instructs the agent to say when evidence is insufficient. These instructions support grounding, but they are not a cryptographic guarantee: retrieved context and actual agent/tool behavior still need evaluation.

```mermaid
sequenceDiagram
  actor User
  participant Chat as n8n Chat Trigger
  participant Agent as AI Agent
  participant Memory as Simple Memory
  participant Tool as Vector-store tool
  participant Embed as Gemini embeddings
  participant Chroma as ChromaDB rag_documents
  participant ToolLLM as Secondary chat model

  User->>Chat: Financial question
  Chat->>Agent: Message and session context
  Agent->>Memory: Read conversation history
  Agent->>Tool: Search the knowledge base
  Tool->>Embed: Embed query
  Embed-->>Tool: Query vector
  Tool->>Chroma: Similarity search
  Chroma-->>Tool: Relevant document chunks
  Tool->>ToolLLM: Produce tool answer from chunks
  ToolLLM-->>Tool: Retrieved answer/context
  Tool-->>Agent: Tool result
  Agent->>Memory: Store conversation turn
  Agent-->>Chat: Grounded response
  Chat-->>User: Answer
```

## Two chat-model connections

`Google Gemini Chat Model` is the AI Agent's language model: it reasons over the user message, conversation history, instructions, and tool results to form the final response. `Google Gemini Chat Model1` belongs to the vector-store question tool: it synthesizes an answer from retrieved chunks for that tool call. They serve different orchestration layers even if both ultimately use Gemini. Only the secondary node has an explicit exported model expression (`models/gemini-3.8-flash`); the primary node relies on configuration not represented by a model-name field in the export.

## Memory and session isolation

`Simple Memory` is a window-buffer memory connected to the agent with no explicit window size in the export. The Chat Trigger supplies the session used by the chat workflow, and n8n's chat/memory integration is expected to separate histories by session. That isolation and follow-up behavior have not yet been manually validated, so they remain pending rather than confirmed features.

## RAG versus fine-tuning

This project performs RAG. Source documents stay external to the chat model and are searched at request time; adding content changes the retrievable knowledge without training model weights. Fine-tuning would update model behavior by training on examples and is not implemented here. RAG is appropriate for cited, replaceable business documents, while fine-tuning is better suited to persistent behavior/style or task adaptation—not reliable storage of frequently changing financial facts.

## Chroma collections and Pinecone namespaces

A ChromaDB collection is a named container for embeddings, documents, metadata, and IDs. Both workflow paths point directly to the `rag_documents` collection. Pinecone, which is not a dependency of this project, commonly uses an index plus optional namespaces to partition records within that index. A namespace is not a second index and is not configured here. Conceptually, this workflow's collection provides the data boundary; migrating to Pinecone would require an explicit index/namespace design rather than treating the terms as identical.
