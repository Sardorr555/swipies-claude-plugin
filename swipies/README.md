# Swipies AI plugin for Claude

Connects Claude to Swipies AI: knowledge-base search, datasets and documents, chat assistants and token limits. Swipies also connects to CRMs and can run on your own servers.

## What the Swipies tools can do

You sign in to your own Swipies account with OAuth; every action runs with that account's permissions and quotas.

- **Read:** list and search your knowledge bases, list documents and their indexed text, list chat assistants and their conversations, check plan limits, estimate a plan for a dataset.
- **Create and change:** create knowledge bases, rename them or overwrite their description, upload documents, start indexing, create chat assistants and send questions to them.
- **Delete:** permanently delete knowledge bases (with all their documents) and permanently delete documents. Deletes cannot be undone. These tools and the rename tool are marked destructive, so Claude asks you before running them.

The tools do not send email or messages, publish content, take payments or change who has access to anything.

## CRM integrations

The Swipies platform connects its chatbots and knowledge bases to amoCRM, Bitrix24, 1C (1C:Enterprise, 1C:ERP), Planfix, HubSpot and Salesforce, and to any other CRM through webhooks and the Swipies API. These connections are set up in the Swipies app; this plugin's tools don't read or write CRM records themselves.

## Run Swipies on your own servers

- **Self-Hosted License** (about 199 USD a year): deploy with Docker or Kubernetes and activate with a license key. Works with local models (Ollama, vLLM) or any OpenAI-compatible model service, including offline and air-gapped setups. Buy the license in your Swipies account settings.
- **Enterprise On-Premise:** on-site deployment, SLA support and white-label under a custom contract. Contact Swipies support.

With a self-hosted install, connect Claude to your own Swipies server as a custom connector; Swipies support gives you the connector address for your install.

Support: contact Swipies support through the Swipies website.
