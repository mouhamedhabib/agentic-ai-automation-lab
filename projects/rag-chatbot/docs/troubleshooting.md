# Troubleshooting

This page separates observed facts from explanations that still need verification. Errors reported during development are not automatically evidence of a single root cause.

## ChromaDB connection or collection discovery errors

**Observed:** n8n could not connect to ChromaDB or populate the collection selector in some development attempts.

**Confirmed checks:** ChromaDB must be running and reachable on port 8000 from the n8n process. Both vector-store nodes must use a valid self-hosted Chroma credential and the same `rag_documents` collection. Starting ChromaDB before n8n and re-opening the node can refresh discovery.

**Not yet proven:** A specific ChromaDB/n8n version mismatch, tenant/database mismatch, stale selector cache, or networking layer was not isolated as the universal root cause. Inspect both service logs and test the Chroma heartbeat/API from the same Windows host before changing versions.

## Gemini model discovery returns no data

**Observed:** the n8n Gemini model selector returned no models in an affected setup.

**Possible causes:** invalid/unauthorized credentials, provider API or project configuration, account/region availability, node-version compatibility, or a transient discovery request failure. The empty list alone does not prove that a particular model is unsupported. Verify the credential and API response, then enter only a model identifier confirmed for that account if the node supports manual entry.

The current export explicitly stores `models/gemini-embedding-001` on both embedding nodes and `models/gemini-3.8-flash` on the secondary chat node. The primary chat node exports no model name.

## Gemini 2.5 Flash HTTP 404

**Observed:** an earlier affected model connection configured for Gemini 2.5 Flash returned HTTP 404 during development.

**Confirmed conclusion:** that model identifier/endpoint combination was not found by the API used in that run.

**Not proven:** the evidence does not distinguish a retired or unavailable model, an incorrect identifier, an API-version mismatch, account/region restrictions, or node integration behavior. The current export no longer shows a Gemini 2.5 Flash identifier; it shows `models/gemini-3.8-flash` on the secondary connection. This documentation records the historical error without claiming that changing the identifier fixed it or that the current identifier is valid.

## Unsupported nested PDF metadata

**Observed:** passing PDF-derived documents with nested metadata caused an unsupported-metadata failure on the vector-store path.

**Implemented workaround:** the current workflow uses **Extract from File** and configures **Default Data Loader1** in expression-data mode with only `{{$json.text}}`. This sends plain extracted text into document loading instead of forwarding the nested metadata structure.

**Tradeoff:** source filename, page, section, and table metadata are not explicitly mapped into stored documents. Retrieval therefore has less provenance information, and the workflow cannot cite pages from its current configuration.

## Missing `date-fns` associated with `ts-ics`

**Observed:** the local n8n environment reported a missing `date-fns` module in a dependency path associated with `ts-ics`.

**Scope:** none of this workflow's nodes uses calendar/ICS functionality, so this appears to be an n8n installation dependency-resolution problem rather than RAG graph logic.

**Recommended response:** capture the full stack trace and installed Node.js/npm/n8n versions, then repair or reinstall the n8n installation using its supported package versions. Do not add `date-fns` to this documentation-only repository as an unverified workaround. The exact upstream packaging root cause has not been confirmed.

## Financial table headers can be lost

**Risk, not a confirmed failure for every query:** PDF text extraction linearizes tables, and default chunking can separate a column header (for example, fiscal years or units in millions) from the values it qualifies. This can make a retrieved figure ambiguous or wrong even when similarity search finds the correct row.

Inspect the extracted `text`, stored chunks, and retrieved context. For a future functional revision, consider a table-aware extractor, explicit splitter settings, repeated table headers in chunks, and metadata containing page/section/unit fields. None of those improvements is implemented in the current export.

## Duplicate ingestion

The trigger watches new-file events, but the insert node uses `clearCollection: false` and no duplicate check or stable document ID is present. Replaying or re-uploading a document can therefore add duplicate chunks. Duplicate prevention is pending validation and implementation.
