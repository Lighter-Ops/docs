# MCP server for AI tools

Each environment has a remote [Model Context Protocol](https://modelcontextprotocol.io) server at
`https://<environment>.<domain>/mcp` (Streamable HTTP, stateless). AI tools can inspect, test, edit and
(with your OK) publish your agents.

## Connect

Create an API key under **Developers** with an MCP preset:
- **AI tool via MCP (read + test)**: read agents, test them, read interactions and usage.
- **AI agent builder via MCP (edits drafts)**: also edit the agent's draft.
- Add `agents.publish` only if the tool may publish (it still has to ask you first).

**Claude Code:**
```sh
claude mcp add --transport http lighterops https://<environment>.<domain>/mcp \
  --header "Authorization: Bearer $LO_KEY"
```

**Cursor, Claude Desktop and other clients (`mcp.json`):**
```json
{"mcpServers": {"lighterops": {"type": "http", "url": "https://<environment>.<domain>/mcp",
  "headers": {"Authorization": "Bearer lo_sk_..."}}}}
```

## Tools

A key only sees the tools its scopes allow.

| Scope | Tools |
|---|---|
| any key | `whoami` |
| `agents.view` | `list_agents`, `get_agent`, `get_workflow`, `get_catalog`, `validate_workflow`, `search_knowledge`, `list_voices`, `get_draft_status`, `list_versions` |
| `agents.manage` | `update_agent_settings`, `update_persona`, `set_guidelines`, `set_voice`, `create_intent`, `update_intent`, `delete_intent`, `create_workflow`, `update_workflow`, `delete_workflow`, `add_knowledge`, `delete_knowledge`, `create_action`, `delete_action`, `discard_draft` |
| `agents.publish` | `publish_agent`, `rollback_agent` |
| `inbox.reply` | `chat_with_agent`, `run_test_suite` |
| `inbox.view` | `list_interactions`, `get_interaction`, `get_conversation_messages` |
| `analytics.view` | `get_workspace_usage` |

Resources: `lighterops://docs/workflow-blocks`, `lighterops://agents/{id}`, `lighterops://agents/{id}/draft`,
`lighterops://agents/{id}/workflows/{workflow_id}`, `lighterops://interactions/{id}`.

## Safety

- Edit tools only change the **draft**. Customers see changes after a publish ([versions](agent-versions.md)).
- Deleting, discarding, publishing and rolling back need `confirm: true`, which the tool sets only after asking you.
- `chat_with_agent` and `run_test_suite` create **test** conversations: never routed to live agents, kept
  out of real usage. They do use LLM tokens. `run_test_suite` runs up to 20 cases per call.
- URLs for actions and workflow `api_call` blocks must be public (no localhost, private networks or cloud metadata).
- Every tool call is in **Developers → Audit log**, with arguments (secrets removed).

A typical session: "Look at our support agent's handovers this week, propose guideline changes, apply
them to the draft, run a test suite, and show me the results." Then you publish.
