---
description: Search CreateWithAI Hub for an AI tool, MCP server, skill, model or API by keyword.
argument-hint: <keywords, e.g. "browser testing">
---

Search for: $ARGUMENTS

If that is empty, ask in one line what they're looking for, then continue.

Use the `createwithaihub` MCP server's `search_resources` tool with short keywords taken from the request. If the
request names several alternatives or synonyms, pass them together with `match: "any"`. Set `works_with: "claude-code"`.

Show the top results as a short list: name, one line on what it does, pricing, and its link. Offer `get_resource`
for details on one of them, and `get_setup` (client `claude-code`) to install an MCP server the user picks; run any
setup command only after they agree.
