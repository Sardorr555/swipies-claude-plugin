# Swipies AI — plugin for Claude

Connects Claude to [Swipies AI](https://swipies.app): knowledge-base search, datasets and documents, Telegram/WhatsApp/web bots, token limits.

## What the Swipies tools can do

The plugin connects Claude to the Swipies MCP server at `https://api.swipies.app/api/v1/agent-access/mcp`. You sign in to your own Swipies account with OAuth; every action runs with that account's permissions and quotas.

- **Read:** list and search your knowledge bases, list documents and their indexed text, list chat assistants and their conversations, check plan limits, estimate a plan for a dataset.
- **Create and change:** create knowledge bases, rename them or overwrite their description, upload documents, start indexing, create chat assistants and send questions to them.
- **Delete:** permanently delete knowledge bases (with all their documents) and permanently delete documents. Deletes cannot be undone. These tools and the rename tool are marked destructive, so Claude asks you before running them.

The tools do not send email or messages, publish content, take payments or change who has access to anything.

## Install (Claude Code)
```
/plugin marketplace add Sardorr555/swipies-claude-plugin
/plugin install swipies@swipies
```
On first use Claude asks you to sign in to Swipies.

Support: support@swipies.app

Privacy policy: https://swipies.app/privacy.html

Terms of service: https://swipies.app/terms.html
