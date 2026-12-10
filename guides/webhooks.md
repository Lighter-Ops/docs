# Webhooks

Create webhooks under **Automations** (scope `automations.manage`): a URL and the events to send.
Each delivery is a `POST` with a JSON body:

```json
{"event": "conversation.handover", "environment_id": "env_...", "created_at": "2026-12-10T10:00:00+00:00",
 "data": {"conversation_id": "cv_...", "reason": "customer asked for a person", "source": "ai",
          "channel": "web", "customer_email": "jane@example.com"}}
```

Events: `conversation.created`, `message.created`, `conversation.handover`, `conversation.closed`,
`conversation.tagged`, `ticket.created`, `llm.failover` (or `*` for all).

Headers: `X-LighterOps-Event` and `X-LighterOps-Signature`, the hex HMAC-SHA256 of the raw body with the
webhook's secret. Verify it before trusting the payload:

```python
import hashlib, hmac
ok = hmac.compare_digest(hmac.new(secret.encode(), raw_body, hashlib.sha256).hexdigest(), signature_header)
```
```js
import { createHmac, timingSafeEqual } from "node:crypto";
const expected = createHmac("sha256", secret).update(rawBody).digest("hex");
const ok = timingSafeEqual(Buffer.from(expected), Buffer.from(signatureHeader));
```

Respond with `2xx` within 10 seconds. Network errors and `5xx` responses are retried twice (after 5 s and 30 s). Deliveries are listed under
Automations.

**Actions** (tools your agent calls) are signed the same way, with the action's own secret.
