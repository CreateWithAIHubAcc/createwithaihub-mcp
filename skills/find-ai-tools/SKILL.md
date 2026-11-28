---
name: find-ai-tools
description: Use when the user is starting or planning something they will build (an app, website, SaaS, agent, MCP server, automation, AI feature) or asks which AI tool, MCP server, skill, coding agent, template, model or API to use for a job. Finds options in the CreateWithAI Hub directory through the createwithaihub MCP server and sets up the ones the user picks.
---

# Find the AI tools for a project

The `createwithaihub` MCP server searches a hand-checked directory of AI tools, MCP servers, agent skills, coding
agents, templates, models and APIs. Every listing links to its official source. The server is read-only and free.

It matches words; it does not interpret requests. You understand what the user means, so translate their request
into the tool's inputs.

## When the user is building something

1. Call `plan_project` first.
   - `goal`: the project in one line ("a CRM for a small sales team").
   - `kinds`: every kind that applies (`web-app`, `website`, `ai-app`, `mcp`, `automation`, `media`, `data`, `local`).
   - `steps`: only the steps this project needs, in order (for example `agent`, `data`, `payments`, `testing`).
     Leave it out to use the defaults for the kinds.
   - `keywords`: real search terms with synonyms and the parts the project is made of
     (for a CRM: "crm", "customer database", "sales pipeline", "contacts", "email").
   - `extra_steps`: anything the step list doesn't cover (maps, SMS, …) with your own title and keywords.
   - `works_with`: `claude-code` when the user is in Claude Code, so compatible tools rank first.
2. Show the user a short shortlist per step: name, one line on why it fits, pricing, link. Don't dump everything.
3. When the answer lists a step with no listings, cover it from your own knowledge and say so.
4. When the user picks an MCP server, call `get_setup` with its slug and `client: "claude-code"`, show the command,
   and run it only if the user agrees.

## When the user needs one building block

Call `search_resources` with short keywords ("browser testing", "vector database", "email API"), not the whole
request. Set `match: "any"` to search several synonyms at once. Use `get_resource` for full details on one listing.

## Good to know

- `list_categories`, `list_platforms` and `list_collections` / `get_collection` help when the user wants to browse.
- Paid placements never change search results or their order; listings marked Featured or Sponsored are labelled.
- Prefer the official links in each result when exact details (pricing, limits) matter, and say when you're unsure.
