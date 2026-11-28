# Contributing

Thanks for helping make CreateWithAI Hub better.

## Suggest a tool, MCP server or skill

Use [createwithaihub.com/submit](https://createwithaihub.com/submit) (free account) or
[open an issue](https://github.com/CreateWithAIHubAcc/createwithaihub-mcp/issues/new?template=suggest-a-tool.yml).
Include the official link. Every listing is checked by a person against its official pages before it's published,
and payment is never required to be listed ([listing guidelines](https://createwithaihub.com/guidelines)).

## Report a wrong detail or a broken link

[Open a bug report](https://github.com/CreateWithAIHubAcc/createwithaihub-mcp/issues/new?template=bug-report.yml)
with the listing's URL and what's wrong.

## Improve the plugin

This repo holds the Claude Code plugin: the skill in `skills/`, the slash commands in `commands/` and the MCP
connection in `.mcp.json`. The MCP server itself runs at `https://createwithaihub.com/mcp`.

1. Fork the repo and make your change.
2. Test it locally in Claude Code:
   ```text
   /plugin marketplace add ./path/to/your/fork
   /plugin install createwithaihub@createwithaihub
   ```
3. Open a pull request saying what you changed and why, with an example prompt that works better.

Keep instructions short and concrete; the skill is read by the model on every relevant request.
