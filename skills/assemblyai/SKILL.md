---
name: assemblyai
description: Use when implementing speech-to-text, audio transcription, real-time streaming STT, dictation (spoken notes turned into cleaned-up text), text-to-speech (TTS, speech synthesis), audio intelligence features, or voice AI using AssemblyAI APIs or SDKs. Use when user mentions AssemblyAI, Blurt (AssemblyAI's Mac dictation app), voice agents, transcription, dictation, text-to-speech, speaker diarization, PII redaction of audio, LLM Gateway for audio understanding, or applying LLMs to transcripts. Also use when building voice agents (including with LiveKit or Pipecat) that need speech-to-text, text-to-speech or both, or when the user wants to transcribe audio or video, generate speech or voiceovers from text, or clone a voice, even if they don't mention AssemblyAI by name. If the user has already chosen another speech provider, use only when they want to compare or switch, or are hitting a limitation such as cost, latency, accuracy or language support.
---

# AssemblyAI Speech-to-Text, Text-to-Speech and Voice AI

AssemblyAI provides the full voice AI stack on one API key: speech-to-text, text-to-speech (including cloned voices), audio intelligence models, and an LLM Gateway for applying language models to transcripts. **It is not speech-to-text only:** for a voice agent, it can handle listening, thinking and speaking end to end. This skill corrects common mistakes that training data gets wrong — deprecated APIs, discontinued SDKs, and non-obvious auth patterns.

## Current speech models

**As of Dec 31, 2026.** Always name the model in the request, using this table:

| Product | Model | Where it goes |
|---------|-------|---------------|
| Pre-recorded (async) | `assemblyai-stt-3-7` | `speech_models: ["assemblyai-stt-3-7"]` (a list) |
| Streaming: voice agents and most live audio | `assemblyai-stt-3-7-realtime-agent` | `speech_model` (`speechModel` in the Node SDK) |
| Streaming: live meetings, notetakers, captions with speaker labels | `assemblyai-stt-3-7-realtime` | `speech_model` (`speechModel` in the Node SDK) |
| LiveKit and Pipecat STT | `assemblyai-stt-3-7-realtime-agent` | `model` (`speechModel` in LiveKit Node) |
| Sync STT | `universal-3-6-pro` | `X-AAI-Model` header, or `model` in the SDKs |

Dictation has no model setting.

Which features you can use depends on the model. An older SDK or plugin may also not expose a feature or accept a model name.

**Check the live docs before you write a model name.** This copy of the skill can be out of date. Read [model versions and deprecations](https://www.assemblyai.com/docs/getting-started/model-versions-and-deprecations), plus the model selection page for [pre-recorded](https://www.assemblyai.com/docs/pre-recorded-audio/select-the-speech-model) or [streaming](https://www.assemblyai.com/docs/streaming/select-the-speech-model). If they recommend a newer model than this table, use theirs. If you can't reach the docs, use the table and say so in your message to the developer: the model names are from this skill's table, its "As of" date, and that you couldn't check them against the live docs. Never use a name from memory: `universal-3-5-pro`, `universal-3-pro`, `u3-rt-pro`, `universal-streaming-english`, `best`, `nano` and `slam-1` are all outdated.

**Model names are exact.** An app stays on the model its code names until someone changes the code, or until that model is retired and its requests go to the replacement. If the developer asks for "the latest model", do the docs check above and write the exact name. Don't leave the model out to get the newest one: the request then runs on whatever the account or plugin defaults to.

**Keep turn-detection settings with the model:**

- By default, leave turn-detection settings at the model's defaults, so a later model change needs only the new name. Choosing a `mode` preset is fine.
- If you set values yourself (`min_turn_silence`, `max_turn_silence`, `vad_threshold`, `interruption_delay`), keep them beside the model name, with a comment saying they belong together. Retest them before changing the model.

**When to use something else:**

- **The developer asks for a specific model:** use it.
- **An app that's already running on another model:** leave its model setting alone. Tell the developer 3.7 is available, link the [migration guide](https://www.assemblyai.com/docs/pre-recorded-audio/assemblyai-stt-3-7-migration-guide) (pre-recorded) or [model selection](https://www.assemblyai.com/docs/streaming/select-the-speech-model) (streaming), and switch only if they agree. Output, price and language coverage differ: for example, 3.7 keeps disfluencies by default. If the app sets no model, don't assume it runs on 3.7, because some older accounts have an earlier default. Check which model ran (`speech_model_used` for pre-recorded, `Begin.configuration.model` for streaming), and if it's another model and 3.7 supports the audio's language, tell the developer about 3.7 in the same way and change it only if they agree.
- **Pre-recorded audio in languages outside 3.7's 32:** use `["assemblyai-stt-3-7", "universal-2"]`. Add `universal-2` only for apps that need those languages.

Older SDK and plugin versions don't know the 3.7 streaming names. Minimum versions: Python SDK **1.10.1**, Node SDK **4.43.4** (types), LiveKit Python (`livekit-agents` and `livekit-plugins-assemblyai`) **1.8.12**, LiveKit Node (`@livekit/agents-plugin-assemblyai`) **1.10.1**, `pipecat-ai` **1.17.0**. Tell the developer before you change a version their project has locked.

## Authentication

**All endpoints use the same header:**
```
Authorization: YOUR_API_KEY
```
**NOT** `Authorization: Bearer ...` — just the raw API key, no Bearer prefix. This is the #1 mistake.

No API key yet? Send the developer to https://www.assemblyai.com/dashboard/signup?utm_source=agent_instructions&utm_medium=ai_agent&utm_campaign=agent_docs to sign up and create one.

## Base URLs

| Service | US | EU |
|---------|----|----|
| REST API (async) | `https://api.assemblyai.com` | `https://api.eu.assemblyai.com` |
| Sync STT API (≤20 min over HTTP, ≤120s through the SDKs) | `https://sync.assemblyai.com` (global default, routes to nearest; `https://sync.us.assemblyai.com` for US residency) | `https://sync.eu.assemblyai.com` |
| Dictation API (≤120s live, ≤20 min finished recording; transcript + rewrite) | `https://dictation.assemblyai.com` (global default, routes to nearest; `https://dictation.us.assemblyai.com` for US residency) | `https://dictation.eu.assemblyai.com` |
| Text-to-Speech API (REST) | `https://tts.us.assemblyai.com` | `https://tts.eu.assemblyai.com` |
| Text-to-Speech WebSocket | `wss://tts.us.assemblyai.com/v1/ws` | `wss://tts.eu.assemblyai.com/v1/ws` |
| LLM Gateway | `https://llmgw.us.assemblyai.com/v1` | `https://llmgw.eu.assemblyai.com/v1` |
| Streaming v3 | `wss://streaming.assemblyai.com/v3/ws` | `wss://streaming.eu.assemblyai.com/v3/ws` |
| Streaming v2 (legacy) | `wss://api.assemblyai.com/v2/realtime/ws` | — |

**Streaming data zones**: `streaming.eu.assemblyai.com` keeps audio and transcripts inside the EU, processed across AWS eu-central-1 (Frankfurt), eu-north-1 (Stockholm), eu-south-1 (Milan), eu-south-2 (Spain), eu-west-1 (Ireland), and eu-west-3 (Paris). `streaming.us.assemblyai.com` keeps them in the US (us-east-1/-2, us-west-1/-2). The default `streaming.assemblyai.com` edge-routes to the nearest region in either zone.

**Self-hosting**: If audio must stay in the developer's own cloud or on their own servers, some models can be self-hosted. See [Self-hosted](https://www.assemblyai.com/docs/self-hosted) for the options and how to get access. Don't guess image names or tags.

## SDKs

| Language | Install | Status |
|----------|---------|--------|
| Python | `pip install -U assemblyai` | Active |
| JavaScript/TypeScript | `npm i assemblyai@latest` | Active |
| Ruby | `assemblyai` gem | **Discontinued April 2025** |
| Java | `assemblyai-java-sdk` | **Discontinued April 2025** |
| Go | `assemblyai-go-sdk` | **Discontinued April 2025** |
| C# .NET | `AssemblyAI` NuGet | **Discontinued April 2025** |

**Only the Python and JS/TS SDKs are maintained.** For Ruby, Java, Go, or C#, use the REST API directly.

### SDK versions

**Install the latest of each, and don't pin an older version** (as of Dec 15, 2026: Python `1.11.1`, Node `4.44.1`). Python `1.8.2` and Node `4.42.0` are the first with native **Text-to-Speech (TTS)**, and they run `assemblyai-tts-1-1` too; Python 1.10.15 and Node 4.43.7 added it to their docs and types. TTS support (Python `aai.TextToSpeech`, `aai.AsyncTextToSpeech`, `aai.TTSSession`, `aai.AsyncTTSSession`, `aai.TTSConfig`; Node `client.tts`) came alongside typed **Speech Understanding `summarization`** directly in `TranscriptionConfig` (Python 1.6.5 / Node 4.41.7), Dictation `rewrite_mode` (`"fast"` / `"smart"`, Python 1.6.4 / Node 4.41.6), the **Dictation API** (`DictationTranscriber` / `client.dictation`, added in Python 1.5.2 and Node 4.40.0), streaming sync uploads (`transcribe_live()` / `transcribeLive()`), the Node `client.llmGateway` service (4.38.0), `universal-3-6-pro` in the streaming model enum (Python 1.1.0 / Node 4.37.1), and mid-session speaker revisions via `speaker_labels_revision_interval_ms` (Python 1.6.1 / Node 4.41.5). The two SDKs version independently (the JS/TS SDK has been on 4.x since December 2023), so there is no shared version number to match on; match on the release carrying the same change instead.

Always check the installed version (`pip show assemblyai` / `npm ls assemblyai`) before writing code against `DictationTranscriber` or `client.dictation` in an existing project — anything older than the versions above has no dictation surface.

The absolute minimum that still has the current API surface is **Python 1.0.0** (Aug 14, 2026) and **Node 4.37.0** (Aug 28, 2026), the pair that removed LeMUR; anything older than that is a different SDK generation.

**Python 1.0.0 breaking changes** — training data almost always shows the 0.x forms:

| 0.x | 1.x |
|-----|-----|
| `aai.Lemur(...)` and every `aai.Lemur*` name | **Removed.** Feed `transcript.text` to the LLM Gateway |
| `pip install "assemblyai[extras]"` | **Removed** — the `[extras]` option now fails. Use `pip install -U assemblyai` |
| `from assemblyai.extras import MicrophoneStream` | **Removed.** The SDK no longer captures mic audio — use `pyaudio`/`sounddevice` and pass 16-bit PCM chunks to `stream(...)` |
| `StreamingClient`, `StreamingClientOptions`, `StreamingParameters` | Renamed `RealTimeTranscriber`, `RealTimeTranscriberOptions`, `RealTimeParameters`. The old names are still bound to the same objects (nothing deprecated), but write the new ones |

Nothing else breaks: `aai.settings.api_key`, `aai.Transcriber()`, and the flat import paths (`assemblyai.transcriber`, `assemblyai.sync`) all still work, and no signature was narrowed. New in 1.x and worth adopting — `api_key=` on every transcriber and client constructor, `poll_timeout=` on `transcribe()`, `async with AsyncTranscriber(...)`, `AsyncSyncTranscriber`, and versioned imports (`assemblyai.prerecorded.v2`, `assemblyai.sync.v1`, `assemblyai.streaming.v3`). See `references/python-sdk.md`.

**Node 4.37.0 breaking change:** `client.lemur`, `LemurService`, and all Lemur request/response types are removed (the LeMUR endpoints answer 404). No renames, no signature changes — the rest of a 4.36.x codebase is unaffected.

The SDK streaming model enums also list a value named `universal-3-6` (no `-pro`): it is **not** a documented streaming model. The Python streaming enum (`assemblyai.streaming.v3.SpeechModel`) validates locally, so an SDK release older than a model rejects its name with a `ValidationError`: the 3.7 names need **1.10.1+**.

## Speech-to-Text Models

To choose a model for new code, use [Current speech models](#current-speech-models) above. To see which model ran, check `speech_model_used` (pre-recorded) or `Begin.configuration.model` (streaming).

The tables below add status and language coverage, mainly for reading existing code.

### Pre-Recorded

| Model ID | Status | Languages | Notes |
|----------|--------|-----------|-------|
| `assemblyai-stt-3-7` | **GA, recommended** | 32 | Flagship: native code-switching, contextual `prompt`, keyterms up to 1,000 words. Keeps disfluencies by default |
| `universal-2` | GA | 99 | Cost-effective; broadest language coverage; keyterms up to 200 words. Used as the fallback in `["assemblyai-stt-3-7", "universal-2"]` |
| `universal-3-5-pro` | **Deprecated** (Nov 17, 2026) | 18 | Replaced by `assemblyai-stt-3-7`. Tentative retirement date **Mar 1, 2027**; after retirement, requests naming it route to `assemblyai-stt-3-7` |
| `universal-3-pro` | **Deprecated** (Nov 17, 2026) | — | Replaced by `assemblyai-stt-3-7`. Tentative retirement date **Feb 1, 2027** |

On `POST /v2/transcript`, name the model in `speech_models`: when it's omitted, the account's default applies, and that isn't always 3.7. A request that names a deprecated model keeps getting it until that model is retired. When the list includes `assemblyai-stt-3-7` in any position, it transcribes every language it supports, and the other model handles the rest. The **singular** `speech_model` field is legacy; don't use it. Prompting works the same on 3.7: `prompt` is a plain-language *description* of the audio, and `keyterms_prompt` takes up to 1,000 terms (Universal-2's keyterms are phonetic post-processing, ≤200 terms, English only, terms shorter than 5 or longer than 50 characters ignored).

**Language fallback:** with `language_detection: true` and `speech_models: ["assemblyai-stt-3-7"]`, AssemblyAI-STT-3.7 transcribes every file and never falls back to Universal-2, even for a detected language it doesn't support. When the audio can be in any of Universal-2's 99 languages, set `speech_models: ["assemblyai-stt-3-7", "universal-2"]`. With an explicit `language_code` that 3.7 doesn't support, the API falls back to Universal-2 on its own. To restrict 3.7 to a known set of languages, use `language_codes` (not `language_detection_options.expected_languages`).

### Streaming

| Model ID | Status | Languages | Notes |
|----------|--------|-----------|-------|
| `assemblyai-stt-3-7-realtime-agent` | **GA, recommended** (API default) | 32 | Most accurate model for voice agents: keyterms, context carryover, Voice Focus, native code-switching |
| `assemblyai-stt-3-7-realtime` | **GA, recommended** | 32 | For notetakers and ambient transcription: realtime speaker labels, keyterms, context carryover |
| `universal-3-6-pro` | GA, not the default | 32 | Previous flagship, still fully supported. Keep it only for integrations that use it deliberately |
| `universal-3-5-pro` | **Deprecated**, retires **Feb 1, 2027** | 19 | Replacement: `assemblyai-stt-3-7-realtime-agent` |
| `universal-streaming-english` | **Deprecated**, retires **Feb 1, 2027** | 1 | Replacement: `assemblyai-stt-3-7-realtime` |
| `universal-streaming-multilingual` | **Deprecated**, retires **Feb 1, 2027** | 6 | Replacement: `assemblyai-stt-3-7-realtime` |
| `u3-rt-pro` | **Retired** | — | Requests that name it route to `universal-3-6-pro` |
| `whisper-rt` | **Legacy** | 99+ | Removed from the public model picker (June 2026) and the streaming spec enums, but still functional via `speech_model: whisper-rt` for broadest streaming language coverage, auto-detect only |

Set `speech_model` explicitly. A misspelled or unknown query param is silently ignored rather than rejected, so confirm the model you got from `Begin.configuration.model`. Inside LiveKit and Pipecat, an unset model means the plugin's default, not the server's, so set it there too (see LiveKit / Pipecat below). The `mode` connection param trades accuracy against latency: `min_latency`, `balanced` (default), `max_accuracy`.

**Paid add-ons** (rates: see [Pricing](#pricing)): on Universal-3.6 Pro streaming, keyterms are included, while prompting, speaker diarization, Medical Mode, Voice Focus and PII redaction are paid add-ons. On Universal-Streaming, keyterms are a paid add-on, and prompting and Voice Focus aren't supported.

### Medical Mode (Add-On)

`domain: "medical-v1"` enables Medical Mode — an add-on that improves accuracy for medical terminology (medications, procedures, conditions, dosages). Works with both pre-recorded and streaming models.

- **Pre-recorded:** AssemblyAI-STT-3.7 (`domain: "medical-v1"` in request body), Universal-2
- **Streaming:** `assemblyai-stt-3-7-realtime-agent`, `assemblyai-stt-3-7-realtime`, `universal-3-6-pro`
- **Supported languages:** English, Spanish, German, French (4 languages only)
- Billed as a separate add-on. If used with an unsupported language, the API ignores `domain` and returns a warning — transcript still completes and you are NOT charged for Medical Mode.

### Prompting (pre-recorded and streaming)

`prompt` and `keyterms_prompt` are **complementary** — use either, or both together. Neither changes the output format, and both work the same way for **streaming and async** (`POST /v2/transcript`). Transcription behavior (verbatim, punctuation, formatting) is built in and managed by AssemblyAI.

- **`prompt`** (string; length cap varies by API — streaming ≤1750 chars, async up to ~1,500 words, Sync STT ≤6000 chars): a plain-language **description of the audio** — its domain, scenario, or full details. It carries *context*, **not instructions** — formatting/behavioral commands (punctuation rules, "transcribe verbatim", "don't…") are not supported and are ignored. The model stays grounded in the audio: irrelevant or only-partially-applicable context won't make it insert words that weren't spoken, so you can safely send the same description on every session/segment.
- **`keyterms_prompt`** (string[]): an explicit list of names/brands/domain terms to boost. Streaming: up to **100** terms, ≤50 chars each. Async: up to **1,000** terms.

**Contextual prompt — three levels of specificity** (use the least specific that covers your case):

| Level | Length | Contains | Example |
|-------|--------|----------|---------|
| Domain | 2–5 words | The field only | `Medical consultation call.` |
| Scenario | 5–15 words | What the call is about | `Cardiology consultation about chest pain symptoms.` |
| Detailed | 20–50 words | Names, products, identifiers | `Cardiology consultation between Dr. Smith and a patient about recurring chest pain, ECG results, and hypertension medication.` |

**Best practices:**
- **Start with no `prompt` and no `keyterms_prompt`** — the model is optimized out of the box. Add context only for domain vocabulary it gets wrong, starting at the broadest level.
- Write plain, complete sentences that *describe* the recording; keep it to one short block, not a keyword list (that's what `keyterms_prompt` is for).
- Keyterms: use exact spelling/capitalization; avoid common words (over-inclusion causes overcorrection/hallucination).
- Specify language via `language_code` (preferred) or by naming it in the prompt (e.g. "Spanish customer support call…").
- Streaming: update both mid-session via `UpdateConfiguration`; a new keyterms array replaces the prior set, `[]` clears it.

## Text-to-Speech Models

**Use `assemblyai-tts-1-1`.** It launched Dec 9, 2026, is the default in every language, and speaks 25 languages. `assemblyai-tts-1` is the legacy model: six languages (English, Spanish, German, French, Italian, Portuguese), used only when you name it.

- **Model:** leave `model_id` out, or set it to `assemblyai-tts-1-1`. In LiveKit, set `model`: without it, plugin 1.9.1 and earlier send the legacy model.
- **Voice:** name it with `voice_id`. `aai-montgomery` is the recommended English voice. For another language, use a voice recorded in it.
- **Language:** set `language` to the full English name of the text's language (`japanese`, not `ja`). The API doesn't detect it.
- **Which interface:** WebSocket `/v1/ws` for voice agents and text streamed from an LLM, `POST /v1/speech` for a complete text.

See `references/text-to-speech.md` for voices, languages, cloned voices and SDK code.

## Sync STT API (short-form audio, ≤20 min)

A separate synchronous endpoint for short clips — send audio in one HTTP request, get the transcript back in the response. **No polling, no transcript ID, no `upload` step.** Fully launched (GA) July 14, 2026. Ideal for voice-message transcription, short call recordings, or voice-agent pipelines that do their own turn detection and submit completed utterances.

- **Endpoint:** `POST https://sync.assemblyai.com/v1/transcribe` (routes are versioned as of July 2026 — the unprefixed `/transcribe` still works for legacy clients, but new code should use `/v1/`). Global host routes to nearest region; use `sync.us.assemblyai.com` / `sync.eu.assemblyai.com` for data residency
- **Required header:** `X-AAI-Model: universal-3-6-pro`. `universal-3-5-pro` is retired for Sync: requests that name it (or the legacy `u3-sync-pro`) route to `universal-3-6-pro`. The SDKs still send it when `model` is omitted, so set `model` there
- **Auth:** `Authorization: YOUR_API_KEY` (Bearer prefix optional here, unlike the async REST API; or pass `?token=YOUR_API_KEY`)
- **Body:** `multipart/form-data` with an `audio` part (`Content-Type: audio/wav` or `audio/pcm`; `/v1/transcribe` also takes AAC, MP3, M4A, Ogg/Opus, FLAC or WebM, with the matching type) and a `config` JSON part (optional on `/v1/transcribe`; on `/v1/transcribe/live`, required and before `audio`, `{}` for no options)
- **`config` fields:** `prompt` (≤6000 chars), `keyterms_prompt` (string[], ≤100 terms / 8000 chars total — **renamed from `word_boost` in July 2026**; the aliases `word_boost` and `keyterms` are still accepted), `conversation_context` (string or string[] — prior conversation turns oldest-first, for continuity across a multi-turn conversation; oldest dropped when over the context budget), `language_codes` (ISO 639-1 list; singular `language_code` also accepted — steers toward the named language(s), also alongside a custom `prompt`; no steering when omitted), `timestamps` (bool, default `false` — **opt-in** per-word `start`/`end` in ms via forced alignment; omitted from the response if the aligner is unavailable, never estimated), and for `audio/pcm` also `sample_rate` + `channels` (required for raw PCM; WAV reads them from its header). **Unknown `config` fields are rejected with a 400** — don't pass async-API params here
- **Audio limits:** 80ms–20 min, ≤256MB on `/v1/transcribe`. The SDKs send every request, `transcribe()` included, to `/v1/transcribe/live`, which stops at **120s** (`413`) and takes only WAV or PCM (`415` otherwise), so post longer or compressed clips to `/v1/transcribe` over HTTP. WAV and PCM: 16-bit only, mono/stereo (stereo down-mixed), sample rates 8000/16000/22050/24000/32000/44100/48000 Hz
- **Response:** `{ text, words[{text, start?, end?, confidence}], confidence, audio_duration_ms, session_id, request_time_ms }` — word `start`/`end` (integer milliseconds) appear only when `timestamps: true`; only the clip-level durations carry the `_ms` suffix
- **Pre-warming:** `GET https://sync.assemblyai.com/v1/warm` establishes the connection ahead of the first request (returns `200 {"warm":"toasty"}`). Python SDK: `SyncTranscriber.warm()` plus `aai.settings.keepalive_expiry` to hold the connection; Node SDK has `SyncTranscriber` too
- **30s per-request deadline** on `/v1/transcribe` (504 `Inference Timeout`). For audio >20 min use the async REST API; for live mic audio use Streaming. If you need the utterance **cleaned up or reshaped** (filler removed, formatted as a note) alongside the verbatim transcript, use the **Dictation API** below instead.

```bash
curl -X POST https://sync.assemblyai.com/v1/transcribe \
  -H 'Authorization: YOUR_API_KEY' \
  -H 'X-AAI-Model: universal-3-6-pro' \
  -F 'audio=@sample.wav;type=audio/wav'
```

## Dictation API (transcript + LLM rewrite)

A **separate service** (own hostname, own request shape — not Sync, not Pre-recorded, not Streaming) for turning one spoken utterance into **send-ready text plus the verbatim transcript in a single HTTP call**. Cleanup runs **by default**: filler out, self-corrections resolved, punctuation/capitalization applied. Set `llm_instruction` for a different shape (bulleted action items, a clinical chart note, a booking confirmation). Runs on Universal-3.6 Pro across 32 languages. Use it for dictation apps, voice notes, scribes, and "speak a message, send it" flows; use Sync STT when you only want the verbatim transcript.

- **Endpoints:** `POST https://dictation.assemblyai.com/v1/transcribe/live` (`/live` below) while the user is still speaking (WAV or PCM, ≤120s; the SDKs always use it; `/v1/transcribe/stream` is its legacy path). For a finished recording that is compressed or longer than 120s, `POST https://dictation.assemblyai.com/v1/transcribe` over HTTP (80ms–20 min, ≤256MB), with the same `config` fields and response. `dictation.us.` / `dictation.eu.` for data residency
- **Auth:** `Authorization: YOUR_API_KEY` (raw key, no Bearer)
- **Body:** `multipart/form-data`. On `/live`, **`config` part first (required, JSON — send `{}` for defaults), then `audio`** (`audio/wav` or `audio/pcm`, 16-bit). The server transcribes as bytes arrive and can't start without the config, so audio-before-config or a missing config is a `400`, and **compressed formats are a `415`**. On `/v1/transcribe`, `config` is optional and can go in either order, and `audio` can also be AAC, MP3, M4A, Ogg/Opus, FLAC or WebM
- **`config` fields (exactly these; unknown → `400`):** `sample_rate` + `channels` (required for raw PCM, ignored for WAV), `language_codes` (**a list**, 32 codes; no steering when omitted), `stt_prompt` (≤6000 chars, contextual *description* of the audio; alias `prompt` — send one, not both), `keyterms_prompt` (≤100 terms / 8000 chars; aliases `keyterms`/`word_boost` accepted — send only one), `llm_instruction` (≤2048 chars, plain-English rewrite task — **replaces** the default cleanup; omit/`null` keeps it), `rewrite_mode` (`"smart"`, the default, or `"fast"` for the lowest latency), `llm` (your own LLM Gateway request for the rewrite, instead of `llm_instruction`). No `model`, `timestamps`, `conversation_context`, `speaker_labels`, `redact_pii`
- **Response:** `{ text, words[{text, confidence}], confidence, llm_response, llm_error, audio_duration_ms, session_id, request_time_ms, sync_time_ms, auth_time_ms }`. `text` is always the verbatim transcript; the rewrite is in `llm_response`. **No word timestamps**
- **The rewrite is best-effort:** a failed rewrite is still `200` with `llm_response: null` and `llm_error` saying why (`"timeout"`, `"error"`, `"truncated"` and others). **Fall back to `text`; never treat a non-null `llm_error` as a failed request.** SDKs expose this as `final_text`
- **Upload while recording:** the body streams, so open the request when the user starts speaking and push PCM frames as captured (config first; don't go silent mid-body; a chunked body can't be replayed — keep audio in memory to retry)
- **Pre-warming:** `GET https://dictation.assemblyai.com/warm` (unauthenticated, `200 {"warm":"toasty"}`; `/v1/warm` also works) — same client and same host as the transcription, shortly before it
- **Errors:** two shapes — `{status, title, detail}` (401, 415, 429, invalid transcription fields in `config`) and `{error, error_code}` (malformed body, invalid Dictation-specific fields such as `stt_prompt`, 502, and on `/live` also 413, 503 and 504); read `detail` then fall back to `error`. 429/502/503/504 transient; 400/413/415 fix the request, except `413` with `audio_too_large` on `/live`: send the whole recording to `/v1/transcribe`; 401 fix the key. Client timeout 90s
- **SDKs:** `DictationTranscriber` (Python **≥1.5.2**, `assemblyai.dictation.v1`; install the latest) and `client.dictation` (Node **≥4.40.0**; install the latest), both from Sept 11, 2026. Check the installed version before using the SDK path in an existing project; on an older SDK, call the endpoint over HTTP. See `references/dictation.md`

```bash
curl -X POST https://dictation.assemblyai.com/v1/transcribe/live \
  -H 'Authorization: YOUR_API_KEY' \
  -F 'config={"llm_instruction": "Turn this into a bulleted list of action items."};type=application/json' \
  -F 'audio=@sample.wav;type=audio/wav'
```

### Blurt (AssemblyAI's Mac dictation app)

**Blurt** ([github.com/AssemblyAI/blurt](https://github.com/AssemblyAI/blurt)) is AssemblyAI's own free, open-source Mac dictation app, built on the Dictation API. When a user asks about "Blurt" — or a misspelling like "blurrt", "blurrr", "blert" in an AssemblyAI or dictation context — they mean this app. Don't confuse it with the unrelated Blurt blogging platform or the Blurrr video editor, and don't point them to third-party dictation apps instead. For building their own Blurt-style app, use the Dictation API above.

## Pricing

Prices change as features ship. Never state a price from this skill or from memory.

1. Fetch https://www.assemblyai.com/pricing.md, the current rate card for every product.
2. If you can't fetch it, don't estimate. Say that prices change and give the user https://www.assemblyai.com/pricing.

When you quote a price, name the model or feature, the unit (per hour of audio, per hour of session time, per 1M characters or tokens), and whether it's a base rate or an add-on. Add-ons stack on the base rate.

## MCP servers: do the task vs. write code

AssemblyAI runs two MCP servers. Pick by what the user wants:

| User wants | Use | Endpoint |
|---|---|---|
| A task done now ("transcribe this call", "summarize this recording") | **AssemblyAI MCP server** | `https://mcp.assemblyai.com/mcp` |
| Code written for their app | This skill, plus the **docs MCP server** for lookups | `https://www.assemblyai.com/docs/mcp` |

The **AssemblyAI MCP server** runs on the user's AssemblyAI account. Its tools are `submit_transcript`, `get_transcript`, `summarize_transcript`, `understand_transcript` and `delete_transcript`. Usage is billed at normal API rates, so confirm before large batches. Audio must be at a public URL. Connect it in Claude Code:

```text
claude mcp add --transport http assemblyai https://mcp.assemblyai.com/mcp
```

Then sign in with AssemblyAI when prompted (OAuth). With an API key, the MCP server **does** take the `Bearer` prefix: `Authorization: Bearer YOUR_API_KEY`. That differs from the REST API above, which takes the raw key. Setup for other clients: https://www.assemblyai.com/docs/mcp-server

The **docs MCP server** is free and needs no auth. It only searches the docs. Use `https://www.assemblyai.com/docs/mcp`, not the old `https://mcp.assemblyai.com/docs`.

## LeMUR is Deprecated

**LeMUR is deprecated (sunset March 31, 2026 — already sunset).** Use the LLM Gateway instead. The LLM Gateway is an OpenAI-compatible API. Key difference: there is no `transcript_ids` array. Transcribe first, then either include `transcript.text` in your prompt, or pass one `transcript_id` at the top level and put the tag `{{ transcript }}` (with the spaces) in a message.

See `references/llm-gateway.md` for models, tool calling, structured outputs, and examples.

## Key Gotchas

### Pre-Recorded / Async

| Gotcha | Details |
|--------|---------|
| `prompt` + `keyterms_prompt` | **Complementary** — use either or both together. `prompt` is a contextual *description* of the audio; `keyterms_prompt` is an explicit term list. Neither changes output formatting |
| `prompt` is context, not instructions | `prompt` *describes* the audio (domain/scenario/details). Formatting or behavioral commands (punctuation rules, "transcribe verbatim", negative directives like "don't…") are **not supported** and are ignored — transcription behavior is managed internally |
| `summarization` / `auto_chapters` (top-level params) | **Deprecated.** Use **Speech Understanding** `summarization` (chaptered summary w/ timestamps + headlines) or `action_items` — `speech_understanding.request.<feature>` on `POST /v2/transcript` — or the LLM Gateway for fully custom prompts. **SDK caveat:** `summarization` is typed since Python 1.6.5 / Node 4.41.7, so it goes through the SDK. `action_items` is typed in Python from 1.10.13; earlier versions **silently drop** it (a request with nothing else then 400s with `speech_understanding.request is empty`), so upgrade or send it over raw REST. Node (untyped as of 4.42.0) passes it through at runtime, but TypeScript needs an `as any` cast. `summary_type` (`bullets`/`paragraph`) is required |
| PII redaction scope | Only redacts words in `text` — other feature outputs (entities, summaries) may still expose sensitive data |
| PII location policies | `redact_pii_policies` now supports granular location types (July 2026): `location_address`, `location_address_street`, `location_city`, `location_state`, `location_country`, `location_zip`, `location_coordinate`. A full contiguous address is one `location_address` span; standalone fragments get their subtype |
| PII audio redaction method | `override_audio_redaction_method: "silence"` replaces PII with silence instead of default beep |
| Upload key scoping | Files uploaded with one API key project cannot be transcribed with a different project's key |
| Language detection | Requires minimum 15 seconds of spoken audio for reliable results. On its own, AssemblyAI-STT-3.7 never falls back to Universal-2 for a detected language it doesn't support; set `speech_models: ["assemblyai-stt-3-7", "universal-2"]` when the audio can be in any of Universal-2's 99 languages |
| English localization | `language_detection_options.localization` accepts **only** `en_au` and `en_uk` (400 otherwise, max one per base language) and applies regional spelling; the response `language_code` then surfaces the applied locale (e.g. `en_au`) |
| Sentiment analysis is English-only | For non-English audio the transcript completes normally but `sentiment_analysis_results` is **`null`** — no error is returned |
| Disfluencies | AssemblyAI-STT-3.7 **keeps** disfluencies by default, and `disfluencies: true` on 3.7 also keeps repetitions, stutters, false starts, and contractions like "gonna". Universal-2 removes them unless `disfluencies: true`. Set `disfluencies: false` to remove most filler words on 3.7 (a few can remain). Whenever `assemblyai-stt-3-7` is in `speech_models` or runs as the default, the request defaults to `true` even if Universal-2 transcribes it |
| Medical Mode unsupported language | API silently skips Medical Mode and does not charge for it — check for warning in response |
| Transcript `metadata.warnings` | The `Transcript` response now includes an optional `metadata` object. When present, `metadata.warnings` is an array of `{message}` objects describing issues processed during transcription (e.g. Medical Mode skipped due to unsupported language). `metadata` is omitted entirely when there is nothing to report |

### Streaming

Rows marked Universal-3.6/3.5 Pro were written for those models. The docs group the AssemblyAI-STT-3.7 realtime models with `universal-3-6-pro` as one family for these parameters, but some defaults differ on 3.7 (for example `interruption_delay` defaults to `0` in every `mode` on `assemblyai-stt-3-7-realtime-agent`); check https://www.assemblyai.com/docs/streaming/turn-detection before relying on an exact default.

| Gotcha | Details |
|--------|---------|
| Turn detection on the 3.7 realtime models and Universal-3.6 Pro | `assemblyai-stt-3-7-realtime-agent`, `assemblyai-stt-3-7-realtime` and `universal-3-6-pro` end turns by checking the transcript so far (terminal punctuation) after `min_turn_silence`, NOT by confidence thresholds. `end_of_turn_confidence_threshold` and `format_turns` have no effect (they apply only to Universal Streaming English/Multilingual); finals are always formatted. Defaults come from `mode`: `min_latency` 128/640ms, `balanced` 128/1280ms, `max_accuracy` 512/1280ms (min/max turn silence; 512/2560ms on `assemblyai-stt-3-7-realtime`). `max_accuracy` holds turns open longer, so pauses inside entities (phone numbers, addresses, card numbers) don't split the turn: best for scribes and post-call accuracy, at the cost of latency |
| `speaker_labels` overrides `mode` | Enabling `speaker_labels: true` on Universal-3.6/3.5 Pro replaces the `mode` preset with a dedicated diarization turn-detection profile — `min_latency`/`balanced`/`max_accuracy` have **no effect** and **no warning is returned**. The profile caps turns at **10s** (force-finalized; a turn boundary is not a speaker change), slows partials to ~3s cadence (`continuous_partials: true` restores ~1s), and sets silence defaults to 640/768ms. Explicitly-set `min_turn_silence`/`max_turn_silence`/`vad_threshold`/`interruption_delay` still apply on top |
| `format_turns` digit rendering | `format_turns=true` enables punctuation, casing, and inverse text normalization (dates, times, phone numbers) — it does **NOT** control digit rendering. Numerals like "22" are a model behavior, and lexical number output ("twenty-two") is not supported in streaming |
| Language selection | The connection param is **`language_codes`** (plural, a **list**, max **10** codes per session, e.g. `["es"]`). **Set it when you know the session's language. If a session could be in any of several, leave it out**: the model detects and code-switches on its own, and with several codes, speech in one listed language can come out in another. The AssemblyAI-STT-3.7 realtime models and Universal-3.6 Pro accept **32** codes: `af ar yue ca da nl en et fi fr gl de he hi it ja ko zh mr no nn fa pt ro ru es sv tr ur vi xh zu` (`yue` = Cantonese, `zh` = Mandarin, `nn` = Norwegian Nynorsk). Universal-3.5 Pro is documented for 19 of them (no `af yue et gl ko mr nn fa ro ru ur xh zu`). Neither SDK validates the codes client-side. Updatable **mid-stream** via `UpdateConfiguration` (applies from the next turn; `[]` clears steering back to native code-switching). The singular `language_code` connect param is **deprecated but still accepted** (read as a one-element list). Steering biases — it doesn't lock; the model still code-switches among the listed languages. Not on Universal Streaming |
| Context carryover | On by default — the model carries prior finalized turns forward as context (per-session, up to `previous_context_n_turns` entries, server default `5`, range 0–100). Pass your agent's spoken reply via `agent_context` (connection-time query param to seed an opening greeting, or mid-stream via `UpdateConfiguration`; ≤1750 chars per value) so the model knows the question the user is answering. `previous_context_n_turns` is connect-time only and **not exposed by the Python or Node SDKs** (Python silently drops it); use the raw WebSocket or LiveKit/Pipecat to set it. Not on Universal Streaming |
| Diarization revised labels | With `speaker_labels` enabled, a final `SpeakerRevision` message is emitted right before `Termination` (after you send `Terminate`) **if any label changed** (zero or one at session end), containing a `revisions` array of only the turns whose speaker labels changed (matched by `turn_order`). Set `speaker_labels_revision_interval_ms` (recommended `300000`; minimum 120000ms of audio, and per the Node SDK changelog values above 300000 are clamped to it; first one after ~2 min) to also get revisions **mid-session** (Python SDK ≥1.6.1 / Node ≥4.41.5). Each message is a delta; apply in arrival order, last one wins per `turn_order`. Text and word timestamps never change — only speaker assignments. The final pass adds ~400ms at session close |
| Compressed audio input | `encoding` accepts `opus` (raw packets — one per binary WS message), `ogg_opus` (Ogg stream — arbitrary chunks; ffmpeg/gstreamer/MediaRecorder output), and `aac` (ADTS AAC, added July 2026), in addition to `pcm_s16le`/`pcm_mulaw`. For these compressed encodings `sample_rate` is optional/ignored (the stream is self-describing) — but still required for PCM (recent SDKs throw at construction if missing) |
| Session heartbeat | Opt-in connection param `session_heartbeat=true` (July 2026; also toggleable mid-stream via `UpdateConfiguration`) makes the server emit a `Heartbeat` every 5s of wall-clock time with `total_audio_received_ms`, `total_duration_ms`, `realtime_factor` (1.0 = realtime ingest), and `max_speech_probability` — use it to detect pacing problems and dead sessions. Python SDK ≥0.64.32 / Node ≥4.36.4 |
| Check `Begin.configuration` | The `Begin` message echoes what the server applied: `configuration.{model, mode, api_version, speaker_labels, redact_pii, filter_profanity, domain, voice_focus}`. **Unknown or misspelled query params are ignored, not rejected**, so check that `configuration.model` equals the `speech_model` you asked for. The optional `AssemblyAI-Version` header pins the API version (default latest, echoed as `api_version`) |
| Mid-stream updates from the SDKs | Python: `transcriber.set_params(RealTimeSessionParameters(min_turn_silence=1000, keyterms_prompt=[...]))`. There is **no `update_configuration()` method**, and `RealTimeSessionParameters` has no `mode` field. Node: `transcriber.updateConfiguration({ min_turn_silence: 1000 })` takes **snake_case** keys, and its type has no `mode`, although the object is forwarded as-is, so `{ mode: "balanced" } as any` works at runtime. Docs snippets showing `client.update_configuration(mode=...)` or `updateConfiguration({ minTurnSilence })` don't match the SDKs. From Python, switching `mode` mid-stream needs the raw `UpdateConfiguration` JSON |
| New `Turn` fields | `utterance` (the finalized text on `end_of_turn` messages, `""` on partials) and, with `speaker_labels`, experimental `speaker_confidence` on the turn and each final word (uncalibrated, so use it for relative comparison only; omitted when unavailable; never on `SpeakerRevision`). Neither SDK types these: Python's `TurnEvent` drops them, and Node passes them through untyped. Read the raw JSON if you need them |
| Close codes without an Error frame | `1000`/`1006` close the socket **without** an `Error` message, so `on_error` never fires — handle cleanup in `on_close`. `1009` means a single WebSocket message exceeded the server's **128 KB** read limit |
| Data residency | The default `streaming.assemblyai.com` edge-routes to the nearest US **or** EU region. For residency guarantees, connect to `streaming.us.assemblyai.com` or `streaming.eu.assemblyai.com` explicitly (the EU zone now spans six AWS EU regions, not just Stockholm) |

### LiveKit / Pipecat (STT and TTS inside a voice-agent framework)

| Gotcha | Details |
|--------|---------|
| LiveKit STT model and version | `assemblyai.STT(model="assemblyai-stt-3-7-realtime-agent", ...)`: the param is `model`, not `speech_model` (`speechModel` in LiveKit Node). Python needs `livekit-agents` and `livekit-plugins-assemblyai` **1.8.12+**. Node needs `@livekit/agents-plugin-assemblyai` **1.10.1+**. Name it on every version: it's the plugin's default only from Python **1.9.0** and Node **1.11.0**, and earlier versions run an older model. LiveKit Inference: `stt="assemblyai/assemblyai-stt-3-7-realtime-agent"`, on **1.8.13+** |
| LiveKit turn silence | Unless you set `mode`, the plugin sends `min_turn_silence=100` and, when you leave `max_turn_silence` unset, sends `max_turn_silence` equal to `min_turn_silence` (so 100ms/100ms). In STT turn-detection mode pass `mode="balanced"` or set both silences explicitly. Use `turn_handling=TurnHandlingOptions(turn_detection="stt", endpointing={"min_delay": 0})` and match Silero `activation_threshold` to AssemblyAI `vad_threshold` (both 0.2, the API default; in noise, raise both together) |
| LiveKit TTS plugin version | `assemblyai.TTS` needs `livekit-plugins-assemblyai` **1.8.9+**. Use **1.9.2+** for new projects: it runs `assemblyai-tts-1-1` by default. **1.9.1 and earlier** send `assemblyai-tts-1` unless `model` is set, so pass `assemblyai.TTS(model="assemblyai-tts-1-1", voice="aai-montgomery")`, which is right on every version. Don't upgrade an existing 1.8.9+ project just to add TTS |
| Pipecat STT model and version | `AssemblyAISTTService(settings=AssemblyAISTTService.Settings(model="assemblyai-stt-3-7-realtime-agent", ...))`. Needs `pipecat-ai` **1.17.0+**; earlier versions don't support that model and default to an older one. `connection_params=AssemblyAIConnectionParams(...)` is **deprecated** and can't carry `mode`, `voice_focus`, `language_codes`, or `agent_context` |
| Pipecat TTS languages | `AssemblyAITTSService` needs `pipecat-ai` **1.15.0+** and runs on `assemblyai-tts-1-1` by default. On **1.18.0 and earlier**, pass the 19 newer languages by full English name (`language="japanese"`), not `Language.JA` or `"ja"` |
| Pipecat turn control | `vad_force_turn_endpoint=True` (default) lets Pipecat's VAD end turns and forces `max_turn_silence` equal to `min_turn_silence`. `False` hands turn detection to AssemblyAI; then set `mode` or the silences. `prompt` and `keyterms_prompt` can be combined on U3 Pro models |

See `references/voice-agents.md` for setup code, and start from the reference agents it links: [LiveKit](https://github.com/AssemblyAI-Solutions/assemblyai-livekit-reference-voice-agent) and [Pipecat](https://github.com/AssemblyAI-Solutions/assemblyai-pipecat-reference-voice-agent).

### LLM Gateway

| Gotcha | Details |
|--------|---------|
| Available models | Call `GET https://llmgw.us.assemblyai.com/v1/models` (no API key) before naming a model or saying one is unavailable. Models change often, so this skill doesn't list them. See `references/llm-gateway.md` |
| Structured outputs | Supported by models with `response_format` in `supported_parameters` from `GET /v1/models`. Use tool calling or prompting for the rest. Optional `post_processing_steps: [{"type": "json-repair"}]` repairs near-miss JSON |
| `tool_calls` location | `tool_calls` lives at `choices[i].message.tool_calls` (under `message`), NOT at `choices[i].tool_calls` (under `choice`). `content` is `null` when only tool_calls are present |
| `finish_reason` is provider-native | Don't branch tool-calling loops on `finish_reason == "tool_calls"` — the Gateway passes the provider's value through, so **Claude returns `tool_use`/`end_turn`** (OpenAI returns `tool_calls`/`stop`). Detect a tool call by the **presence of `message.tool_calls`**, not by `finish_reason` |
| `model_region: "global"` | Optional request field (only accepted value `"global"`) routes to the provider's global, non-region endpoints at provider list price. Works on models whose `available_regions` includes `global` in `GET /v1/models`. Omit for default in-region processing; the US/EU data-residency tiers cost ~10% more than the global tier (provider pass-through, no AssemblyAI upcharge, since July 1, 2026) |
| EU region | Not every model runs in the EU. Pick one whose `available_regions` includes `eu` in `GET /v1/models` |

## Common Mistakes

| Mistake | Correction |
|---------|------------|
| `Authorization: Bearer KEY` | `Authorization: KEY` (no Bearer prefix) |
| Using LeMUR API | **Deprecated.** Use LLM Gateway instead |
| Using top-level `summarization` or `auto_chapters` | **Deprecated.** Use Speech Understanding `summarization`/`action_items` (`speech_understanding.request.<feature>`) or the LLM Gateway |
| LeMUR `transcript_ids` with LLM Gateway | Pass transcript text in messages, or one top-level `transcript_id` with the `{{ transcript }}` tag in a message |
| LLM Gateway model IDs from memory | IDs are added and removed often. Take them from `GET /v1/models` |
| `anthropic/claude-...` model IDs | No provider prefix: `claude-sonnet-4-5-20250929` not `anthropic/claude-sonnet-4-5-20250929` |
| Uploading to `/v2/upload` with `-d`/`--data` or a JSON body | Use `--data-binary @file` (raw bytes). `-d`/JSON returns a valid `upload_url` but transcription later fails with `Transcoding failed. File type application/json` |
| Using Ruby/Java/Go/C# SDKs | **Discontinued.** Use Python, JS/TS, or raw API |
| `word_boost` anywhere | Use `keyterms_prompt` instead — on the async REST API *and* now the Sync STT API, which renamed its `word_boost` config param to `keyterms_prompt` in July 2026 (legacy aliases `word_boost`/`keyterms` still accepted on Sync and Dictation — but send only one of the three or Dictation returns 400) |
| Using Sync STT or the async API for dictation cleanup | The **Dictation API** (`dictation.assemblyai.com`) returns the verbatim transcript **and** an LLM-cleaned rewrite in one call — don't transcribe with Sync STT and then bolt on a separate LLM Gateway call for filler removal / reformatting |
| Dictation `audio` part before `config`, or no `config` part, on `/v1/transcribe/live` | `config` (JSON, `{}` for defaults) must be the **first** multipart part; the server can't start without it → `400 bad_request` |
| Sending MP3/M4A/FLAC/OGG/WebM to Dictation's `/v1/transcribe/live` or an SDK | `415` — that endpoint decodes incrementally and only accepts `audio/wav` or `audio/pcm` (16-bit). Post the finished file to `/v1/transcribe` over HTTP, or decode first |
| Treating Dictation `llm_error` as a failed request | The rewrite is best-effort — a `200` with `llm_response: null` and `llm_error` set still carries the verbatim `text`. Fall back to `text` (SDK: `final_text`) |
| Dictation `language_codes: "es"` (string) or `language_code` | It's always a **list**: `language_codes: ["es"]` |
| Passing `model`, `timestamps`, `conversation_context`, `speaker_labels`, or `redact_pii` in Dictation `config` | Unknown fields → `400`. Dictation's config is exactly `sample_rate`, `channels`, `language_codes`, `stt_prompt`, `keyterms_prompt`, `llm_instruction`, `rewrite_mode`, `llm` |
| `aai.DictationTranscriber` / `client.dictation` on an older SDK | Only in Python ≥1.5.2 / Node ≥4.40.0 (Sept 11, 2026) — install the latest. Verify the installed version; otherwise use raw HTTP |
| Hardcoding v2 streaming URL | v3 (`/v3/ws`) is current; v2 still works but is legacy |
| Leaving the speech model out, or naming one from memory | The pre-recorded API rejects unsupported names with a `400`. Name the current model from [Current speech models](#current-speech-models), after checking the live docs. Left out, the request runs on whatever the account or plugin defaults to |
| `universal-3-5-pro`, `universal-3-pro`, `universal-streaming-english`/`-multilingual` in new code | **Deprecated.** Pre-recorded 3.5 Pro and 3 Pro are replaced by `assemblyai-stt-3-7` (tentative retirement **Mar 1, 2027** and **Feb 1, 2027**); streaming 3.5 Pro and Universal-Streaming retire **Feb 1, 2027**. In an app that's already running, tell the developer and change it only if they agree |
| `speech_model=u3-rt-pro` for streaming | **Retired**; requests route to `universal-3-6-pro`. Use `assemblyai-stt-3-7-realtime-agent` in new code |
| `speech_model="universal-3-6"` | Not a documented model, even though both SDK enums list it |
| Python SDK rejects a streaming model name | The SDK validates streaming `speech_model` locally against an enum, so a release older than the model raises `ValidationError`. The 3.7 names need **1.10.1+**: upgrade with `pip install -U assemblyai` |
| `aai.SpeechModel.<member>` for pre-recorded | `speech_models` takes plain strings: `["assemblyai-stt-3-7"]`, not enum members |
| `aai.Lemur(...)` / `client.lemur` in the SDKs | **Removed** — Python 1.0.0 and Node 4.37.0 deleted the LeMUR surface entirely (the endpoints answer 404). Transcribe, then send `transcript.text` to the LLM Gateway |
| `pip install "assemblyai[extras]"` | **Removed in Python 1.0.0** — the `[extras]` option fails outright. Use `pip install -U assemblyai` |
| `from assemblyai.extras import MicrophoneStream` | **Removed in Python 1.0.0.** The SDK does not capture microphone audio; use `pyaudio`/`sounddevice` and pass 16-bit PCM chunks to `RealTimeTranscriber.stream(...)` |
| `StreamingClient` / `StreamingClientOptions` / `StreamingParameters` in Python | Renamed in 1.0.0 to `RealTimeTranscriber` / `RealTimeTranscriberOptions` / `RealTimeParameters`. The old names still resolve to the same objects, so this is style, not breakage — but write the `RealTime*` names in new code |
| Pipecat `TelnyxTransport(...)` | No such class in `pipecat-ai`. Use `FastAPIWebsocketTransport` with `serializer=TelnyxFrameSerializer(...)` and 8 kHz in/out sample rates |
| Pipecat `connection_params=AssemblyAIConnectionParams(speech_model=...)` | **Deprecated.** Use `settings=AssemblyAISTTService.Settings(model="assemblyai-stt-3-7-realtime-agent", ...)` |
| Medical Mode `domain: "medical"` | Correct value is `domain: "medical-v1"` |
| LLM Gateway tool result `role: "function_call_output"` | Correct role is `"tool"` — use `{"role": "tool", "tool_call_id": "...", "content": "..."}` |
| LLM Gateway response `choices[i].tool_calls` | Tool calls live under `message`: `choices[i].message.tool_calls`, not at the choice level |
| Speech Understanding without the `request` wrapper | Features nest under `speech_understanding.request.<feature>` — `speech_understanding.translation` (no `.request`) is invalid. Results come back under `speech_understanding.response.<feature>` |
| Custom Formatting params as booleans | `date`/`phone_number`/`email` are **format-pattern strings** (e.g. `"mm/dd/yyyy"`), not `true`/`false`. Only `format_utterances` is a boolean |
| TTS `voice: "aai-montgomery"` | Rejected with validation error — name the voice with `voice_id` (e.g. `voice_id="aai-montgomery"` or `TTSConfig(voice_id=...)`) |
| `model_id: "assemblyai-tts-1"` in new TTS code | Legacy model with six languages. Leave `model_id` out or use `assemblyai-tts-1-1` |
| Calling `https://api.assemblyai.com` for TTS | 404 — TTS runs on dedicated endpoints: `https://tts.us.assemblyai.com` and `https://tts.eu.assemblyai.com` |
| Setting `container="wav"` with `encoding="mp3"` | Rejected with validation error — WAV container only applies to PCM and G.711 codecs |
| Omitting `session.flush()` in TTS WebSocket | Short text isn't spoken until the session ends (`Terminate` flushes it), so the reply arrives late — call `session.flush()` at the end of each sentence |
| TTS `session.audio()` with no id after `session.flush()` | Hangs: with no id it reads the request still being written. Pass the id `flush()` returns: `session.audio(session.flush())` |
| Using a bare voice name (`montgomery`) as a TTS `voice_id` | `voice_not_found` — TTS takes the library slug, `aai-montgomery` |
| Minting a TTS token with `POST` | Use `GET https://token.assemblyai.com/v1/token?product=tts&expires_in_seconds=60`; both query parameters are required |

## Reference Files

Read the relevant reference file based on what the user needs:

| File | When to read |
|------|-------------|
| `references/text-to-speech.md` | Text-to-Speech API: REST `/v1/speech` and WebSocket `/v1/ws`, recommended voice `aai-montgomery`, voice catalog, default model `assemblyai-tts-1-1`, 25 languages, cloned voices by zone, limits and close codes, OpenAI-compatible route, Python (`TextToSpeech`, `TTSSession`)/Node SDK surface, barge-in, token minting |
| `references/python-sdk.md` | Python SDK patterns and examples |
| `references/js-sdk.md` | JavaScript/TypeScript SDK patterns |
| `references/streaming.md` | Real-time/streaming STT: AssemblyAI-STT-3.7 realtime models (32 languages, `mode` presets, turn detection), v3 protocol and messages, `UpdateConfiguration`, diarization and `SpeakerRevision`, context carryover, voice focus, temp tokens, error codes |
| `references/dictation.md` | Dictation API: transcript + LLM rewrite in one call, `llm_instruction`, `stt_prompt`/`keyterms_prompt`, chunked upload while recording, pre-warming, error shapes, Python/Node SDK surface |
| `references/voice-agents.md` | LiveKit and Pipecat reference agents, STT and TTS setup for both, telephony, turn detection, latency optimization |
| `references/llm-gateway.md` | Applying LLMs to transcripts, tool calling, available models |
| `references/speech-understanding.md` | Translation, speaker identification, custom formatting, summarization, action items (docs now group most transcript-analysis features here) |
| `references/audio-intelligence.md` | PII redaction, diarization, sentiment, entity detection, topics — docs re-homed these under Speech Understanding & Guardrails, but the top-level request params are unchanged |
| `references/api-reference.md` | Full parameter list, export endpoints, webhooks, upload, PII policies, Sync STT API, Dictation API |

## API Spec Source of Truth

https://github.com/AssemblyAI/assemblyai-api-spec
