# Verified identity

Use this when your customers are logged in to your site or app and you want the AI agent to know who they are,
in a way nobody can fake. Without it, anything the widget sends about the customer (`data-customer-id`,
`data-customer-email`) comes from the browser. Anyone could change it.

How it works:

1. You create a key pair and paste the **public** key in Lighter Ops. The private key stays on your server.
2. When a logged-in user opens a page, your backend signs a short-lived token (a JWT) about that user.
3. The widget or SDK sends the token. Lighter Ops checks it and marks the conversation **verified**.

If a token is invalid or expired, it's ignored and the chat stays anonymous. Lighter Ops never stores or logs tokens.

## 1. Add your public key

Create a key pair. RS256 (RSA, 2048 bits or more) or ES256 (EC P-256):

```bash
# RS256
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out identity-private.pem
openssl pkey -in identity-private.pem -pubout -out identity-public.pem

# or ES256
openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out identity-private.pem
openssl pkey -in identity-private.pem -pubout -out identity-public.pem
```

In the web app, go to **Developers → Verified identity** and paste the contents of `identity-public.pem`.
Never paste the private key. You can add up to 10 keys: to rotate, add the new key, switch your backend to it, then
delete the old one. If you give each key a `kid`, put the same `kid` in the token header.

The same page shows the **audience** your tokens must carry: your environment's address, for example
`https://acme.lighterops.com`.

## 2. Sign a token on your server

| Claim | Required | What it is |
|---|---|---|
| `sub` | yes | Your ID for the user. It becomes the conversation's customer ID. |
| `aud` | yes | Your environment's address, exactly as shown under Developers. |
| `exp` | yes | Expiry. At most 24 hours ahead; 10 to 60 minutes is a good choice. |
| `email` | no | The customer's email. |
| `name` | no | Shown in the inbox. |
| `phone` | no | The customer's phone number. |
| `iss` | only if you set an issuer | Must match the issuer you set under Developers. |

You can change which claims fill the customer ID, email, name and phone, and pick extra claims (for example `plan`
or `account_id`) to pass to your actions and workflows. Standard claims (`exp`, `aud` and so on) can't be extra claims.

Node.js ([jsonwebtoken](https://www.npmjs.com/package/jsonwebtoken)):

```js
const token = jwt.sign(
  { sub: user.id, email: user.email, name: user.name },
  process.env.LIGHTER_OPS_IDENTITY_KEY,          // the private key (PEM)
  { algorithm: "RS256", audience: "https://acme.lighterops.com", expiresIn: "10m" }
);
```

Python ([PyJWT](https://pyjwt.readthedocs.io/)):

```python
import jwt, time

token = jwt.encode(
    {"sub": user.id, "email": user.email, "name": user.name,
     "aud": "https://acme.lighterops.com", "exp": int(time.time()) + 600},
    private_key_pem, algorithm="RS256")
```

Use **Test a token** under Developers to see what a conversation would get from a token, or why it's rejected.

## 3. Pass it to the widget or SDK

When the page is rendered for a logged-in user:

```html
<script src="https://acme.lighterops.com/widget.js" data-agent-key="pk_..." data-user-token="TOKEN" defer></script>
```

Or after the user logs in, without reloading:

```js
LighterOps.identify({ token });
```

If a conversation is already open, it becomes verified. If it was verified as a different user, the widget starts
a new conversation. When the user logs out, call:

```js
LighterOps.logout();
```

so the next person on the same browser doesn't see their conversation.

**Your own app or the SDKs:** send `user_token` when you start a conversation
(`POST /api/v1/public/conversations`). To verify an open conversation, send
`POST /api/v1/public/conversations/{id}/identity` with `{"user_token": "..."}` and the conversation token.
It answers `422` for an invalid token and `409` if the conversation is verified as another user (start a new one).

## What changes when a conversation is verified

- The customer ID, email, phone and name come from the token. Details the browser sends can't overwrite them.
- The inbox shows a **verified** badge.
- **Actions** get `conversation.identity_verified` and a `conversation.customer` object
  (`id`, `email`, `phone`, `name`, `verified`, `claims`).
- **Workflows** can use `{{customer.verified}}`, `{{customer.id}}`, `{{customer.name}}` and so on, for example a
  condition `customer.verified equals true` before looking up an order.

## Only trust verified identity

In an AI agent's **Settings**, turn on **Only trust verified identity** when your actions look up orders, accounts or
other private data by customer ID or email. The agent then ignores customer IDs and emails that don't come from a
verified token. It's off by default.
