# Lyrics Translate

<p align="center">
  <img src="assets/logo.png" alt="Lyrics Translate logo" width="420">
</p>

A [Spicetify](https://spicetify.app) extension that shows translations directly below Spotify's lyrics.

[Türkçe README](README.tr.md)

> **Status: experimental.** This project is a work in progress and is not stable yet. Lyrics come from Spotify's internal endpoints, Google Translate uses an unofficial endpoint, and AI translation depends on your own server and provider keys. An update to any of them can break things at any time, so expect bugs and rough edges. Please report problems in the issues tab.

## Features

- Translations appear under each lyric line.
- Choose a translation provider:
  - **Google Translate**: default, no API key needed (unofficial, see below).
  - **DeepL**: your API key plus a small local proxy included in this repository.
  - **AI translation**: your own `llm-proxy.mjs` server, with Gemini 3.8 Flash, Gemini 3.5 Flash, Qwen on Groq, or GPT-OSS 120B; pick a model or let the server decide.
- Choose the target and source language. The language list is in English, and language codes are converted automatically for each provider.
- A translation button (globe icon) appears next to Spotify's lyrics button in the playback bar:
  - Left-click: show or hide the translation.
  - Right-click: open the settings.
- If the selected provider fails (missing key, proxy not running, AI server unreachable, error, or quota used up), the extension uses Google for that request and shows why.
- Translations are cached per track, so the same song is not translated twice.
- If Google rate-limits requests, the extension pauses Google requests for a growing period instead of retrying constantly. When an AI server is set up, it translates in the meantime.

## Requirements

- Spicetify, installed and working with Spotify.
- Node.js 18 or newer, for DeepL or the AI server. Google Translate runs without it.

## Installation

1. Copy `lyrics-translate.js` into your Spicetify extensions folder:
   - Windows: `%appdata%\spicetify\Extensions\`
   - Linux/macOS: `~/.config/spicetify/Extensions/`
2. In a terminal, run:

   ```sh
   spicetify config extensions lyrics-translate.js
   spicetify apply
   ```

3. Restart Spotify.

## Providers at a glance

| Provider | Key needed | Setup | Free tier |
| --- | --- | --- | --- |
| Google Translate | No | None | Unofficial endpoint, may be rate-limited or blocked |
| DeepL | Yes (DeepL API key) | Local proxy (Node.js) | 500,000 characters per month |
| AI translation | Yes (Gemini and/or Groq key) | Self-hosted `llm-proxy.mjs` (Node.js) | Free tiers at Google AI Studio and Groq |

## Google Translate (default, no key)

The extension uses the same unofficial endpoint as Google's translate web widget (`translate.googleapis.com`). Keep these points in mind:

- It needs no key and no setup. It is also the fallback for every other provider.
- It is **not an official API**. Google does not support it for third-party use, does not promise it will keep working, and can change or block it at any time.
- Google rate-limits heavy use (HTTP 429). The extension reduces requests by sending a whole song (up to 120 lines or 5,000 characters) in one request, by splitting a batch in half instead of retrying line by line when Google merges lines, and by caching results. If you play many songs in a short time, Google may still block your connection for a while.
- When Google blocks a request, the browser shows **"Failed to fetch"**. A blocked response does not include the header a browser needs to read its status code, so the browser only reports a generic network failure.
- The extension then pauses Google requests: 2 minutes after the first block, then 4, 8, 16, and at most 30 minutes. Automatic retries stop during that time, and the error message shows how long is left. The wait is stored in Spotify's local storage, so **restarting Spotify does not clear it**. Clicking the button does not bypass it either.
- If you also enter an AI server address in the settings, the AI server translates while Google is blocked, even when Google Translate is the selected provider.
- For reliable translations, use DeepL or the AI server with your own key. The extension still falls back to Google if they fail.

## DeepL (API key + local proxy)

Browsers do not allow web pages to call the DeepL API directly (CORS policy). So the extension sends its requests to a small local proxy, `deepl-proxy.mjs`, running on your computer. The proxy adds your key and forwards the request to DeepL. It only forwards the two DeepL endpoints the extension uses, and it does not store or log your key.

1. **Create a DeepL API account** at https://www.deepl.com/pro-api. The free plan is enough to start and includes 500,000 characters per month.
   Use a key from your DeepL **API** account. Keys shown in a DeepL Pro (consumer) account are not the ones the API accepts.
2. **Copy your key** from https://www.deepl.com/your-account/keys (the "API Keys" tab).
   - Free-plan keys end with `:fx`. The proxy sends those to `api-free.deepl.com` automatically.
   - Paid keys are sent to `api.deepl.com` automatically.
3. **Install Node.js 18 or newer** from https://nodejs.org. Check it with `node --version`.
4. **Start the proxy.** Open a terminal in the folder that contains `deepl-proxy.mjs` and run:

   ```sh
   node deepl-proxy.mjs
   ```

   You should see `DeepL proxy is running: http://127.0.0.1:8787`. Keep this window open while you want DeepL translations. Press Ctrl+C to stop it. You can also run it from any folder with `node "C:\path\to\deepl-proxy.mjs"`.

5. **Configure the extension.** Right-click the globe button, set **Translation provider** to **DeepL**, paste your key into **DeepL API key**, and click **Save**. The default proxy address is `http://127.0.0.1:8787`. Change it only if you started the proxy on another port (the proxy reads the `PORT` environment variable).
6. Open a song with lyrics and left-click the translation button.

When DeepL is not available, the extension uses Google for that request and shows the reason:

- **"Could not reach the DeepL proxy"**: the proxy is not running, or it is on a different port.
- **"DeepL error: …"**: DeepL rejected the request. Usually the key is wrong or the monthly quota is used up. Check your usage in your DeepL account.

## AI translation (own server)

The AI provider sends the whole song to `llm-proxy.mjs`, a dependency-free Node.js server. The model first writes a short note on what the whole song means (speaker, story, mood, hidden meanings), then translates the whole song as one connected text, ignoring the line breaks, and finally splits that text onto the original lines, so sentences that run over several lines keep a natural word order (set `WHOLE_SONG=0` to skip the note and the full text). The server tries its models in order and returns the first complete answer. If the server or every model fails, the extension falls back to Google.

The server is set up for four models, tried in this order:

- **Gemini 3.8 Flash**: `gemini-3.8-flash`, through a Google AI Studio key.
- **Gemini 3.5 Flash**: `gemini-3.5-flash`, same key. Takes over when the 3.8 Flash free quota runs out, because each model has its own quota.
- **Qwen**: `qwen/qwen3.8-27b`, through a Groq key.
- **GPT-OSS**: `openai/gpt-oss-120b`, through a Groq key.

**Genius background (optional):** create a free API client at https://genius.com/api-clients, click **Generate Access Token**, and set it as `GENIUS_ACCESS_TOKEN`. The server then looks each song up on Genius (title and first artist) and gives the model the song description and the 15 best-rated community annotations, each tied to the line numbers it explains, so slang, references and double meanings are translated correctly. These notes are only context: they are never translated or shown. Lookups are cached for a day, and if Genius has no match or does not answer within 3 s, the song is translated without them. Genius allows non-commercial use only.

`MODEL_ORDER` controls the order and defaults to `gemini,gemini35,lite,gemma,gptoss,groq` (`lite` is Gemini 3.5 Flash-Lite, which has a much larger free daily limit). A model that is overloaded or too slow is skipped for 2 minutes, so the next songs go straight to one that answers. A model whose free daily limit is used up is skipped until the limit resets at midnight Pacific time.

### Get the API keys

- Create a Gemini key at https://aistudio.google.com/apikey.
- Create a Groq key at https://console.groq.com/keys.

You need at least one key. A key turns on every model that uses it: `GEMINI_API_KEY` turns on both Gemini models and Gemma, and `GROQ_API_KEY` turns on Qwen and GPT-OSS.

### Run the server locally

1. Open a terminal in the folder that contains `llm-proxy.mjs`.
2. Set the keys you have for your shell and start the server:

   ```powershell
   $env:GEMINI_API_KEY="your_gemini_key_here"
   $env:GROQ_API_KEY="your_groq_key_here"
   node llm-proxy.mjs
   ```

   On Linux or macOS, use `export NAME=value` for the same variables.
3. Confirm the startup line: `LLM proxy is running: http://127.0.0.1:8788`. The next line lists the models that are set up.
4. Right-click the globe button, select **AI translation**, enter `http://127.0.0.1:8788` as the server address, and click **Save**.

### Deploy the server

Render runs the same file without changes. Create a web service, set the start command to `node llm-proxy.mjs`, add the keys, and set `ACCESS_TOKEN` before you make the service public. Render sets `PORT`, so the server listens on `0.0.0.0` and accepts requests from the extension.

- `GET /health` returns `{"ok":true,"models":["gemini","gemini35","groq","gptoss"]}` when both keys are set. An empty list means no key is set.
- The free Render plan sleeps after 15 minutes without requests. The extension sends a health request when a song changes, at most once every 5 minutes, so the server stays awake while music plays. The first request after a sleep can take about a minute.
- Set `ACCESS_TOKEN` on the server and paste the same value into **AI access token** in the extension. Without a token, anyone who knows the address can spend your quota.
- `ALLOWED_ORIGIN` controls CORS. The default `*` works for every Spotify origin; set a specific origin if you want to restrict it.

### Request limits

| Limit | Value |
| --- | --- |
| Lines per request | 400 |
| Characters per line | 500 |
| Total characters | 20,000 |
| Requests per IP address | 40 per 10 minutes |
| Request timeout | 40s total, 20s per model |

The server rejects a request outside these limits. After a provider rate limit (HTTP 429), that model is paused for 60s (one hour when the error names a daily quota) and the next model is tried. Missing or empty lines count as a failed answer, so the server rejects the whole reply and moves on. `IP_MAX_REQUESTS`, `GROQ_MAX_TOKENS`, and the model ID variables change the defaults. The comments at the top of `llm-proxy.mjs` list every variable.

### Choose a model

The **AI model** setting has five values:

- **Auto** uses the server order.
- **Gemini 3.8 Flash**, **Gemini 3.5 Flash**, **Qwen (Groq)**, and **GPT-OSS (Groq)** start with that model and fall back to the rest.

Changing the model does not replace saved translations. Use **Re-translate this song** to refresh the current song.

## Security

- API keys are stored in Spotify's local storage through Spicetify. They are never written to files in this repository, so do not add a key to the repository.
- The DeepL proxy listens only on `127.0.0.1`.
- The AI server listens on `127.0.0.1` when you run it locally. Set `ACCESS_TOKEN` before you expose it on the internet; without it, anyone who knows the address can use your provider keys.
- Translated text is sent to the provider you select, and to Google when a fallback happens. AI translation sends the lyrics to your server and then to Google (Gemini, Gemma) or Groq (Qwen, GPT-OSS).

## Known limitations

- Lyrics come from Spotify's internal, undocumented endpoint. It may stop working if Spotify changes it.
- Translated lines are matched to Spotify's page elements by their text. Interface changes can break this matching.
- The Google Translate endpoint is unofficial and can be rate-limited or blocked at any time.
- AI translation quality depends on the model and the song. The server rejects replies with missing or empty lines, but a model can still produce a weak translation. If every model fails, Google translates the song instead.
- The free Render plan puts the AI server to sleep after 15 minutes without requests. The extension keeps it awake while music plays, but the first song after a pause can wait about a minute.

## Troubleshooting

- **The translation button is missing:** run `spicetify apply` and restart Spotify.
- **No translation appears under the lyrics:** open the lyrics view and make sure translation is turned on.
- **"Failed to fetch" or "Google is not responding right now":** Google is rate-limiting your connection. Wait for the time shown in the message, or use another provider.
- **"Could not reach the DeepL proxy":** start `node deepl-proxy.mjs` and keep its window open.
- **"DeepL error":** check that the key is from the DeepL API account and that your monthly quota is not used up.
- **"Could not reach the AI server":** start `node llm-proxy.mjs`, check the server address, and confirm the access token matches `ACCESS_TOKEN`.
- **"AI server error":** open the server log. The message names the provider error, usually a wrong key or an exhausted quota. `GET /health` shows the models that are running.
- **AI translation falls back to Google:** the server returned no complete answer. Check the model order and the provider keys, or pick a single model in the settings.
- **The first AI translation takes about a minute:** the free Render instance was asleep. It wakes when the extension sends the health request.
- **After updating the extension:** run `spicetify apply` again and restart Spotify.
- **After a Spotify update breaks the extension:** run `spicetify restore backup apply`.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for notable changes.
