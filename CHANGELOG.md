# Changelog

All notable changes to this project are documented in this file. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

This file starts with the changes that added AI translation. Earlier history is not recorded.

## [Unreleased]

### Removed

- Microsoft Translator and Google Cloud Translation providers, with their settings. Saved settings that pointed to them fall back to Google Translate.

### Added

- Optional Genius background for AI translation: with a free `GENIUS_ACCESS_TOKEN`, the server looks the song up on Genius and gives the model the song description and up to 25 community annotations, so slang, references and double meanings are understood. Lookups are cached for a day and any failure is ignored. `/health` reports whether it is on.
- Turkish README (`README.tr.md`).
- Gemini 3.5 Flash option in the AI model picker.
- AI translation provider backed by `llm-proxy.mjs`, with Gemini 3.8 Flash and Gemini 3.5 Flash (Google), Qwen 3.8 27B (Groq), and GPT-OSS 120B (Groq).
- Model picker with Auto, Gemini, Gemini 3.5, Qwen, and GPT-OSS options. Auto follows the server's `MODEL_ORDER`.
- Optional bearer token for the AI server, a per-address request limit, a `/health` endpoint, and automatic model fallback on failure or rate limit.
- Health pings on song changes while music plays, so a free Render instance stays awake.
- README setup guide for local and Render deployments, and this changelog.

### Changed

- AI translation now translates the whole song as one connected text, ignoring the line breaks the way a poem or story is translated, and only then splits that text onto the lines, reusing its wording. A sentence that runs over two lines (for example "dirtied by the fools / who adore you") no longer comes out in broken word order. Turkish gets extra guidance on its verb-last word order and relative clauses. Answers are somewhat longer, so translation takes a little more time.
- AI server: new `lite` model (Gemini 3.5 Flash-Lite, `LITE_MODEL`/`LITE_THINKING`) tried after the two Flash models, since their free tier allows only about 20 requests a day. A Google model whose daily limit is used up is skipped until midnight Pacific time instead of being retried on every song.
- AI server: Gemma (`gemma-4-31b-it`, same Gemini key, separate capacity) is now tried before GPT-OSS when Gemini is overloaded, and GPT-OSS thinks at `medium` instead of `low`, which made it translate too literally.
- AI server: a model that answers HTTP 503/500 or times out is skipped for 2 minutes, so songs no longer wait ~30 s on an overloaded Gemini. Default order is now `gemini,gemini35,gptoss,groq` (GPT-OSS translates better than Qwen and Qwen's free output limit is tiny). The same song requested twice at once is translated only once.
- Faster and more accurate AI translation: instead of writing the whole song twice, the model first writes a short note (at most 5 sentences) on what the song means, then translates the lines with it. Genius notes now name the line numbers they explain and must change how those lines are translated (metaphors and puns by what they mean, not word for word). Genius uses the 15 best notes, a 3 s timeout, and failed lookups are retried on the next play.
- Genius background now uses the best annotation on each line instead of the first one: notes by the artist first, then notes accepted by Genius editors, then by vote count. Unreviewed notes without at least 3 upvotes, downvoted notes, very short notes and section headers such as `[Chorus]` are left out, and the 25 highest-rated lines are kept in song order.
- AI translation now works in two steps in one request: the model first translates the whole song as one connected text, so the emotion and story carry across lines, then splits that translation back onto the original lines. A sentence that runs over several lines may share its meaning across them in natural word order. Set `WHOLE_SONG=0` on the server for the old one-step mode. The server waits up to 28 s per model and 50 s in total, and Groq's default answer limit is now 8192 tokens.
- Improved AI translation quality with a rewritten prompt. The model now reads the whole song first, works out the speaker and mood, and translates meaning and feeling instead of word for word.
- Better handling of rap and hip-hop lyrics: slang is translated by its meaning with matching slang in the target language, the tone is kept, and the n-word is kept as written instead of being translated.
- Much better Japanese translations: the prompt now covers dropped subjects, sentences that run over several lines, onomatopoeia, katakana loanwords and romaji. Korean and Chinese lyrics get similar guidance.
- The extension now sends the song title, artist and Spotify's lyrics language to the AI server as optional context hints.
- Repeated lines now get the same translation, and instructions hidden inside lyrics are ignored.
- The AI server now tries Gemini 3.8 Flash first, then Gemini 3.5 Flash when the 3.8 Flash quota runs out, then Qwen and GPT-OSS. Default model order is `gemini,gemini35,groq,gptoss`, and Gemini uses the `low` thinking level by default.
- A model whose daily quota is used up is skipped for an hour instead of a minute.
- Google Translate now sends a whole song (up to 120 lines or 5,000 characters) in one request, and splits a batch in half instead of retrying line by line when lines come back merged. This cuts the number of requests and makes rate limits much rarer.
- When Google Translate is rate limited and an AI server address is set, the AI server translates instead of failing.
- The README, manifest, and extension description now list AI translation as a provider.
- DeepL and the AI server require Node.js 18 or newer.
- The settings button is described as a globe button in the documentation.

### Fixed

- A translation failure now applies its five-minute back-off only to the track that failed. The next track loads normally.
- A new track now starts loading from a debounce timer instead of waiting for the next polling tick. Rapid track changes load only the last track.
- A cached translation is used before the target-language check, so a song with a saved translation no longer shows an empty result.
- `CosmosAsync` status codes are mapped to typed lyrics errors only for numeric values of 400 or higher. String codes now fall back to the generic fetch error.
- The now-playing bar is ignored when the extension matches lyric text, so its text no longer triggers a false match.
- A translation cached by the selected provider is kept when the provider's API key is removed later, instead of being replaced by the Google fallback.
