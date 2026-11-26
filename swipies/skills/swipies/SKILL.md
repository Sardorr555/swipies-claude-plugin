---
name: swipies
description: Use when the user wants to work with their Swipies AI account — search a Swipies knowledge base, manage datasets or documents, check Telegram/WhatsApp/web bots, or see token limits and plans.
---

# Swipies AI

The Swipies connector gives access to the user's Swipies AI tenant.

## Typical flow
1. Call `swipies_list_operations` to see what operations exist (datasets, documents, chats, bots, search).
2. Call `swipies_describe_operation` for the parameters of the one you need.
3. Run it with the matching execute tool.
4. For quota questions use `swipies_get_account_limits`; for pricing use `swipies_list_plans`.

## Good practice
- Before any operation that creates, changes or deletes data, tell the user what will change and get a yes.
- When answering from a knowledge base, name the document the answer came from.
- Never show API keys or tokens in replies.
