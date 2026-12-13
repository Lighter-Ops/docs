# Website widget and mobile SDKs

**Website:** paste the snippet from the agent's **Channels** tab before `</body>`:

```html
<script src="https://<environment>.<domain>/widget.js" data-agent-key="pk_..." defer></script>
```

It supports live updates, file uploads, and voice calls when the agent has a voice.

**Apps:** use the chat SDKs at [github.com/Lighter-Ops/sdks](https://github.com/Lighter-Ops/sdks):
TypeScript (React Native, Expo, web), Swift (iOS) and Kotlin (Android). They use the agent's public key
(`pk_...`), which only allows chatting with that agent, so it's safe to ship in an app. Never put an API key
(`lo_sk_...`) in an app or a web page.

## AI disclosure

Your customers must know when they're talking to an AI (EU AI Act, Art. 50, and the Lighter Ops terms).

- **Widget:** always shows the agent's notice above the conversation, for example "You're chatting with an AI assistant."
- **Voice and phone calls:** start with the spoken notice, then the agent's greeting.
- **Email:** AI-written replies end with a one-line notice. Replies written by your team don't.

The default notices follow the agent's language. English, German, French, Spanish, Italian, Dutch, Portuguese, Polish and
Turkish are built in. You can reword each notice in the agent's **Settings**, but you can't remove it. Every disclosure is
logged in the interaction timeline.

**In your own app:** show the notice before or above the chat. The text is in `ai_notice` from
`GET /api/v1/public/agent` and in the response to `POST /api/v1/public/conversations`.

