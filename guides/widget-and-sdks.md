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
