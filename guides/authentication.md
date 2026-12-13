# Authentication, scopes and limits

Send `Authorization: Bearer lo_sk_...` on every request. Keys are created under **Developers** in your
environment and only work there.

API keys are for servers, so two-factor authentication doesn't apply to them: it protects people signing in to the
web app. Even when your environment requires 2FA for everyone, keys keep working; keep them as secret as passwords.

- **Scopes.** A key has a set of permissions (scopes) and gets `403` for anything else. Main scopes:

  | Scope | Allows |
  |---|---|
  | `agents.view` | Read agents, intents, workflows, knowledge, versions |
  | `agents.manage` | Edit agents, knowledge and actions (through MCP: the draft only) |
  | `agents.publish` | Publish an agent's draft, restore earlier versions |
  | `inbox.view` | Read conversations and interactions |
  | `inbox.reply` | Send messages: the chat API, replying as a live agent |
  | `analytics.view` | Usage and spend |
  | `settings.manage` | Environment settings, API keys, the audit log |

  The full list is in your environment under **Team & roles**.
- **Expiry and revocation.** Keys can expire; revoke a key on the Developers page and it stops working at once.
- **Rate limit.** 600 requests per minute per key by default. Over the limit: `429` with `Retry-After`.
- **Audit log.** Every change made with a key (and in the web app) is recorded under **Developers → Audit log**.

Errors are JSON: `{"detail": "..."}` with the usual status codes (`401` bad key, `403` missing scope,
`404` not found, `409` conflict, `422` invalid input).
