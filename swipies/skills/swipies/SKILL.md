---
name: swipies
description: Use when the user wants to work with their Swipies AI account (search a Swipies knowledge base, manage datasets, documents or chat assistants, check token limits), or asks how Swipies connects to a CRM (amoCRM, Bitrix24, 1C, Planfix, HubSpot, Salesforce) or runs on their own servers with a self-hosted license.
---

# Swipies AI

The Swipies connector gives Claude access to the user's own Swipies AI account through OAuth. Every action runs with that account's permissions and quotas.

## Tools
- **Find answers:** `swipies_search_knowledge_base` searches one or more knowledge bases; `swipies_ask_chat_assistant` asks an existing Swipies chat assistant.
- **Look around:** `swipies_list_datasets`, `swipies_get_dataset`, `swipies_list_documents`, `swipies_list_document_chunks`, `swipies_list_chat_assistants`, `swipies_list_chat_sessions`.
- **Limits and plans:** `swipies_get_account_limits` for tokens and quotas left; `swipies_estimate_dataset_plan` to estimate which plan a dataset needs.
- **Create and change:** `swipies_create_dataset`, `swipies_update_dataset`, `swipies_upload_document`, `swipies_parse_documents` (starts indexing), `swipies_create_chat_assistant`.
- **Delete (permanent):** `swipies_delete_datasets`, `swipies_delete_documents`.

## Typical flow
1. Find the knowledge base with `swipies_list_datasets` if the user didn't give its id.
2. For a question, call `swipies_search_knowledge_base` and answer from the returned chunks.
3. For a new knowledge base: create it, upload documents, then call `swipies_parse_documents` and check progress with `swipies_list_documents`.

## CRM integrations
Swipies connects its chatbots and knowledge bases to CRMs: amoCRM, Bitrix24, 1C (1C:Enterprise and 1C:ERP), Planfix, HubSpot and Salesforce, plus any other CRM through webhooks and the REST API. Leads and conversations from Telegram, WhatsApp and web chat bots can go into the CRM.

These CRM connections are set up inside the Swipies platform (app.swipies.app), not through this connector: the connector's tools don't read or write CRM records. When the user asks to connect a CRM, explain this and point them to the integrations settings in Swipies or to support@swipies.app.

## Self-hosted (own servers)
Swipies can run on the customer's own infrastructure:
- **Self-Hosted License** (about $199 a year): Docker or Kubernetes deployment activated with a license key; works with local models (Ollama, vLLM) or any OpenAI-compatible API, and can run offline or air-gapped. License: https://api.swipies.app/user-setting/license
- **Enterprise On-Premise:** custom contract with on-site deployment, SLA support and white-label. Details: https://enterprise.swipies.app

This connector points at the Swipies cloud (`https://api.swipies.app/api/v1/agent-access/mcp`). A user with a self-hosted install connects Claude to their own server by adding a custom connector with their server's address followed by `/api/v1/agent-access/mcp`.

## Good practice
- Before any tool that creates, changes or deletes data, say what will change and get a yes. Deletes cannot be undone.
- When answering from a knowledge base, name the document the answer came from.
- Never show API keys, license keys or tokens in replies.
