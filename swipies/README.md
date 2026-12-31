# Swipies AI — plugin for Claude

Connects Claude to [Swipies AI](https://swipies.app): knowledge-base search, datasets and documents, chat assistants, token limits. Swipies also connects to CRMs and can run on your own servers.

## What the Swipies tools can do

The plugin connects Claude to the Swipies MCP server at `https://api.swipies.app/api/v1/agent-access/mcp`. You sign in to your own Swipies account with OAuth; every action runs with that account's permissions and quotas.

- **Read:** list and search your knowledge bases, list documents and their indexed text, list chat assistants and their conversations, check plan limits, estimate a plan for a dataset.
- **Create and change:** create knowledge bases, rename them or overwrite their description, upload documents, start indexing, create chat assistants and send questions to them.
- **Delete:** permanently delete knowledge bases (with all their documents) and permanently delete documents. Deletes cannot be undone. These tools and the rename tool are marked destructive, so Claude asks you before running them.

The tools do not send email or messages, publish content, take payments or change who has access to anything.

## CRM integrations

The Swipies platform connects its chatbots and knowledge bases to amoCRM, Bitrix24, 1C (1C:Enterprise, 1C:ERP), Planfix, HubSpot and Salesforce, and to any other CRM through webhooks and the REST API. These connections are set up in the Swipies app (app.swipies.app); this plugin's tools don't read or write CRM records themselves.

## Run Swipies on your own servers

- **Self-Hosted License** (about $199 a year): deploy with Docker or Kubernetes and activate with a license key. Works with local models (Ollama, vLLM) or any OpenAI-compatible API, including offline and air-gapped. Get a license: https://api.swipies.app/user-setting/license
- **Enterprise On-Premise:** on-site deployment, SLA support and white-label under a custom contract: https://enterprise.swipies.app

With a self-hosted install, connect Claude to your own server by adding a custom connector with your server address followed by `/api/v1/agent-access/mcp`.

## Install (Claude Code)
```
/plugin marketplace add Sardorr555/swipies-claude-plugin
/plugin install swipies@swipies
```
On first use Claude asks you to sign in to Swipies.

Support: support@swipies.app

Privacy policy: https://swipies.app/privacy.html

Terms of service: https://swipies.app/terms.html
