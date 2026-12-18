# Testing and Validation

## Confirmed manual results

The following outcomes were reported from manual development testing:

| Test | Result |
| --- | --- |
| PDF ingestion | Passed: a PDF was downloaded, extracted, embedded, and inserted. |
| ChromaDB storage | Passed: eight chunks were stored in `rag_documents`. |
| Semantic retrieval | Passed: relevant indexed content was retrieved for an in-scope query. |
| Annual Apple net sales | Passed: FY2026 was returned as **$478,834 million** and FY2025 as **$416,161 million** from the indexed report. |
| Out-of-scope question | Passed: the chatbot rejected a Samsung Galaxy S24 Ultra question rather than answering from unrelated knowledge. |

These are manual results for the tested environment and indexed report. They are not automated regression tests, performance benchmarks, or proof of comprehensive financial accuracy.

## Pending validation

- Conversation-memory follow-ups and session isolation
- False-premise detection
- Dynamic knowledge updates after file creation or replacement
- Duplicate-document prevention
- Retrieval behavior across more reports, table layouts, languages, and ambiguous periods
- Exact effective top-K and chunking defaults for the installed n8n version
- Primary and secondary model availability after a fresh import
- Production readiness, including authentication, access control, monitoring, backups, rate limits, and recovery
- Comprehensive retrieval accuracy evaluation against a labeled question set

## Recommended manual test procedure

1. Start ChromaDB and n8n, keep the workflow inactive, and configure all placeholder credentials/resources.
2. Use a disposable Drive folder and a permitted PDF. Record the document hash/name and collection count before ingestion.
3. Trigger one ingestion and inspect extracted text, loader output, stored chunk count, and Chroma collection contents. Check whether tables retain year/unit headers.
4. Ask an answerable question whose expected value is visible in the source. Inspect the retrieved chunks before judging the final response.
5. Ask a question outside the indexed corpus and verify that the assistant says the information is unavailable rather than using unsupported world knowledge.
6. Ask an ambiguous or false-premise financial question and record the actual behavior; this test is currently pending.
7. Ask a follow-up that omits the subject, then open a separate chat session and repeat it to assess memory and isolation; both are currently pending.
8. Re-run or re-upload the same PDF and compare collection IDs/counts to determine duplicate behavior; prevention is currently pending.

Record runtime versions, selected model identifiers, timestamps, input questions, retrieved chunks, and outputs. Do not convert expected results into claims of success until the run is observed.
