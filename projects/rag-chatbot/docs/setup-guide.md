# Windows Setup Guide

These instructions reproduce the intended native Windows development layout: n8n installed through npm on port 5678 and ChromaDB installed in a Python virtual environment on port 8000. Docker, WSL service deployment, Pinecone, and Ollama are not required.

## Prerequisites

- A supported Node.js release with npm
- Python with the `py` launcher and virtual-environment support
- A Google Cloud project/OAuth client authorized for Google Drive access
- A Google Gemini API key
- A test Google Drive folder containing PDFs you are permitted to process

Record the versions actually used in test notes. Provider model availability and charges depend on the Gemini account and region; do not assume any model is free or enabled.

## Install and start ChromaDB

Run in PowerShell from a development directory:

```powershell
py -m venv .venv
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install chromadb
New-Item -ItemType Directory -Force -Path .\chroma-data | Out-Null
chroma run --path .\chroma-data --host localhost --port 8000
```

Leave that terminal running. If the installed package does not expose the `chroma` command, confirm the installed ChromaDB version and its CLI entry point rather than changing the workflow blindly.

## Install and start n8n

Open a second PowerShell terminal:

```powershell
npm install --global n8n
$env:N8N_PORT = "5678"
n8n start
```

Open `http://localhost:5678`. Global npm installation is intentional for this local learning setup; no repository package manifest is required.

## Import and configure

1. Import [`../workflows/workflow.json`](../workflows/workflow.json) through n8n's workflow import interface.
2. Keep the workflow inactive while configuring it. The source export has `active: true`, but the placeholders cannot run as published.
3. Create a Google Drive OAuth2 credential in n8n and assign it to **Google Drive Trigger** and **Download file**. Re-select the folder to replace `REPLACE_RESOURCE_1`.
4. Create a ChromaDB self-hosted credential pointing to `http://localhost:8000` and assign it to both Chroma nodes. Confirm that `rag_documents` can be selected or entered.
5. Create a Google Gemini credential using your API key and assign it to both embedding nodes and both chat-model nodes. Keep `models/gemini-embedding-001` unless your account/runtime proves it unavailable.
6. Inspect **Google Gemini Chat Model** and explicitly select a model if n8n requires one; its export has no `modelName` field.
7. Verify whether the secondary model expression `models/gemini-3.8-flash` is supported by the installed n8n node and the current Gemini API. Do not substitute a model silently in the repository workflow; a functional change requires separate approval.
8. Confirm both Chroma nodes use exactly `rag_documents`. Save the workflow, then test ingestion and retrieval manually before activation.

## Google integration notes

Grant only the Drive scopes required to list/watch and download test files. Keep OAuth client secrets and Gemini API keys in n8n's credential store, never in workflow parameters or committed `.env` files. The Drive trigger polls every minute and reacts only to `fileCreated` in the selected folder; moving, updating, or replacing an existing file is not documented as an ingestion event.

## Safe startup order

Start ChromaDB first, then n8n. Confirm port 8000 is reachable from the same Windows environment in which n8n runs. Because both services are native Windows processes in this guide, `localhost` addresses the host for both. If one service is later moved into a container or WSL, that networking assumption changes and is outside this setup.

Continue with [testing](testing.md) and consult [troubleshooting](troubleshooting.md) for known development issues.
