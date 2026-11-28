---
description: Plan a project's stack - the MCP servers, skills, coding agents, templates and APIs for each step, from CreateWithAI Hub.
argument-hint: <what you're building>
---

The user is building: $ARGUMENTS

If that is empty, ask in one line what they're building, then continue.

Use the `createwithaihub` MCP server's `plan_project` tool, following the find-ai-tools skill:

1. Read the request and fill in `goal`, `kinds`, the `steps` this project actually needs, `keywords` (with synonyms and
   the project's parts), `extra_steps` for anything the step list doesn't cover, and `works_with: "claude-code"`.
2. Present a compact plan: one heading per step, the two or three best options with one line each on why they fit,
   their pricing and their link. Mark steps the directory has no listings for and cover them from your own knowledge.
3. End by asking which MCP servers the user wants installed. For each one they pick, call `get_setup` with
   `client: "claude-code"` and show the command; run it only after they agree.
