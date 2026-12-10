# Drafts, publishing and versions

Changes made by AI tools (MCP) go to an agent's **draft**. Customers keep getting the live agent until
someone publishes. Every publish is kept as a version you can restore.

| Call | Scope | What it does |
|---|---|---|
| `GET /api/v1/agents/{id}/draft` | `agents.view` | Draft status: changes vs live, who changed it, `conflict` |
| `POST /api/v1/agents/{id}/draft` | `agents.manage` | Create the draft; returns `draft_agent_id` |
| `POST /api/v1/agents/{id}/draft/publish` | `agents.publish` | `{"note": "...", "force": false}` makes the draft live |
| `POST /api/v1/agents/{id}/draft/discard` | `agents.manage` | Reset the draft to live |
| `GET /api/v1/agents/{id}/versions` | `agents.view` | Version history |
| `GET /api/v1/agents/{id}/versions/{n}` | `agents.view` | One version's full configuration and its differences from live |
| `POST /api/v1/agents/{id}/versions/{n}/restore` | `agents.publish` | Make version `n` live again (recorded as a new version) |

- **Editing a draft over REST:** use `draft_agent_id` with the normal agent, intent, workflow, knowledge and
  action endpoints. Chat with it the same way (`POST /api/v1/agents/{draft_agent_id}/chat` with `"test": true`).
- **Conflicts:** if the live agent was edited in the web app after the draft was made, publishing returns
  `409` unless you send `"force": true`, which replaces those edits. They're kept in the history first.
- Web app: agent → **Versions** shows the draft's changes, publishes, and restores.
