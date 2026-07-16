---
name: norbelys-api
description: Call the Norbelys platform API or MCP server — people, segments, campaigns, senders, analytics. Use when scripting imports, launches, or reading tenant data.
---

# Norbelys API

## Endpoints

- REST: `https://api.norbelys.com/v1/…`
- OpenAPI: `https://api.norbelys.com/openapi.json`
- MCP: `https://mcp.norbelys.com/mcp` (Streamable HTTP, ~82 tools)
- Docs: `https://docs.norbelys.com/`

## Auth

`Authorization: Bearer <token>` where the token is either:

- Org-scoped API key `ak_…` (headless), or
- Clerk OAuth access token (interactive MCP clients)

Discover OAuth via `https://mcp.norbelys.com/.well-known/oauth-protected-resource`.

## Conventions

- Every call is scoped to one workspace (Clerk organization).
- IDs use prefixed cuid2 (`con_` person, `prg_` program, etc.).
- Pagination: `limit` + `cursor` on list endpoints.
- Prefer reply-rate and human-verified metrics over raw opens.

## First calls

```bash
curl https://api.norbelys.com/v1/people?limit=5 \
  -H "Authorization: Bearer ak_XXXX" \
  -A "my-agent/1.0"
```

MCP: connect to `https://mcp.norbelys.com/mcp`, authenticate with Clerk OAuth or `ak_…`, then invoke tools like `people_list`, `programs_create`.
