# Koda Harness Marketplace

Premade agents and Model Context Protocol (MCP) servers for [Koda Harness](https://github.com/netgoat-xyz/frontend).

The app reads `marketplace.json` from this repository and installs an item by fetching the manifest at its `path`. Agents become workspace agents; MCP servers become entries in the workspace MCP registry.

## Layout

```
marketplace.json          the index the app fetches
agents/<id>.json          one full agent manifest per file
mcp/<id>.json             one full MCP server manifest per file
schemas/                  JSON Schema for both manifest types
```

## Agent shape

See `schemas/agent.schema.json`. The important fields are `name`, `role`, `systemPrompt`, `greeting`, `tags`, and `recommendedMcps`. The installer creates the agent with the system prompt, temperature, reasoning effort, tool setting, and tags.

## MCP server shape

See `schemas/mcp.schema.json`. A manifest is either:

- `transport: "stdio"` with `command`, `args`, and `env`, or
- `transport: "http"` with `url` and optional `headers`.

Values in `command`, `args`, `env`, `url`, and `headers` can use `{{KEY}}` placeholders. The app substitutes the values collected from `fields` before it saves the server. Mark a field `secret: true` when it should be entered as a password.

Use `bunx` for npm packages and `uvx` for Python packages. OAuth-only remote servers use `bunx mcp-remote <url>`, which opens the provider's browser flow on first connect.

## Adding an item

1. Add `agents/<id>.json` or `mcp/<id>.json` following the schema.
2. Add a summary entry to `marketplace.json` with the same `id` and `path`.
3. Open a pull request. Keep descriptions specific and do not include real secrets.

## Notes

- OAuth servers need the user to complete the provider sign-in on first connect.
- Token servers need a key with the narrowest scopes that make the tools work.
- The marketplace never stores a secret in this repository. Keys are collected at install time and saved by the local Koda server.

## Categories and icons

MCP manifests carry a `category` (for example `Engineering`, `Design`, or `Productivity`) and an optional `icon` slug. The app groups the catalog by category and renders the matching brand mark. Icons use [Simple Icons](https://simpleicons.org) slugs where one exists; brands without a public mark fall back to a category icon or monogram.

When you add a server, keep the category specific enough to be useful in a filter and reuse an existing icon slug rather than inventing a new one.
