# AssemblyAI REST API Reference

Base URL: `https://api.assemblyai.com`

All requests require the header `authorization: YOUR_API_KEY`.

---

## 1. File Upload

**`POST /v2/upload`**

Upload a local audio file to AssemblyAI's hosted storage.

- Content-Type: `application/octet-stream`
- Supports `transfer-encoding: chunked` for streaming uploads
- Returns: `{ "upload_url": "..." }`
- The returned `upload_url` is only accessible for transcription using the same API key project. Using a different project's key returns a **403** error.
- SDKs handle upload automatically when you pass a local file path to the transcription method.
- **Send the file as raw bytes.** With cURL use `--data-binary @file` (note the `@`). Using `-d`/`--data`, a JSON body, or a file-path *string* returns a successful `upload_url` but then fails downstream at transcription with `Transcoding failed. File type application/json` (or `text/plain`). This silent split between a 200 on upload and a later transcription failure is a common gotcha.

---

## 2. Submit Transcription

**`POST /v2/transcript`**

Submit an audio file for transcription. Send a JSON body with the parameters below.

### Parameter Table

| Parameter | Type | Description |
|---|---|---|
| `audio_url` | string | **Required.** URL of the audio file to transcribe. Can be a public URL or an `upload_url` from the upload endpoint. |
| `speech_models` | array | **Always set it:** `["assemblyai-stt-3-7"]`, or `["assemblyai-stt-3-7", "universal-2"]` for apps that need languages outside 3.7's 32 (3.7 takes priority wherever it appears in the list). Check the live docs first (see "Current speech models" in `SKILL.md`). When omitted, the account's default model applies. `universal-3-5-pro` and `universal-3-pro` are **deprecated**. The `speech_model_used` response field reports which model actually ran. |
| `prompt` | string | A contextual *description* of the audio (domain → scenario → full detail), **not** formatting/behavioral instructions (those are ignored). **Complementary with `keyterms_prompt`** — both can be set together. |
| `keyterms_prompt` | array | List of key terms/phrases (strings) to boost recognition accuracy — up to **1000** terms for AssemblyAI-STT-3.7, **200** for Universal-2, max **6 words per phrase**. **Complementary with `prompt`** — both can be set together. |
| `language_code` | string | Language code (e.g., `"en_us"`, `"es"`, `"fr"`). Defaults to `"en_us"`. |
| `language_detection` | boolean | Enable automatic language detection. Default `false`. On its own, AssemblyAI-STT-3.7 never falls back to Universal-2 for a detected language it doesn't support; use `speech_models: ["assemblyai-stt-3-7", "universal-2"]` for full 99-language coverage. |
| `language_detection_options` | object | Options for language detection: `expected_languages` (array of language codes), `fallback_language` (string), `code_switching` (boolean, Universal-2 only), `code_switching_confidence_threshold` (float, default 0.3). |
| `language_confidence_threshold` | float | Minimum confidence threshold for language detection (0-1). |
| `speaker_labels` | boolean | Enable speaker diarization. Default `false`. |
| `sentiment_analysis` | boolean | Enable sentiment analysis on each sentence. Default `false`. |
| `entity_detection` | boolean | Enable entity detection. Default `false`. |
| `auto_chapters` | boolean | **Deprecated; don't use.** Use Speech Understanding `summarization` (topic sections with headlines and timestamps; see `speech-understanding.md`) instead. |
| `iab_categories` | boolean | Enable IAB content category detection. Default `false`. |
| `content_safety` | boolean | Enable content safety detection. Default `false`. |
| `content_safety_confidence` | integer | Minimum confidence threshold (25-100) for content safety labels. |
| `summarization` | boolean | **Deprecated; don't use.** Use Speech Understanding `summarization`/`action_items` (see `speech-understanding.md`) or the LLM Gateway instead. |
| `summary_model` | string | **Deprecated.** Model for summarization. |
| `summary_type` | string | **Deprecated.** Type of summary. |
| `redact_pii` | boolean | Enable PII redaction. Default `false`. |
| `redact_pii_policies` | array | List of PII policies to redact (see PII Policies section). |
| `redact_pii_sub` | string | Substitution type: `"hash"` (default) or `"entity_name"`. |
| `redact_pii_audio` | boolean | Generate a redacted audio file. Default `false`. |
| `redact_pii_audio_quality` | string | Quality of redacted audio: `"mp3"` or `"wav"`. |
| `redact_pii_audio_options` | object | `override_audio_redaction_method: "silence"` replaces PII with silence instead of default beep. `return_redacted_no_speech_audio: true` also redacts non-speech segments. |
| `redact_pii_return_unredacted` | boolean | When `true`, returns the original unredacted transcript alongside the redacted one in a single request. Response then includes `unredacted_text`, `unredacted_words`, and `unredacted_utterances`. Default `false`. |
| `redact_static_entities` | object | Literal find-and-replace redaction layered on top of standard PII redaction. Maps a custom label to a list of exact terms, e.g. `{"INTERNAL_TOOL": ["Bearclaw", "Cubclaw"]}`. Requires `redact_pii: true` (else 400); matched terms are also redacted in audio when `redact_pii_audio` is on. |
| `filter_profanity` | boolean | Filter profanity from transcript text. Default `false`. |
| `disfluencies` | boolean | Include disfluencies (um, uh, etc.) in transcript. Default depends on the model: `true` whenever `assemblyai-stt-3-7` is in `speech_models` or runs as the default, `false` on Universal-2. On 3.7, `true` also keeps repetitions, stutters, and false starts. |
| `multichannel` | boolean | Enable multichannel transcription. Default `false`. |
| `custom_spelling` | array | Array of custom spelling rules. See Custom Spelling section. |
| `webhook_url` | string | URL to receive a webhook when transcription completes. |
| `webhook_auth_header_name` | string | Custom header name for webhook authentication. |
| `webhook_auth_header_value` | string | Custom header value for webhook authentication. |
| `auto_highlights` | boolean | Enable key phrase detection. Default `false`. |
| `speech_understanding` | object | Enable Speech Understanding inline. Features nest under `speech_understanding.request` (the `request` wrapper is required): `translation`, `speaker_identification`, `custom_formatting`, `summarization`, and/or `action_items`. See `speech-understanding.md`. |
| `speakers_expected` | integer | Hint for number of speakers (diarization). Deprecated in favor of `speaker_options`. |
| `speaker_options` | object | Diarization options: `min_speakers_expected` (int, default 1), `max_speakers_expected` (int). |
| `temperature` | float | 0–1. Controls randomness. |
| `domain` | string | Domain-specific model variant. `"medical-v1"` enables Medical Mode (EN, ES, DE, FR). Supported on AssemblyAI-STT-3.7 and Universal-2. |
| `remove_audio_tags` | string | Remove inline annotations from the transcript. `"all"` removes all (audio event markers and speaker cues); `"speaker"` removes only speaker cues while keeping other annotations. Not for Universal-2. |
| `language_codes` | array | Restrict transcription to known languages. On AssemblyAI-STT-3.7, any number of its languages (English not required; `["es"]` behaves like `language_code: "es"`). On Universal-2, at most two, one of them `"en"`. Can't be combined with `language_code` or `language_detection`. |
| `audio_start_from` | integer | Start transcription from this time offset, in **milliseconds**. |
| `audio_end_at` | integer | End transcription at this time offset, in **milliseconds**. |
| `speech_threshold` | float | Confidence threshold (0-1) for filtering low-confidence speech. Requires at least **30 seconds** of audio. |

---

## 3. Poll for Result

**`GET /v2/transcript/{id}`**

Poll this endpoint until the response `status` field is `completed` or `error`.

- `status: "queued"` — waiting in queue
- `status: "processing"` — currently being transcribed
- `status: "completed"` — transcription finished; full result available
- `status: "error"` — transcription failed; check `error` field for details

### HTTP Rate Limit

The async REST API allows **20,000 HTTP requests per 5-minute window**, counted across submissions (`POST /v2/transcript`) **and** polling (`GET /v2/transcript/{id}`) combined. Exceeding it returns **403**. Tight polling loops over many concurrent jobs are the usual cause — prefer webhooks (`webhook_url`) over polling, or widen and jitter your polling interval. (Separately, parallel in-flight transcriptions are capped at 200+ for paid accounts; jobs beyond that queue rather than erroring.)

### Response `metadata`

The transcript response may include an optional `metadata` object with additional information about how the request was processed. The field is **omitted entirely** when there is nothing to report.

```json
{
  "id": "...",
  "status": "completed",
  "text": "...",
  "metadata": {
    "domain_used": null,
    "warnings": [
      { "message": "<description of what was skipped or rerouted>" }
    ]
  }
}
```

- `metadata.domain_used` — the domain-specific model that was applied (e.g. `"medical-v1"` for Medical Mode), or `null` if none was used. Always present when `metadata` is present.
- `metadata.warnings` — array of `{message}` objects describing issues encountered during processing — e.g. an audio language that the requested model can't handle (and was routed to a fallback model), or Medical Mode skipped for an unsupported language. The field is **omitted** when there are no warnings.

Check `metadata.warnings` after every transcription to catch silent fallbacks (model routing, or Medical Mode requested but not applied because the language wasn't supported — the request still completes and is NOT charged for Medical Mode). Separately, the top-level `speech_model_used` field always reports which model actually ran.

---

## 4. Export Endpoints

### SRT Subtitles

**`GET /v2/transcript/{id}/srt`**

Returns subtitles in SRT format. Optional query parameter:

- `chars_per_caption` (integer) — maximum characters per caption line

### WebVTT Subtitles

**`GET /v2/transcript/{id}/vtt`**

Returns subtitles in WebVTT format. Optional query parameter:

- `chars_per_caption` (integer) — maximum characters per caption line

### Sentences

**`GET /v2/transcript/{id}/sentences`**

Returns a sentence-level breakdown of the transcript with timestamps.

### Paragraphs

**`GET /v2/transcript/{id}/paragraphs`**

Returns a paragraph-level breakdown of the transcript with timestamps.

---

## 5. Word Search

**`GET /v2/transcript/{id}/word-search?words=word1,word2`**

Search for specific words in the transcript. Returns matches with timestamps and match counts.

---

## 6. List Transcripts

**`GET /v2/transcript`**

Returns a paginated list of transcripts. Supports pagination query parameters (`limit`, `after_id`, `before_id`, `status`, etc.).

---

## 7. Delete Transcript

**`DELETE /v2/transcript/{id}`**

Permanently deletes a transcript and its associated data.

---

## 8. Webhooks

Set `webhook_url` in the transcript request body to receive a POST notification when transcription completes.

### Requirements

- The webhook endpoint **must return a 2xx status** within **10 seconds**.
- AssemblyAI retries up to **10 times** on failure.
- A **4xx** response stops retries immediately.

### IP Allowlisting

If your firewall requires IP allowlisting:

- **US region:** `44.238.19.20`
- **EU region:** `54.220.25.36`

### Custom Authentication

Use `webhook_auth_header_name` and `webhook_auth_header_value` in the transcript request to include a custom authentication header on webhook requests.

### Metadata via Query Parameters

You can append metadata as query parameters on the `webhook_url` (e.g., `https://example.com/hook?user_id=123&job_id=abc`). These are passed through on the webhook POST.

---

## 9. Custom Spelling

Use `custom_spelling` to correct domain-specific terms or names in the transcript.

```json
{
  "custom_spelling": [
    { "from": ["goethe", "gothe"], "to": "Goethe" },
    { "from": ["biolojee"], "to": "Biology" }
  ]
}
```

Rules:

- `to` is **case-sensitive** (the replacement preserves the casing you specify).
- `from` is **case-insensitive**.
- `to` must be a **single word**.

---

## 10. Multichannel Transcription

Set `multichannel: true` to transcribe each audio channel independently.

- The response includes an `audio_channels` field with the detected channel count.
- Speaker labels use per-channel diarization with the format `{channel}{speaker}` (e.g., `"1A"`, `"1B"`, `"2A"`).
- Adds approximately **25% additional processing time**.

---

## 11. Code Switching

Code switching allows transcription of audio that switches between multiple languages.

### AssemblyAI-STT-3.7

Code-switching across its 32 languages is native — no configuration required. To limit it to a known set, use `language_codes` (any number of 3.7's languages; can't be combined with `language_code` or `language_detection`). Optionally set `language_detection: true` to have the detected language reported, and mention the languages in the contextual `prompt` (e.g., "The speaker switches between English and Spanish") to reinforce steering.

### Universal-2

`code_switching` and `code_switching_confidence_threshold` in `language_detection_options` apply only when Universal-2 transcribes the audio; they have no effect on AssemblyAI-STT-3.7. They matter in a 99-language setup where Universal-2 handles the languages 3.7 doesn't support:

```json
{
  "speech_models": ["assemblyai-stt-3-7", "universal-2"],
  "language_detection": true,
  "language_detection_options": {
    "code_switching": true,
    "code_switching_confidence_threshold": 0.3
  }
}
```

---

## 12. Language Detection

Set `language_detection: true` to automatically detect the spoken language. With `speech_models: ["assemblyai-stt-3-7"]`, AssemblyAI-STT-3.7 transcribes every file and doesn't fall back for languages outside its 32; set `speech_models: ["assemblyai-stt-3-7", "universal-2"]` when the audio can be in any of Universal-2's 99 languages.

### Options

Use `language_detection_options` to refine detection:

- `expected_languages` (array) — restrict detection to specific language codes
- `fallback_language` (string) — fallback language code if detection fails
- `localization` (array, added July 2026) — apply regional English spelling: only `en_au` and `en_uk` are accepted (anything else is a 400; max one locale per base language)

### Response Fields

- `language_code` — detected language; when `localization` matched, this surfaces the applied locale (e.g. `en_au`)
- `language_confidence` — confidence score
- `speech_model_used` — which speech model was applied

### Requirements

- Minimum **15 seconds** of spoken audio required.
- **15-90 seconds** of audio improves detection accuracy.

---

## 13. PII Policies

Full list of supported PII policy values for `redact_pii_policies`:

`account_number`, `banking_information`, `blood_type`, `credit_card_cvv`, `credit_card_expiration`, `credit_card_number`, `date`, `date_interval`, `date_of_birth`, `drivers_license`, `drug`, `duration`, `email_address`, `event`, `filename`, `gender`, `gender_sexuality`, `healthcare_number`, `injury`, `ip_address`, `language`, `location`, `location_address`, `location_address_street`, `location_city`, `location_coordinate`, `location_country`, `location_state`, `location_zip`, `marital_status`, `medical_condition`, `medical_process`, `money_amount`, `nationality`, `number_sequence`, `occupation`, `organization`, `organization_medical_facility`, `passport_number`, `password`, `person_age`, `person_name`, `phone_number`, `physical_attribute`, `political_affiliation`, `religion`, `sexuality`, `statistics`, `time`, `url`, `us_social_security_number`, `username`, `vehicle_id`, `zodiac_sign`

The granular `location_*` policies (July 2026) behave hierarchically: a full contiguous spoken address is redacted as a **single `location_address` span**, while standalone fragments ("I live in Denver") are tagged with their subtype (`location_city`).

---

## 14. Data Retention & Compliance

### Retention Policies

- **Streaming (real-time):** Zero data retention when opted out of training data usage.
- **Async transcription with TTL:** Audio files are deleted after **3 days**. Transcript data deletion starts at **1 hour**.

### Certifications

- SOC 2 Type 1 and Type 2 certified.

### Encryption

- **At rest:** AES-128/256 encryption.
- **In transit:** TLS 1.2+ encryption.

---

## 15. cURL Examples

### Upload, Transcribe, and Poll

```bash
# Step 1: Upload audio file
UPLOAD_RESPONSE=$(curl -s -X POST "https://api.assemblyai.com/v2/upload" \
  -H "authorization: YOUR_API_KEY" \
  -H "content-type: application/octet-stream" \
  --data-binary @audio.mp3)

UPLOAD_URL=$(echo "$UPLOAD_RESPONSE" | jq -r '.upload_url')
echo "Upload URL: $UPLOAD_URL"

# Step 2: Submit transcription
TRANSCRIPT_RESPONSE=$(curl -s -X POST "https://api.assemblyai.com/v2/transcript" \
  -H "authorization: YOUR_API_KEY" \
  -H "content-type: application/json" \
  -d "{\"audio_url\": \"$UPLOAD_URL\", \"speech_models\": [\"assemblyai-stt-3-7\"]}")

TRANSCRIPT_ID=$(echo "$TRANSCRIPT_RESPONSE" | jq -r '.id')
echo "Transcript ID: $TRANSCRIPT_ID"

# Step 3: Poll until completed
while true; do
  RESULT=$(curl -s -X GET "https://api.assemblyai.com/v2/transcript/$TRANSCRIPT_ID" \
    -H "authorization: YOUR_API_KEY")
  STATUS=$(echo "$RESULT" | jq -r '.status')
  echo "Status: $STATUS"

  if [ "$STATUS" = "completed" ]; then
    echo "$RESULT" | jq -r '.text'
    break
  elif [ "$STATUS" = "error" ]; then
    echo "Error: $(echo "$RESULT" | jq -r '.error')"
    break
  fi

  sleep 5
done
```

### With Speaker Labels and PII Redaction

```bash
curl -s -X POST "https://api.assemblyai.com/v2/transcript" \
  -H "authorization: YOUR_API_KEY" \
  -H "content-type: application/json" \
  -d '{
    "audio_url": "https://example.com/audio.mp3",
    "speech_models": ["assemblyai-stt-3-7"],
    "speaker_labels": true,
    "redact_pii": true,
    "redact_pii_policies": [
      "person_name",
      "phone_number",
      "email_address",
      "us_social_security_number",
      "credit_card_number"
    ],
    "redact_pii_sub": "entity_name"
  }'
```

---

## 16. Sync STT API (Short-Form Audio)

A separate **synchronous** endpoint for clips between **80ms and 20 minutes** (120s through the SDKs, see Audio Requirements) — submit audio and receive the transcript in a single request/response, with no polling, no transcript ID, and no upload step. Distinct service from the async REST API above.

### Endpoint

```
POST https://sync.assemblyai.com/v1/transcribe
```

Routes are versioned as of July 2026 — the unprefixed `/transcribe` still works for legacy clients, but new code should use `/v1/`.

- `sync.assemblyai.com` — global default (routes to nearest region)
- `sync.us.assemblyai.com` — US residency (us-west-2, us-east-1)
- `sync.eu.assemblyai.com` — EU residency (eu-north-1)

**Pre-warming:** `GET https://sync.assemblyai.com/v1/warm` establishes the connection ahead of the first real request (returns `200 {"warm":"toasty"}`). Python SDK: `SyncTranscriber.warm()` + `aai.settings.keepalive_expiry`; the Node SDK also ships `SyncTranscriber`.

### Headers

| Header | Required | Notes |
|--------|----------|-------|
| `Authorization` | Yes | `YOUR_API_KEY` — `Bearer ` prefix is *optionally* accepted here. Alternatively pass `?token=YOUR_API_KEY`. |
| `X-AAI-Model` | Yes | Use **`universal-3-6-pro`**. `universal-3-5-pro` is retired for Sync: requests that name it, or its legacy aliases `u3-sync-pro` and `u3-pro`, route to `universal-3-6-pro`. |

### Request Body (`multipart/form-data`)

| Part | Content-Type | Notes |
|------|-------------|-------|
| `audio` | `audio/wav` or `audio/pcm`; on `/v1/transcribe` also `audio/aac`, `audio/mpeg` (MP3), `audio/mp4` (M4A), `audio/ogg` (Ogg/Opus), `audio/flac` or `audio/webm` | **Required.** Raw audio bytes. For raw PCM use S16LE little-endian. |
| `config` | `application/json` | Config object (below). Optional on `/v1/transcribe`. On `/v1/transcribe/live`, required and sent before `audio`; `{}` for no options. |

`config` fields:

| Field | Type | Notes |
|-------|------|-------|
| `prompt` | string | Contextual *description* of the audio (domain/scenario/details), prepended to the model's built-in transcription prompt. Max **6000** chars. Default applied when omitted. Like the async/streaming `prompt`, it carries context — not formatting/behavioral instructions. |
| `keyterms_prompt` | string[] | Keyterms that bias the decoder. Max **100 terms** and **8000** chars total. **Renamed from `word_boost` in July 2026** — the aliases `word_boost` and `keyterms` are still accepted. |
| `conversation_context` | string \| string[] | Prior turns from the same conversation in chronological order (oldest first, most recent last). Supplies the preceding dialogue as context for greater continuity across a multi-turn conversation (e.g. a user talking with a voice agent). A single string is treated as one turn. Oldest turns dropped first when over the context-window limit. |
| `language_codes` | string[] \| string | Language(s) of the audio as ISO 639-1 codes (singular `language_code` also accepted). Steers the default transcription prompt toward the named language(s). Applies alongside a custom `prompt`. No steering when omitted. One of: en, es, de, fr, it, pt, tr, nl, sv, no, da, fi, hi, vi, ar, he, ja, ur, zh, ko, ca, gl, ru, ro, et, fa, yue, af, mr, zu, xh, nn, en_au, en_uk. |
| `timestamps` | boolean | Default `false`. Opt-in per-word `start`/`end` (integer ms) via forced alignment. Works for all request languages; timestamps are **omitted** (never estimated) if the aligner is unavailable. |
| `sample_rate` | integer | Required for `audio/pcm`. One of 8000, 16000, 22050, 24000, 32000, 44100, 48000. WAV reads it from the header. |
| `channels` | integer | Required for `audio/pcm`. `1` or `2` (stereo down-mixed to mono internally). |

`prompt` and `keyterms_prompt` can both be set in the same `config` part. **Unknown `config` fields are rejected with a 400** — don't pass async-API params here.

### Response

```json
{
  "text": "Hi, I'm calling about my Best Buy order...",
  "words": [
    { "text": "Hi",  "start": 0,   "end": 200, "confidence": 0.91 }
  ],
  "confidence": 0.87,
  "audio_duration_ms": 101567,
  "session_id": "eb92c4ff-4bbb-429f-9b99-7279d7fe738f",
  "request_time_ms": 143
}
```

Word `start` / `end` (integer **milliseconds** — same field names as the async API) appear **only when `timestamps: true`** is set in `config`; otherwise `words[]` carries `text` + `confidence` only. Note the clip-level durations carry the `_ms` suffix. Include `session_id` in support requests.

### Audio Requirements

| Constraint | Value |
|------------|-------|
| Duration | 80ms – 20 minutes on `/v1/transcribe`; at most 120s on `/v1/transcribe/live` |
| Max file size | 256 MB |
| Sample width (WAV and PCM) | 16-bit only |
| Channels (WAV and PCM) | Mono or stereo (stereo down-mixed) |
| Sample rates (WAV and PCM) | 8000, 16000, 22050, 24000, 32000, 44100, 48000 Hz |
| Formats | `/v1/transcribe`: WAV, raw PCM S16LE, AAC, MP3, M4A, Ogg/Opus, FLAC or WebM. `/v1/transcribe/live`: WAV or raw PCM only |

The Python and Node SDKs send every request, `transcribe()` included, to `/v1/transcribe/live`, so their limit is 120s of WAV or PCM. For a longer or compressed clip, post it to `/v1/transcribe` over HTTP.

### Error Codes

Every error is `application/problem+json`: `{"status": 413, "title": "Audio Too Large", "detail": "..."}`. Branch on `title`. The SDKs raise `SyncTranscriptError` with the title in snake case as the code (`error_code` in Python, `errorCode` in Node), such as `audio_too_large`.

| HTTP | `title` | Cause |
|------|---------|-------|
| 400 | `Bad Audio` | Malformed WAV, misaligned PCM, or missing `sample_rate`/`channels` for PCM |
| 400 | `Audio Too Short` | Audio below 80ms on `/v1/transcribe` |
| 400 | `Bad Request` | Missing `audio` part, invalid config JSON, or field limits exceeded |
| 401 | `Unauthorized` | Missing or invalid API key |
| 413 | `Audio Too Large` | Duration > 20 minutes on `/v1/transcribe` or > 120s on `/v1/transcribe/live`, or file > 256 MB |
| 415 | `Unsupported Media Type` | Unsupported format, non-16-bit audio, or unsupported sample rate |
| 429 | `Too Many Requests` | Rate limit exceeded — retry after `Retry-After` header |
| 503 | `Capacity Exceeded` / `Service Unavailable` | At concurrency cap, or model cold-starting — retry after `Retry-After` |
| 504 | `Inference Timeout` | Exceeded the per-request deadline: **30s** on `/v1/transcribe`, 300s on `/v1/transcribe/live` |
| 500 | `Inference Error` | Internal model error |

### Example

```bash
curl -X POST https://sync.assemblyai.com/v1/transcribe \
  -H 'Authorization: YOUR_API_KEY' \
  -H 'X-AAI-Model: universal-3-6-pro' \
  -F 'audio=@sample.wav;type=audio/wav' \
  -F 'config={"prompt":"Customer voice message about an online order.","keyterms_prompt":["AssemblyAI"],"timestamps":true};type=application/json'
```

When to use: short pre-recorded clips needing an immediate response (voice messages, short call recordings, externally-segmented voice-agent utterances). For audio > 20 minutes use the async REST API; for live mic audio use Streaming. For a cleaned-up/reshaped version of the utterance alongside the verbatim transcript, use the Dictation API (§17).

## 17. Dictation API (Short-Form Dictation, Transcript + Rewrite)

A **separate service** from Sync STT (§16) with its own hostname and request shape: spoken audio in, the **verbatim transcript plus an LLM-rewritten, send-ready version** out, in a single request/response. Cleanup runs by default (filler removed, self-corrections resolved, punctuation/capitalization applied); `llm_instruction` asks for a different shape. Runs on Universal-3.6 Pro, 32 languages. Full guidance in `references/dictation.md`.

### Endpoint

```
POST https://dictation.assemblyai.com/v1/transcribe/live
POST https://dictation.assemblyai.com/v1/transcribe
```

- `/v1/transcribe/live` (`/live` below) takes audio while it is still being recorded. The SDKs always use it.
- `/v1/transcribe` takes a finished recording, over HTTP only. Use it for compressed audio or anything longer than 120s. Same `config` fields and response.

Hosts:

- `dictation.assemblyai.com` — global default (routes to nearest US or EU region)
- `dictation.us.assemblyai.com` — US residency (us-east-1, us-east-2, us-west-1, us-west-2)
- `dictation.eu.assemblyai.com` — EU residency (eu-central-1, eu-north-1, eu-south-1, eu-south-2, eu-west-1, eu-west-3)

`/v1/transcribe/stream` is the path `/v1/transcribe/live` shipped under and still works. No URL ingestion, no upload step, no job ID, no polling.

**Pre-warming:** `GET https://dictation.assemblyai.com/warm` (unauthenticated; `/v1/warm` also works — the SDKs use it) returns `200 {"warm":"toasty"}` and leaves a connection in your client's pool. Per host, per client, shortly before the request.

### Headers

| Header | Required | Notes |
|--------|----------|-------|
| `Authorization` | Yes | `YOUR_API_KEY` — raw key, **no Bearer prefix**. Missing → `401 "Missing Authorization header"`; invalid → `401 "Invalid API key"`. |

No model header — unlike Sync STT there is no `X-AAI-Model`.

### Request Body (`multipart/form-data`)

| Part | Content-Type | Notes |
|------|-------------|-------|
| `config` | `application/json` | JSON object; `{}` for defaults (including the default rewrite). **On `/v1/transcribe/live`, required and must be the first part**: the server starts transcribing as audio arrives and cannot start without it — audio-first or no config → `400`. On `/v1/transcribe`, optional and in either order. |
| `audio` | `audio/wav` or `audio/pcm`; on `/v1/transcribe` also `audio/aac`, `audio/mpeg` (MP3), `audio/mp4` (M4A), `audio/ogg` (Ogg/Opus), `audio/flac` or `audio/webm` | **Required.** On `/v1/transcribe/live`, may be uploaded in chunks as captured; compressed formats → `415`. |

`config` fields — **exactly these**; an unknown field is rejected with `400`, not ignored:

| Field | Type | Notes |
|-------|------|-------|
| `sample_rate` | integer | Hz (e.g. `16000`). **Required for `audio/pcm`**, ignored for WAV. |
| `channels` | integer | **Required for `audio/pcm`**, ignored for WAV. |
| `language_codes` | string[] | Always a list. No steering when omitted. 32 codes: en, es, de, fr, it, pt, tr, nl, sv, no, da, fi, hi, vi, ar, he, ja, ur, zh, ko, ca, gl, ru, ro, et, fa, yue, af, mr, zu, xh, nn. Other → `400` (the `detail` lists the set). |
| `stt_prompt` | string | ≤**6000** chars. Contextual *description* of the audio, prepended to the built-in transcription prompt. Alias `prompt`; sending both → `400`. |
| `keyterms_prompt` | string[] | ≤**100 terms / 8000 chars** total. Exact strings to bias toward. Aliases `keyterms` / `word_boost` accepted — send only one of the three or `400`. |
| `llm_instruction` | string \| null | ≤**2048** chars. Plain-English rewrite task; **replaces** the default cleanup. Omit or `null` to keep the default. Describe only the transformation — output-format / "don't answer the text" / "leave clean input alone" rules are enforced server-side. |
| `rewrite_mode` | string | `"smart"` (default) or `"fast"` (lighter cleanup, lowest latency). |
| `llm` | object | Your own LLM Gateway chat completions request for the rewrite, instead of `llm_instruction`; sending both → `400`. See `references/dictation.md`. |

There is **no** `model`, `timestamps`, `conversation_context`, `speaker_labels`, or `redact_pii`.

### Response

```json
{
  "text": "Um, patient presents with, uh, a persistent cough for about two weeks.",
  "words": [{ "text": "Um", "confidence": 0.82 }, { "text": "patient", "confidence": 0.97 }],
  "confidence": 0.94,
  "llm_response": "Patient presents with a persistent cough for about two weeks.",
  "llm_error": null,
  "audio_duration_ms": 5120,
  "session_id": "eb92c4ff-4bbb-429f-9b99-7279d7fe738f",
  "request_time_ms": 812.4,
  "sync_time_ms": 430.1,
  "auth_time_ms": 24.6
}
```

- `text` is **always the verbatim transcript**, never touched by the LLM; the rewrite is in `llm_response`.
- `words[]` carries `text` + `confidence` only — **no `start`/`end`** (Dictation has no `timestamps` option).
- **The rewrite is best-effort.** On failure the call is still `200` with `llm_response: null` and `llm_error` saying why (`"timeout"`, `"error"`, `"truncated"` and others; full list in `references/dictation.md`). Fall back to `text`; never treat non-null `llm_error` as a failed request. SDKs derive `final_text` = `llm_response ?? text`.
- `sync_time_ms` and `auth_time_ms` are portions of `request_time_ms`. Include `session_id` in support requests.

### Audio Requirements

| Constraint | `/v1/transcribe/live` (HTTP and SDKs) | `/v1/transcribe` (HTTP) |
|------------|-------|-------|
| Duration | ≤120 s | 80 ms – 20 minutes |
| Max size | 256 MB | 256 MB |
| Sample width (WAV and PCM) | 16-bit only | 16-bit only |
| Formats | WAV or raw PCM S16LE; compressed formats rejected (`415`) | WAV, raw PCM S16LE, AAC, MP3, M4A, Ogg/Opus, FLAC or WebM |

### Error Codes

Two body shapes: `{status, title, detail}` and `{error, error_code}`. Read `detail`, fall back to `error`.

| HTTP | Shape | Cause |
|------|-------|-------|
| 400 | `error`/`error_code` | Missing/empty `audio`; on `/live`, missing `config` or `config` after `audio`; `config` not valid JSON; body not multipart; a Dictation-specific field such as `stt_prompt` fails validation |
| 400 | `status`/`title`/`detail` | A transcription field in `config` fails validation: unknown field, value out of range, over a length cap, unsupported language code. On `/v1/transcribe`, also audio under 80 ms or that can't be decoded |
| 401 | `status`/`title`/`detail` | Missing `Authorization` header or invalid key |
| 413 | `error`/`error_code` | `/live`: audio passed 120s or the size cap (`audio_too_large`; can arrive **mid-upload**). Send the whole recording to `/v1/transcribe` |
| 413 | `status`/`title`/`detail` | `/v1/transcribe`: audio longer than 20 minutes |
| 415 | `status`/`title`/`detail` | Format not accepted: on `/live`, anything but `audio/wav` / `audio/pcm` |
| 429 | `status`/`title`/`detail` | Rate limited — back off, honor `Retry-After` |
| 502 / 504 | `error`/`error_code` | Transcription upstream unavailable (`upstream_error`) / timed out (`upstream_timeout`) — retry once, then surface |
| 503 | `error`/`error_code` | At capacity (`capacity_exceeded`) — back off; `/live` sends no `Retry-After` |

On `/v1/transcribe`, 503 and 504 can also use the `status`/`title`/`detail` shape. Set the client timeout to 90s. A chunked body cannot be replayed — keep the audio in memory to retry.

### Example

```bash
curl -X POST https://dictation.assemblyai.com/v1/transcribe/live \
  -H 'Authorization: YOUR_API_KEY' \
  -F 'config={"stt_prompt": "A doctor dictating a patient visit note.", "keyterms_prompt": ["amoxicillin", "lisinopril", "metoprolol"], "llm_instruction": "Remove filler words and rewrite as a concise clinical chart note."};type=application/json' \
  -F 'audio=@sample.wav;type=audio/wav'
```

**SDKs:** `DictationTranscriber` / `AsyncDictationTranscriber` in Python ≥1.5.2 (`assemblyai.dictation.v1`; `aai.settings.dictation_base_url` for residency) and `client.dictation` in Node ≥4.40.0 (`dictationBaseUrl` client option). Install the latest releases; on an older SDK, call over HTTP. See `references/dictation.md`.

## 18. Text-to-Speech API (Speech Synthesis)

A dedicated REST and WebSocket service converting text into audio, with voice catalog voices (recommended voice: `aai-montgomery`) and cloned voices, in 25 languages on the default model, `assemblyai-tts-1-1` (`assemblyai-tts-1` speaks six of them).

| Endpoint | Host | Notes |
|----------|------|-------|
| `POST /v1/speech` | `https://tts.us.assemblyai.com` (US) / `https://tts.eu.assemblyai.com` (EU) | Buffered (`"stream": false`) or chunked HTTP streaming (`"stream": true`) |
| `WSS /v1/ws` | `wss://tts.us.assemblyai.com/v1/ws` (US) / `wss://tts.eu.assemblyai.com/v1/ws` (EU) | Full-duplex WebSocket session |

### Synthesize speech (`POST /v1/speech`)

```bash
curl -X POST https://tts.us.assemblyai.com/v1/speech \
  -H "Authorization: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "text": "Hello from AssemblyAI Text-to-Speech.",
    "voice_id": "aai-montgomery",
    "stream": false,
    "container": "wav",
    "sample_rate": 24000
  }' \
  --output sample.wav
```

- **Headers:** `Authorization: YOUR_API_KEY` (raw key). Browser clients mint a temporary token with `GET https://token.assemblyai.com/v1/token?product=tts&expires_in_seconds=60` and pass it to the WebSocket as `?token=`.
- **Body fields:** `text` (string, required), `voice_id` (string; leave it out for the language's default voice), `stream` (boolean, default `true`), `encoding` (`"pcm_s16le"`, `"pcm_mulaw"`, `"pcm_alaw"`, `"mp3"`), `container` (`"raw"`, `"wav"`), `sample_rate` (`8000`, `16000`, `22050`, `24000`, `44100`, `48000`), `bit_rate` (MP3 only: `32000`, `48000`, `64000`, `96000`, `128000`), `language` (full English name, such as `japanese`; 25 values listed in `references/text-to-speech.md`), `model_id` (default `assemblyai-tts-1-1`). `voice` is retired and refused (`422`). Default output is raw 16-bit PCM at 24 kHz with no header; set `container: "wav"` for a playable file.
- **Response metadata:** Returned in `X-TTS-*` headers: `X-Request-Id`, `X-TTS-Region`, `X-TTS-Model`, `X-TTS-Voice-Id`, `X-TTS-Language`, `X-TTS-Encoding`, `X-TTS-Sample-Rate`, `X-TTS-Container`, `X-TTS-Billed-Characters`, `X-TTS-Audio-Duration-Ms` (buffered only), `X-TTS-Unknown-Params`.
- See `references/text-to-speech.md` for full voice lists, WebSocket protocol details, token minting, and error handling.
