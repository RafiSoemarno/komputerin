# Komputerin

A classroom demo of a support chatbot for a fictional custom-PC store. The page
posts a message to a SvelteKit server action, which sends it to Gemini with a
system prompt that keeps answers on computers and PC builds.

## Stack

- SvelteKit 2 / Svelte 5
- Tailwind CSS
- Google Gemini (`gemini-1.5-flash`) via `@google/generative-ai`

## Running it

```sh
npm install
echo 'API_KEY=your-gemini-api-key' > .env
npm run dev
```

`src/routes/+page.server.js` reads the key from `$env/static/private`, so it never
reaches the browser. Replies are rendered as Markdown with `marked`.

The demo keeps no conversation history: each message is a fresh chat with the
same system prompt.
