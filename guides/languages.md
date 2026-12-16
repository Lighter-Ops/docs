# Languages

By default an AI agent follows the language set in its persona and answers in the customer's language when they write in
another one. With **Languages** you decide which languages an agent serves, and the whole conversation follows the
customer's language: the AI notice, the greeting, the handover message, the widget's own text and the AI's replies.

It's off by default. Nothing changes until you turn it on.

## Turn it on

In an AI agent's **Settings**, under **Languages**, tick the languages the agent serves. These are available:
English, German, French, Spanish, Italian, Dutch, Portuguese, Polish and Turkish. Then choose:

- **Default language.** The agent's own greeting, handover message and AI notice are in this language.
- **Other languages.** What happens when a customer writes in a language that isn't ticked:
  - *Reply in the default language and list the available ones* (default): the agent answers in the default language,
    says briefly which languages it can help in, and invites the customer to continue in one of them.
  - *Answer in the customer's language anyway*: the agent does its best in that language.
- **Greeting and handover message** for each other language. If you leave one empty, the default language's text is used.

## How the language is chosen

1. When a chat starts, the widget sends the visitor's **browser language**. If the agent serves it, that's the language.
   Otherwise it's the default language. You can force one with `data-language="de"` on the widget script.
2. During the chat, the agent follows the customer. When they write in another language the agent serves, it switches,
   and the notice and the widget text switch with it.

## The AI notice

Customers are always told they're talking to an AI, in their language. The nine languages above have a built-in
notice. If you reworded the notice in the agent's settings, your wording is used for the default language (it's written
in that language); other languages use the built-in translation. You can't switch the notice off.

## Voice and phone

Calls stay in one language, the voice language you set in the agent's **Voice** settings.

## Your own app (API and SDKs)

- `GET /api/v1/public/agent` lists `languages`, the `default_language`, and the `greetings` and `ai_notices` for each language code.
- `POST /api/v1/public/conversations` accepts `language` (a tag such as `de` or `de-DE`, for example the phone's language).
  The response has the conversation's `language` and the `ai_notice` in it.
- `GET /api/v1/public/conversations/{id}/messages` includes the current `language` and `ai_notice`, because the agent may
  have switched. The live event stream sends a `language` event when it does.
- The SDKs take `language` in `start`. They don't translate your app's own screens. Show the notice you get back.

The conversation's language is also in the inbox (a small language tag), in webhooks and the API as `language`, and in
data exports.

## Checking the translations

The built-in notices and widget texts are short standard phrases. Have a native speaker check the ones you rely on.
