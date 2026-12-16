# Website widget and mobile SDKs

**Website:** paste the snippet from the agent's **Channels** tab before `</body>`:

```html
<script src="https://<environment>.<domain>/widget.js" data-agent-key="pk_..." defer></script>
```

It supports live updates, file uploads, and voice calls when the agent has a voice.

### Options

Add these attributes to the script tag:

| Attribute | What it does |
|---|---|
| `data-color` | Your brand colour as hex, for example `#e11d48`. Used for the button, your customers' messages and the send button. Text on it turns black or white automatically, whichever is easier to read. Default: near-black. |
| `data-title` | The name in the chat header. Default: the agent's name. |
| `data-icon` | The icon on the chat button. `mark` (default): the Lighter Ops mark, orange on the default colour and black or white on your `data-color`. `chat`: a plain speech bubble. Or the `https://` address of your own image (SVG or PNG, shown at 28 px as it is, so pick one that stands out on your colour). If your image can't be loaded, the speech bubble is shown. |
| `data-language` | Force the widget's language, for example `de`. Only when the agent serves several languages (see [Languages](languages.md)); by default the visitor's browser language is used. |
| `data-user-token` | A short-lived token your server signs for the logged-in customer. The conversation is marked verified. See [Verified identity](verified-identity.md). |
| `data-customer-id`, `data-customer-email` | Link the conversation to a signed-in customer, unverified: the browser sends them, so don't rely on them for private data. |

To preview a colour or icon before you change your site, open
`https://<environment>.<domain>/widget-demo.html?key=pk_...&color=%23e11d48&title=Help&icon=chat` (`%23` is `#`).

The widget runs in its own shadow DOM, so your site's CSS doesn't change how it looks, and its CSS doesn't affect your site.
On phones it opens full screen.

### JavaScript

```js
LighterOps.open();                                   // open the chat
LighterOps.close();
LighterOps.identify({ token });                      // verified identity, also during a conversation
LighterOps.identify({ customer_id: "c_123", customer_email: "jane@example.com" });  // unverified, before the first message
LighterOps.logout();                                 // the user signed out: forget the conversation
LighterOps.call();                                   // open and start a voice call (agents with a voice)
```

**Apps:** use the chat SDKs at [github.com/Lighter-Ops/sdks](https://github.com/Lighter-Ops/sdks):
TypeScript (React Native, Expo, web), Swift (iOS) and Kotlin (Android). They use the agent's public key
(`pk_...`), which only allows chatting with that agent, so it's safe to ship in an app. Never put an API key
(`lo_sk_...`) in an app or a web page.

## AI disclosure

Your customers must know when they're talking to an AI (EU AI Act, Art. 50, and the Lighter Ops terms).

- **Widget:** always shows the agent's notice above the conversation, for example "You're chatting with an AI assistant."
- **Voice and phone calls:** start with the spoken notice, then the agent's greeting.
- **Email:** AI-written replies end with a one-line notice. Replies written by your team don't.

The default notices follow the agent's language, or the customer's when the agent serves several (see [Languages](languages.md)). English, German, French, Spanish, Italian, Dutch, Portuguese, Polish and
Turkish are built in. You can reword each notice in the agent's **Settings**, but you can't remove it. Every disclosure is
logged in the interaction timeline.

**In your own app:** show the notice before or above the chat. The text is in `ai_notice` from
`GET /api/v1/public/agent` and in the response to `POST /api/v1/public/conversations`.

