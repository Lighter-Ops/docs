# Chat API and testing agents

`POST /api/v1/agents/{agent_id}/chat` sends a customer message and waits (up to `wait_seconds`, max 60) for
the agent's full reply. It runs the real agent: persona, guidelines, intents, workflows, actions, knowledge
and LLM failover. Scope: `inbox.reply`.

```json
{
  "message": "I want to return my shoes",
  "conversation_id": null,
  "customer_email": "jane@example.com",
  "metadata": {"order": "1234"},
  "wait_seconds": 30,
  "test": true
}
```

Response:

```json
{
  "conversation_id": "cv_...", "message_id": 812, "status": "ai",
  "intent": "return_item", "workflow_active": true, "is_test": true,
  "ai_notice": "You're chatting with an AI assistant.",
  "replies": [{"id": 813, "role": "ai", "text": "Sure! What's your order number?"}],
  "complete": true, "note": null
}
```

- Continue the conversation by sending `conversation_id`.
- `status`: `ai` (the agent is handling it), `human` (handed over to a live agent), `closed`.
- `ai_notice`: show this to your users so they know they're talking to an AI (see the widget guide, "AI disclosure").
- `complete: false` means the reply isn't ready (or a live agent owns the conversation). Poll
  `GET /api/v1/conversations/{conversation_id}/messages?after={message_id}`.
- **`test: true`**: the conversation is never routed to live agents, doesn't appear in the inbox, and is
  counted apart from real usage and spend (it still uses LLM tokens). Use it for evals and CI.

To test unpublished changes, chat with the agent's draft: see [versions](agent-versions.md), or use
`chat_with_agent` / `run_test_suite` with `version: "draft"` over [MCP](mcp.md).
