# Getting started

1. **Create an API key.** In your environment, open **Developers → API keys → New key**. Pick a preset or
   the scopes you need (a key can't have more permissions than you). The key (`lo_sk_...`) is shown once.
2. **Set two variables:**
   ```sh
   export LO_URL="https://<environment>.<domain>"
   export LO_KEY="lo_sk_..."
   ```
3. **List your agents:**
   ```sh
   curl "$LO_URL/api/v1/agents" -H "Authorization: Bearer $LO_KEY"
   ```
4. **Talk to an agent** and get its reply in the same call (needs scope `inbox.reply`):
   ```sh
   curl -X POST "$LO_URL/api/v1/agents/AGENT_ID/chat" \
     -H "Authorization: Bearer $LO_KEY" -H "Content-Type: application/json" \
     -d '{"message": "Where is my order?", "customer_email": "jane@example.com", "test": true}'
   ```
   `"test": true` marks it as a test conversation, kept apart from real usage. See [Chat API](chat-api.md).

Next: [authentication and scopes](authentication.md), the [API reference](../reference.html), or connect an
AI tool over [MCP](mcp.md).
