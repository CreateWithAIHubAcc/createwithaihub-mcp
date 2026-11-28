<div align="center">

<img src="assets/banner.png" alt="CreateWithAI Hub: tell Claude what you're building and get the right AI tools" width="100%">

# CreateWithAI Hub MCP

**Tell your AI assistant what you're building. Get the MCP servers, skills, coding agents, templates and APIs for every step, and set them up without leaving your editor.**

[![MCP Registry](https://img.shields.io/badge/MCP_Registry-com.createwithaihub%2Fhub-d97757?style=flat-square)](https://registry.modelcontextprotocol.io/v0/servers?search=com.createwithaihub)
[![Claude Code plugin](https://img.shields.io/badge/Claude_Code-plugin-101014?style=flat-square)](#claude-code-plugin-recommended)
[![Free, no account](https://img.shields.io/badge/free-no_account-2f7d4f?style=flat-square)](#privacy)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/CreateWithAIHubAcc/createwithaihub-mcp?style=flat-square)](https://github.com/CreateWithAIHubAcc/createwithaihub-mcp/stargazers)

[Install](#install) · [What you can ask](#what-you-can-ask) · [Tools](#tools) · [Website](https://createwithaihub.com) · [Suggest a tool](https://createwithaihub.com/submit)

</div>

---

## Why

There are thousands of MCP servers, agent skills and AI tools, and new ones every day. Finding the right ones for a
project means hours of searching, comparing READMEs and copying setup snippets.

[CreateWithAI Hub](https://createwithaihub.com) is a hand-checked directory of AI tools, MCP servers, skills, coding
agents, templates, models and APIs, each one linked to its official source. This MCP server puts that directory inside
Claude Code, Claude Desktop, Cursor, VS Code, Codex, Windsurf and Gemini CLI, so your assistant can **plan your stack,
compare options and install the MCP servers you pick**.

- 🧭 **Plans the whole stack.** Describe the project; get the options for each step (coding agent, database and auth, payments, testing, design, docs…), ranked for the app you work in.
- ✅ **Checked, not scraped.** Every listing is reviewed by a person and links to its official site, docs and repo.
- ⚡ **One-step setup.** Ready-made install config for 7 clients, so the server you pick is running in seconds.
- 🔒 **Read-only, free, no account.** No API key, no sign-up, nothing written anywhere.

## Install

### Claude Code plugin (recommended)

Adds the MCP server **plus** a skill that tells Claude when to use it, and two slash commands.

```text
/plugin marketplace add CreateWithAIHubAcc/createwithaihub-mcp
/plugin install createwithaihub@createwithaihub
```

Then try `/createwithaihub:plan a SaaS with logins and Stripe subscriptions`.

<details>
<summary><b>Claude Code (MCP server only)</b></summary>

```bash
claude mcp add --transport http createwithaihub https://createwithaihub.com/mcp
```
</details>

<details>
<summary><b>Claude Desktop / claude.ai</b></summary>

Settings → Connectors → **Add custom connector**

```text
Name: createwithaihub
URL:  https://createwithaihub.com/mcp
```

Then enable the connector in a chat.
</details>

<details>
<summary><b>Cursor</b></summary>

`~/.cursor/mcp.json` (every project) or `.cursor/mcp.json` (one project):

```json
{
  "mcpServers": {
    "createwithaihub": {
      "url": "https://createwithaihub.com/mcp"
    }
  }
}
```
</details>

<details>
<summary><b>VS Code</b></summary>

`.vscode/mcp.json`:

```json
{
  "servers": {
    "createwithaihub": {
      "type": "http",
      "url": "https://createwithaihub.com/mcp"
    }
  }
}
```

Start the server from the MCP view or the file's Start button.
</details>

<details>
<summary><b>Codex</b></summary>

`~/.codex/config.toml`:

```toml
[mcp_servers.createwithaihub]
url = "https://createwithaihub.com/mcp"
```
</details>

<details>
<summary><b>Windsurf</b></summary>

`~/.codeium/windsurf/mcp_config.json`:

```json
{
  "mcpServers": {
    "createwithaihub": {
      "serverUrl": "https://createwithaihub.com/mcp"
    }
  }
}
```
</details>

<details>
<summary><b>Gemini CLI</b></summary>

`~/.gemini/settings.json`:

```json
{
  "mcpServers": {
    "createwithaihub": {
      "httpUrl": "https://createwithaihub.com/mcp"
    }
  }
}
```
</details>

<details>
<summary><b>Any other MCP client</b></summary>

Streamable HTTP endpoint: `https://createwithaihub.com/mcp`. No headers or auth needed.
</details>

## What you can ask

Just talk to your assistant normally:

> I want to build a CRM for my small sales team. What should I use?

> Find me an MCP server for browser testing and set it up.

> What's a good open-source vector database for RAG? Compare the top three.

> I'm making a landing page with a waitlist. Plan the stack for Cursor.

> Which agent skills help with UI design?

With the Claude Code plugin you also get:

| Command | What it does |
|---|---|
| `/createwithaihub:plan <idea>` | Plans the stack for a project, step by step, then offers to install the MCP servers you pick |
| `/createwithaihub:find <keywords>` | Searches the directory for one building block |

### Example

`/createwithaihub:plan a SaaS app with user accounts and Stripe subscriptions` returns something like:

```text
1. Build it with an AI coding agent
   Claude Code GitHub Actions · Cursor · Emergent
2. Database, auth and backend
   Supabase · Convex · Firebase
3. Get paid: payments and billing
   Stripe MCP · Polar · Paddle MCP Server
4. Browser testing
   Playwright MCP · Chrome DevTools MCP

Want me to install Stripe MCP? → claude mcp add --transport http stripe https://mcp.stripe.com
```

Each suggestion comes with what it does, its pricing, which apps it works with and links to its official pages.

## Tools

| Tool | What it does |
|---|---|
| `plan_project` | The resources for a whole project, grouped by the job each one does (coding agent, data, payments, testing…) |
| `search_resources` | Search by keyword, with filters for category, use case, platform and pricing |
| `get_resource` | Full details for one listing: features, limitations, setup for each client, official links |
| `get_setup` | Install config for an MCP server in Claude Code, Claude Desktop, Cursor, VS Code, Codex, Windsurf or Gemini CLI |
| `list_categories` | Categories and subcategories with counts |
| `list_platforms` | The agents and apps you can filter by |
| `list_collections` / `get_collection` | Editor-curated collections, e.g. "A starter kit for Claude Code" |

All tools are read-only.

## What's in the directory

AI coding agents · MCP servers · agent skills · no-code builders · frameworks and SDKs · model APIs and inference ·
vector databases · evals and observability · automation · payments and billing · creative AI · templates and starter
kits · open-source libraries · free AI tools.

Browse it at **[createwithaihub.com](https://createwithaihub.com)**.

## Privacy

The server is read-only and needs no account or API key. It doesn't see your code or files: only the search terms
your assistant sends it. See the [privacy policy](https://createwithaihub.com/privacy).

Payment never changes search results or their order. Featured and sponsored listings are always labelled
([listing guidelines](https://createwithaihub.com/guidelines)).

## Contributing

- **Know a tool, MCP server or skill that should be listed?** [Suggest it](https://createwithaihub.com/submit) or [open an issue](https://github.com/CreateWithAIHubAcc/createwithaihub-mcp/issues/new?template=suggest-a-tool.yml).
- **Found a wrong detail or a broken link?** [Report it](https://github.com/CreateWithAIHubAcc/createwithaihub-mcp/issues/new?template=bug-report.yml).
- **Want the skill or commands to work better?** Pull requests are welcome; see [CONTRIBUTING.md](CONTRIBUTING.md).

## Support the project

If this saves you time, **[give it a ⭐](https://github.com/CreateWithAIHubAcc/createwithaihub-mcp)**. It helps other builders find it.

[Website](https://createwithaihub.com) · [YouTube](https://www.youtube.com/@createwithaiyt) · [Contact](https://createwithaihub.com/contact)

## License

[MIT](LICENSE) © CreateWithAI
