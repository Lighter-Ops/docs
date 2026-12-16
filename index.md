# Lighter Ops developer docs

Lighter Ops runs AI customer-support agents. Each company is an **environment** with its own URL,
`https://<environment>.<domain>`. Everything below is per environment.

**[API reference →](reference.html)** (OpenAPI 3.1: [openapi.json](openapi.json); import it into Postman or generate a client)

## Guides

- [Getting started](guides/getting-started.md): API keys, your first call, talking to an agent
- [Authentication, scopes and limits](guides/authentication.md)
- [Chat API and testing agents](guides/chat-api.md)
- [Drafts, publishing and versions](guides/agent-versions.md)
- [MCP server for AI tools](guides/mcp.md): Claude Code, Cursor, Claude Desktop, your own agents
- [Webhooks](guides/webhooks.md)
- [Website widget and mobile SDKs](guides/widget-and-sdks.md)
- [Verified identity](guides/verified-identity.md)
- [Languages](guides/languages.md)

Your own environment also serves an interactive reference at `https://<environment>.<domain>/api/v1/docs`.

SDKs: [github.com/Lighter-Ops/sdks](https://github.com/Lighter-Ops/sdks)
