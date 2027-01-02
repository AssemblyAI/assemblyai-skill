# AssemblyAI Python SDK Reference

## Installation

```bash
pip install -U assemblyai
```

**Use the latest release** (1.11.1 as of Dec 15, 2026) rather than pinning an older one.

Anything below **1.8.2** has no `TextToSpeech` or `TTSSession`, and anything below **1.5.2** has no `DictationTranscriber` — check `pip show assemblyai` before writing code against them in an existing project.

Notable additions since 1.1.0, newest first:

| Version | Change |
|---------|--------|
| 1.10.15 | `assemblyai-tts-1-1` and its 25 languages documented in `TTSConfig` (any release with TTS can use the model) |
| 1.10.13 | Typed Speech Understanding `action_items` request and response |
| 1.10.1 | `assemblyai-stt-3-7-realtime-agent` and `assemblyai-stt-3-7-realtime` added to the streaming `SpeechModel` enum (older releases reject them with a `ValidationError`) |
| 1.8.2 | **Text-to-Speech (TTS) API** (§13): `TextToSpeech`, `AsyncTextToSpeech`, `TTSSession`, `AsyncTTSSession`, `TTSConfig`, `TTSContainer`, `TTSEncoding`, `TTSError`, `settings.tts_base_url` |
| 1.6.5 | Typed Speech Understanding `summarization` in `TranscriptionConfig` (`SummarizationRequest`, `SummarizationResponse`) |
| 1.6.4 | Dictation `rewrite_mode` (`"fast"` / `"smart"`) in `DictationConfig` |
| 1.6.1 | Streaming `speaker_labels_revision_interval_ms` (mid-session `SpeakerRevision` messages); `LLMGateway` / `AsyncLLMGateway` client module |
| 1.5.5 | Opt-in `acknowledge_silence` streaming param: a `RealTimeEvents.Silence` event (`SilenceEvent` with `start_ms`, `end_ms`) about once per second while no speech is transcribed. Not in the public docs, and support varies by streaming model, so test it on yours before relying on it. Ranges can overlap audio already reported as speech, so trim them with a running maximum |
| 1.5.4 | Speech Understanding configurable through `TranscriptionConfig` |
| 1.5.2 | **Dictation API** (§12): `DictationTranscriber`, `AsyncDictationTranscriber`, `DictationConfig` (incl. `stt_prompt`), `DictationError`, `settings.dictation_base_url`; Sync STT streaming upload via `SyncTranscriber.transcribe_live()` / push-style `open_live()`; sync and dictation config caps raised to match the service |
| 1.3.0 | `short_file_diarization_method` on `SpeakerOptions`; `localization` on `language_detection_options`; PEP 561 `py.typed` marker |
| 1.1.0 | `universal-3-6-pro` added to the streaming `SpeechModel` enum (1.0.0 rejects it with a `ValidationError`) |

Most 0.x code runs on 1.x unchanged, but four things were removed or renamed in 1.0.0 (Aug 14, 2026) — see §15 for the full migration. 1.0.0 is the oldest release with the current API surface; anything on 0.x is a different SDK generation.

## Authentication

The SDK uses the `Authorization: KEY` header (no Bearer prefix). Three ways to supply the key, in precedence order:

```python
from assemblyai.prerecorded.v2 import Transcriber

# 1. Per client — preferred in 1.x. Accepted by every transcriber and by Client().
transcriber = Transcriber(api_key="YOUR_API_KEY")
```

```python
import assemblyai as aai

# 2. Process-wide global. Still supported, still the default for any client not given a key.
aai.settings.api_key = "YOUR_API_KEY"
transcriber = aai.Transcriber()
```

3. The `ASSEMBLYAI_API_KEY` environment variable, which `settings` reads automatically — no code needed.

`api_key=` wins over an explicitly passed `client=`: the transcriber derives its own client from a copy of that client's settings with the key replaced, leaving your client untouched. That makes per-tenant keys over a shared client configuration straightforward:

```python
from assemblyai import Client, Settings
from assemblyai.prerecorded.v2 import Transcriber

shared = Client(settings=Settings(api_key="TEAM_KEY", http_timeout=60.0))
per_tenant = Transcriber(client=shared, api_key="TENANT_KEY")  # keeps http_timeout=60.0
```

## Import Style

Each product lives in a versioned subpackage. New code should import from it — the path states which product and which API version you are pinned to:

| Product | Import |
|---------|--------|
| Pre-recorded / async | `from assemblyai.prerecorded.v2 import Transcriber, AsyncTranscriber, Transcript, TranscriptionConfig` |
| Sync STT (≤120s) | `from assemblyai.sync.v1 import SyncTranscriber, AsyncSyncTranscriber, SyncTranscriptionConfig` |
| Dictation (≤120s, transcript + rewrite; SDK ≥1.5.2) | `from assemblyai.dictation.v1 import DictationTranscriber, AsyncDictationTranscriber, DictationConfig, DictationError` |
| Text-to-Speech (SDK ≥1.8.2) | `from assemblyai.tts.v1 import TextToSpeech, AsyncTextToSpeech, TTSSession, AsyncTTSSession, TTSConfig, TTSContainer, TTSEncoding, TTSError` |
| Streaming / realtime | `from assemblyai.streaming.v3 import RealTimeTranscriber, RealTimeTranscriberOptions, RealTimeParameters` |

Cross-cutting names are **not** re-exported by the subpackages — import `TranscriptStatus`, `TranscriptError`, `Settings`, `Client`, `AsyncClient`, and the global `settings` from the top-level package. Mixing both styles in one file is normal and expected.

The top-level `aai.Transcriber` / `aai.SyncTranscriber` and the flat module paths (`assemblyai.transcriber`, `assemblyai.sync`, `assemblyai.sync_api`) still work and are not deprecated — the examples below use `import assemblyai as aai` where it reads better.

---

## 1. Basic Transcription

### From a URL

```python
from assemblyai import TranscriptStatus
from assemblyai.prerecorded.v2 import Transcriber, TranscriptionConfig

config = TranscriptionConfig(speech_models=["assemblyai-stt-3-7"])
transcriber = Transcriber(api_key="YOUR_API_KEY", config=config)
transcript = transcriber.transcribe("https://example.com/audio.mp3")

if transcript.status == TranscriptStatus.error:
    raise RuntimeError(f"Transcription failed: {transcript.error}")

print(transcript.text)
```

### From a local file

```python
import pathlib

transcript = transcriber.transcribe(pathlib.Path("/path/to/local/audio.mp3"))
```

The SDK automatically uploads the local file to AssemblyAI's servers before transcription. No separate upload step is needed. `transcribe()` accepts a `pathlib.Path`, a `str` path, a URL, raw `bytes`/`bytearray`, or an open binary file — no `str()` wrapping needed for a `Path`.

### Bounding the poll with `poll_timeout`

`transcribe()` polls until the transcript reaches a terminal status, which by default means forever. Give it a deadline so a stuck job cannot hang a request handler:

```python
from assemblyai import TranscriptError
from assemblyai.prerecorded.v2 import Transcriber, TranscriptionConfig

config = TranscriptionConfig(speech_models=["assemblyai-stt-3-7"])
transcriber = Transcriber(api_key="YOUR_API_KEY", config=config)

try:
    transcript = transcriber.transcribe(
        "https://example.com/audio.mp3",
        poll_timeout=300,
    )
except TranscriptError as error:
    # The job keeps processing server-side; the message carries the transcript id.
    print(f"still running: {error}")
```

Available on `Transcriber.transcribe`, `Transcriber.transcribe_async`, and `AsyncTranscriber.transcribe`; omit it to keep the unbounded behavior. Pick the transcript up later with `Transcript.get_by_id(transcript_id)`.

### Choosing the model

Set `speech_models` in every `TranscriptionConfig`. A config passed to `transcribe()` replaces the one on the `Transcriber`, so name the model in both. For the current model and the docs check, see "Current speech models" in `SKILL.md`. `transcript.json_response["speech_model_used"]` reports which model ran.

AssemblyAI-STT-3.7 covers 32 languages. Only for an app that needs others, add Universal-2, which takes the detected languages 3.7 doesn't support:

```python
config = aai.TranscriptionConfig(
    speech_models=["assemblyai-stt-3-7", "universal-2"],
    language_detection=True,
)

transcriber = aai.Transcriber(config=config)
transcript = transcriber.transcribe("https://example.com/audio.mp3")
print(transcript.text)
```

---

## 2. Error Handling

Always check `transcript.status` after transcription:

```python
transcript = transcriber.transcribe("https://example.com/audio.mp3")

if transcript.status == aai.TranscriptStatus.error:
    print(f"Transcription failed: {transcript.error}")
else:
    print(transcript.text)
```

---

## 3. Speaker Diarization

Enable speaker labels and iterate over utterances:

```python
config = aai.TranscriptionConfig(speech_models=["assemblyai-stt-3-7"], speaker_labels=True)

transcriber = aai.Transcriber(config=config)
transcript = transcriber.transcribe("https://example.com/audio.mp3")

for utterance in transcript.utterances:
    print(f"Speaker {utterance.speaker}: {utterance.text}")
```

---

## 4. PII Redaction

### Basic redaction

```python
config = aai.TranscriptionConfig(
    speech_models=["assemblyai-stt-3-7"],
    redact_pii=True,
    redact_pii_policies=[
        aai.PIIRedactionPolicy.person_name,
        aai.PIIRedactionPolicy.phone_number,
        aai.PIIRedactionPolicy.email_address,
        aai.PIIRedactionPolicy.credit_card_number,
        aai.PIIRedactionPolicy.us_social_security_number,
    ],
)

transcript = transcriber.transcribe("https://example.com/audio.mp3", config=config)
print(transcript.text)  # PII is replaced with ###
```

### Substitution policy

Control how redacted text appears:

```python
config = aai.TranscriptionConfig(
    speech_models=["assemblyai-stt-3-7"],
    redact_pii=True,
    redact_pii_policies=[
        aai.PIIRedactionPolicy.person_name,
    ],
    redact_pii_sub=aai.PIISubstitutionPolicy.hash,  # or .entity_name
)
```

### Redacted audio

Get a version of the audio with PII bleeped out:

```python
config = aai.TranscriptionConfig(
    speech_models=["assemblyai-stt-3-7"],
    redact_pii=True,
    redact_pii_audio=True,
    redact_pii_policies=[
        aai.PIIRedactionPolicy.person_name,
    ],
)

transcript = transcriber.transcribe("https://example.com/audio.mp3", config=config)
redacted_audio_url = transcript.get_redacted_audio_url()
```

---

## 5. Audio Intelligence

### Sentiment Analysis

```python
config = aai.TranscriptionConfig(speech_models=["assemblyai-stt-3-7"], sentiment_analysis=True)
transcript = transcriber.transcribe("https://example.com/audio.mp3", config=config)

for result in transcript.sentiment_analysis:
    print(f"{result.text} — {result.sentiment}")  # POSITIVE, NEGATIVE, NEUTRAL
```

### Entity Detection

```python
config = aai.TranscriptionConfig(speech_models=["assemblyai-stt-3-7"], entity_detection=True)
transcript = transcriber.transcribe("https://example.com/audio.mp3", config=config)

for entity in transcript.entities:
    print(f"{entity.text} ({entity.entity_type})")
```

### Chapters

The top-level `auto_chapters=True` param is **deprecated**. Use Speech Understanding `summarization` (see Summarization below) instead. It returns ordered topic sections, each with `start`, `end`, a `headline`, and the summary in `text` (`bullets` for the `bullets` type). Read `text` instead of `summary`, and `headline` instead of `gist`, which has no direct equivalent.

### IAB Categories (Topic Detection)

```python
config = aai.TranscriptionConfig(speech_models=["assemblyai-stt-3-7"], iab_categories=True)
transcript = transcriber.transcribe("https://example.com/audio.mp3", config=config)

for result in transcript.iab_categories.results:
    print(result.text)
    for label in result.labels:
        print(f"  {label.label} ({label.relevance:.2f})")
```

### Content Safety Detection

```python
config = aai.TranscriptionConfig(speech_models=["assemblyai-stt-3-7"], content_safety=True)
transcript = transcriber.transcribe("https://example.com/audio.mp3", config=config)

for result in transcript.content_safety.results:
    print(result.text)
    for label in result.labels:
        print(f"  {label.label} ({label.confidence:.2f})")
```

### Summarization

The top-level `summarization=True` param is **deprecated**. Use Speech Understanding summarization instead. Since 1.6.5 the SDK types it (`SummarizationRequest`, `SummarizationResponse`), so it goes through `TranscriptionConfig(speech_understanding=...)`:

```python
import assemblyai as aai

aai.settings.api_key = "YOUR_API_KEY"

config = aai.TranscriptionConfig(
    speech_models=["assemblyai-stt-3-7"],
    speaker_labels=True,
    speech_understanding=aai.SpeechUnderstandingRequest(
        request=aai.SpeechUnderstandingFeatureRequests(
            # summary_type ("bullets" or "paragraph") is required
            summarization=aai.SummarizationRequest(summary_type="bullets", effort="low"),
        )
    ),
)
transcript = aai.Transcriber().transcribe("https://example.com/audio.mp3", config)

summary = transcript.speech_understanding.response.summarization
print(summary.block_summary)
for chapter in summary.summary or []:
    print(chapter.headline, chapter.bullets or chapter.text)
```

**`action_items` is typed from 1.10.13.** Before that, the SDK silently drops it from the request, so a request with nothing else is rejected with `speech_understanding.request is empty`, and `Transcript` doesn't expose its result. Upgrade, or send the request over REST:

```python
import time

import requests

API_KEY = "YOUR_API_KEY"
BASE = "https://api.assemblyai.com/v2/transcript"
headers = {"Authorization": API_KEY}

job = requests.post(
    BASE,
    headers=headers,
    json={
        "audio_url": "https://example.com/audio.mp3",
        "speech_models": ["assemblyai-stt-3-7"],
        "speaker_labels": True,
        "speech_understanding": {
            "request": {
                "summarization": {"summary_type": "bullets", "effort": "low"},  # summary_type is required
                "action_items": {"effort": "low"},
            }
        },
    },
)
job.raise_for_status()
transcript_id = job.json()["id"]

while True:
    transcript = requests.get(f"{BASE}/{transcript_id}", headers=headers).json()
    if transcript["status"] in ("completed", "error"):
        break
    time.sleep(3)

response = transcript.get("speech_understanding", {}).get("response", {})
summary = response.get("summarization", {})
print(summary.get("block_summary"))
for chapter in summary.get("summary", []):
    print(chapter["headline"], chapter.get("bullets") or chapter.get("text"))
for item in response.get("action_items", {}).get("items", []):
    print(item["action_item"])
```

The SDK works for `speaker_identification`, `translation`, `custom_formatting` and `summarization` (typed request models in `aai.types`). For fully custom summaries, use the LLM Gateway (section 9).

### Auto Highlights (Key Phrases)

```python
config = aai.TranscriptionConfig(speech_models=["assemblyai-stt-3-7"], auto_highlights=True)
transcript = transcriber.transcribe("https://example.com/audio.mp3", config=config)

for result in transcript.auto_highlights.results:
    print(f"{result.text} (count: {result.count}, rank: {result.rank:.4f})")
```

---

## 6. Language Detection

### Automatic language detection

```python
config = aai.TranscriptionConfig(speech_models=["assemblyai-stt-3-7"], language_detection=True)
transcript = transcriber.transcribe("https://example.com/audio.mp3", config=config)

print(transcript.json_response["language_code"])
print(transcript.text)
```

On its own, AssemblyAI-STT-3.7 transcribes in its 32 languages and doesn't fall back for others. If the app needs other languages, use `speech_models=["assemblyai-stt-3-7", "universal-2"]` (see section 1).

### Specifying a language code directly

```python
config = aai.TranscriptionConfig(speech_models=["assemblyai-stt-3-7"], language_code="es")  # Spanish
transcript = transcriber.transcribe("https://example.com/audio.mp3", config=config)
print(transcript.text)
```

---

## 7. Prompting

`prompt` and `keyterms_prompt` are **complementary** — use either, or both together. `prompt` is a contextual *description* of the audio (domain → scenario → full detail), **not** formatting/behavioral instructions (those are ignored). `keyterms_prompt` is an explicit list of terms to boost (up to 1,000 for async). Start with neither and add only for vocabulary the model gets wrong.

```python
config = aai.TranscriptionConfig(
    speech_models=["assemblyai-stt-3-7"],
    prompt="Cardiology consultation about chest pain symptoms.",
    keyterms_prompt=["Dr. Smith", "ECG", "hypertension"],
)

transcript = aai.Transcriber().transcribe("https://example.com/audio.mp3", config)
print(transcript.text)
```

> **Note on disfluencies:** AssemblyAI-STT-3.7 keeps "ums" and "uhs" by default. Set `disfluencies=False` to remove most of them.

---

## 8. Streaming v3 (Realtime)

Use `assemblyai.streaming.v3` for new realtime STT code. In 1.x the classes are named `RealTime*` — `RealTimeTranscriber`, `RealTimeTranscriberOptions`, `RealTimeParameters`, `RealTimeEvents`, `RealTimeError`. The former `Streaming*` names are still bound to the same objects (so `isinstance` checks and old imports keep working), but write the `RealTime*` names.

Set `speech_model` to `assemblyai-stt-3-7-realtime-agent` for voice agents and most live audio, or `assemblyai-stt-3-7-realtime` for live meetings and notetakers. The SDK checks the name against its own list, so these need **≥1.10.1**; older releases raise a `ValidationError`. `sample_rate` is required for PCM encodings and optional for the self-describing compressed ones (`opus`, `ogg_opus`, `aac`).

```python
from assemblyai.streaming.v3 import RealTimeParameters, RealTimeTranscriber

transcriber = RealTimeTranscriber(api_key="YOUR_API_KEY")

transcriber.connect(
    RealTimeParameters(
        speech_model="assemblyai-stt-3-7-realtime-agent",
        sample_rate=16_000,
    )
)

# `chunks` is any iterable of 16-bit PCM frames from your capture library.
chunks = [b"\x00\x00" * 160]
transcriber.stream(chunks)

transcriber.disconnect(terminate=True)
```

`api_key=` on the constructor covers the common case; pass `RealTimeTranscriberOptions` when you need more — `api_host`, `token` (a temporary token instead of a key), `connect_timeout`, `max_connection_retries`, `connection_retry_delay`, `terminate_timeout`.

**The SDK does not capture microphone audio.** `assemblyai.extras` and its `MicrophoneStream` were removed in 1.0.0, along with the `[extras]` install option. Bring your own capture — `pyaudio`, `sounddevice`, a loopback device, a file — and pass 16-bit PCM chunks to `stream()`.

For the async client, use `AsyncRealTimeTranscriber` (formerly `AsyncStreamingClient`) from the same module.

**Mid-stream updates** go through `set_params()` with a `RealTimeSessionParameters`. There is no `update_configuration()` method, whatever some docs snippets show:

```python
from assemblyai.streaming.v3 import RealTimeSessionParameters, RealTimeTranscriber

transcriber = RealTimeTranscriber(api_key="YOUR_API_KEY")

# e.g. the agent just asked for a phone number: hold the turn open longer
transcriber.set_params(RealTimeSessionParameters(min_turn_silence=1000))

# feed the agent's spoken reply back as context for the next user turn
transcriber.set_params(RealTimeSessionParameters(agent_context="What's your callback number?"))
```

`RealTimeSessionParameters` covers `min_turn_silence`, `max_turn_silence`, `vad_threshold`, `keyterms_prompt`, `prompt`, `agent_context`, `interruption_delay`, `language_codes`, `filter_profanity`, `session_heartbeat` (plus `end_of_turn_confidence_threshold` / `format_turns` for Universal Streaming). `filter_profanity` is also in the model, but set it at connect time. It has **no `mode` field**, and unknown fields are silently dropped, so to switch `mode` mid-stream you need the raw WebSocket `UpdateConfiguration` message.

**SDK gaps to know about (checked on 1.8.2):**
- `previous_context_n_turns` isn't a `RealTimeParameters` field and gets dropped silently. Leave it at the server default or use the raw WebSocket.
- `TurnEvent` has no `utterance` or `speaker_confidence`, and `Word` has no `speaker_confidence`. Pydantic drops those fields on parse.
- `BeginEvent.configuration` is typed with `model`, `mode`, and `api_version` only. Check `event.configuration.model` to confirm which model you got.
- With `speaker_labels=True`, register `RealTimeEvents.SpeakerRevision` to receive `SpeakerRevisionEvent` (`revisions[{turn_order, speaker_label, words}]`). `speaker_labels_revision_interval_ms` (1.6.1+) adds mid-session revisions on top of the final one.

---

### Silence Events (SDK ≥1.5.5)

Set `acknowledge_silence=True` to request `Silence` events during non-speech intervals. Support varies by streaming model, so verify it with your model. Events carry `start_ms` and `end_ms`; ranges can overlap audio already reported as speech.

```python
from assemblyai.streaming.v3 import RealTimeEvents, RealTimeSessionParameters

def on_silence(client, event):
    print(f"Silence: {event.start_ms}ms to {event.end_ms}ms")

# Register the handler before enabling events on an active transcriber.
transcriber.on(RealTimeEvents.Silence, on_silence)
transcriber.set_params(RealTimeSessionParameters(acknowledge_silence=True))
```

## 9. LLM Gateway Usage from Python (SDK ≥1.6.1)

`aai.LLMGateway` (and its async counterpart `aai.AsyncLLMGateway`, importable from `assemblyai.llm_gateway.v1`) is the official, first-class client for AssemblyAI's LLM Gateway. It targets `llm-gateway.assemblyai.com` and rides on the same `Client`/`AsyncClient` as the rest of the SDK. **Do not use LeMUR — it is deprecated.**

### Chat Completions

```python
import assemblyai as aai

aai.settings.api_key = "YOUR_API_KEY"

gateway = aai.LLMGateway()

completion = gateway.chat.completions.create(
    model="claude-sonnet-4-6",
    messages=[
        {
            "role": "user",
            "content": "Summarize the key themes from this transcript: ...",
        }
    ],
    temperature=0.5,
)

print(completion.choices[0].message.content)
```

Messages are plain dicts (`LLMGatewayMessageParam`). Roles can be `"user"`, `"assistant"`, `"system"`, or `"tool"`. All additional keyword arguments (e.g. `max_tokens`, `fallbacks`, `zero_data_retention`, `tools`, `tool_choice`) are forwarded directly to the Gateway endpoint.

### Streaming Completions

Passing `stream=True` returns an iterator of `LLMGatewayCompletionChunk`. The SDK verifies chunk parsing for OpenAI-routed models only.

```python
import assemblyai as aai

gateway = aai.LLMGateway(api_key="YOUR_API_KEY")

stream = gateway.chat.completions.create(
    model="gpt-5.6-luna",
    messages=[{"role": "user", "content": "Explain speech-to-text in 3 bullet points."}],
    stream=True,
)

for chunk in stream:
    if chunk.choices and chunk.choices[0].delta.content:
        print(chunk.choices[0].delta.content, end="")
```

### Model Discovery

Query available models dynamically via `gateway.models.list()`:

```python
import assemblyai as aai

gateway = aai.LLMGateway(api_key="YOUR_API_KEY")

for model in gateway.models.list().data:
    print(model.id, model.context_length, model.pricing.global_.prompt)
```

### Speech Understanding over Transcripts

Run speaker identification, translation, and custom formatting on an existing transcript without needing raw text:

```python
import assemblyai as aai

gateway = aai.LLMGateway(api_key="YOUR_API_KEY")

result = gateway.understanding.create(
    transcript_id="transcript_abc123",
    request={
        "speaker_identification": {
            "speaker_type": "name",
            "speakers": [{"name": "Ana"}, {"name": "Peter"}],
        }
    },
)
print(result.speech_understanding)
```

### Async LLM Gateway (`AsyncLLMGateway`)

`AsyncLLMGateway` mirrors `LLMGateway` with coroutines and connection pooling. Use an async context manager:

```python
import asyncio
from assemblyai.llm_gateway.v1 import AsyncLLMGateway

async def main():
    async with AsyncLLMGateway(api_key="YOUR_API_KEY") as gateway:
        completion = await gateway.chat.completions.create(
            model="claude-sonnet-4-6",
            messages=[{"role": "user", "content": "Summarize this call."}],
        )
        print(completion.choices[0].message.content)

asyncio.run(main())
```

### Error Handling

Gateway HTTP error responses raise `aai.LLMGatewayError` (a subclass of `AssemblyAIError`) carrying `.status_code`, `.request_id`, and `.errors` (validation messages returned by the service):

```python
import assemblyai as aai

gateway = aai.LLMGateway(api_key="YOUR_API_KEY")

try:
    completion = gateway.chat.completions.create(
        model="non-existent-model",
        messages=[{"role": "user", "content": "Hello"}],
    )
except aai.LLMGatewayError as e:
    print(f"Gateway error {e.status_code} (req: {e.request_id}): {e}")
    if e.errors:
        print("Validation details:", e.errors)
```

---

## 10. File Upload

The SDK handles file uploads automatically when you pass a local file path to `transcribe()`:

```python
transcript = transcriber.transcribe("/path/to/local/recording.wav")
```

Under the hood, the SDK uploads the file to AssemblyAI's servers and then submits the returned URL for transcription. No manual upload step is required.

If you need to upload manually (e.g., to reuse the URL across multiple transcriptions):

```python
upload_url = transcriber.upload_file("/path/to/local/recording.wav")
transcript = transcriber.transcribe(upload_url)
```

---

## 11. Sync STT (Short-Form Audio, ≤120s)

`SyncTranscriber` (`assemblyai.sync.v1`) wraps the Sync STT API — one HTTP round trip, no polling. Call `warm()` shortly before transcribing to pre-establish the connection (it's idempotent and cheap), and set `keepalive_expiry` to hold the pooled connection between requests (useful in voice-agent pipelines):

```python
import assemblyai as aai

aai.settings.api_key = "YOUR_API_KEY"
aai.settings.keepalive_expiry = 30  # seconds to keep the connection alive between requests

transcriber = aai.SyncTranscriber()
transcriber.warm()  # optional: pre-warm so transcribe() reuses the open connection

result = transcriber.transcribe(
    "/path/to/local/recording.wav",
    config=aai.SyncTranscriptionConfig(
        model="universal-3-6-pro",
        prompt="Customer voice message about an online order.",
        keyterms_prompt=["AssemblyAI"],
        timestamps=True,  # opt-in word-level start/end (ms)
    ),
)
print(result.text)
```

Accepts a local file path, raw bytes, or a stream — **not a URL**. There is also `transcribe_async()` and `close()`, and `AsyncSyncTranscriber` (added in 1.0.0) for asyncio callers, with an awaitable `warm()`. Set `model="universal-3-6-pro"` as a plain string (the `SyncSpeechModel` enum doesn't list it): when it's omitted, the SDK sends `universal-3-5-pro`, which is retired for Sync and routes to `universal-3-6-pro`. `SyncTranscriptionConfig` fields mirror the REST `config` part: `model`, `prompt`, `keyterms_prompt`, `conversation_context`, `language_codes`, `timestamps`, and `sample_rate`/`channels` for raw PCM. See `references/api-reference.md` §16 for limits and error codes.

---

## 12. Dictation (Short-Form Dictation, ≤120s, Transcript + Rewrite)

`DictationTranscriber` (`assemblyai.dictation.v1`, also `aai.DictationTranscriber`) wraps the **Dictation API** (`dictation.assemblyai.com`) — a separate service from Sync STT that returns the verbatim transcript **and** an LLM-cleaned, send-ready rewrite in one call. Cleanup runs by default; `llm_instruction` asks for a different shape.

**Version gate:** added in **1.5.2** (Sept 11, 2026); install the latest. Anything older (e.g. 1.3.0) has no `DictationTranscriber` — check `pip show assemblyai` in an existing project and fall back to the raw HTTP example in `references/dictation.md` if it can't upgrade yet.

```python
import assemblyai as aai
from assemblyai.dictation.v1 import DictationConfig, DictationTranscriber

aai.settings.api_key = "YOUR_API_KEY"
aai.settings.keepalive_expiry = 30  # keep the warmed connection through the recording

config = DictationConfig(
    stt_prompt="A doctor dictating a patient visit note.",  # context, not instructions (≤6000 chars)
    keyterms_prompt=["amoxicillin", "lisinopril", "metoprolol"],  # ≤100 terms / 8000 chars
    llm_instruction="Remove filler words and rewrite as a concise clinical chart note.",  # ≤2048 chars
)

with DictationTranscriber() as transcriber:
    transcriber.warm()  # optional: as soon as you know audio is coming
    result = transcriber.transcribe_live("/path/to/local/recording.wav", config)

print(result.text)        # verbatim transcript — never altered by the LLM
print(result.llm_response)  # the rewrite, or None if the best-effort rewrite failed
print(result.final_text)  # llm_response, falling back to text
```

- `transcribe_live(data, config=None)` takes a local path, raw bytes, a binary file object, **or an iterator of PCM chunks** — the request starts immediately and uploads as you produce, so most of the utterance is uploaded by the time the speaker stops. **Not a URL** (`ValueError`).
- `open_live(config=None)` is the **push-style** counterpart for callback-driven sources (a mic library, a WebRTC track, a telephony stream): returns a `DictationLiveSession` — `session.write(chunk)` from any thread (never blocks), `session.close()` ends the audio, `session.result()` returns the `DictationResponse`, `session.abort()` drops the request. As a context manager, a clean exit closes and an exception aborts.
- **Raw PCM** needs `sample_rate` **and** `channels` on `DictationConfig` (setting either marks the audio as `audio/pcm`; leave both unset for WAV). The SDK's endpoint rejects compressed formats with `415`; post those to `/v1/transcribe` over HTTP (see `references/dictation.md`).
- `DictationConfig` is `extra="forbid"` and validates the caps client-side: `sample_rate`, `channels`, `language_codes` (a list, e.g. `["es"]`), `stt_prompt`, `keyterms_prompt` (whitespace stripped, empties dropped), `llm_instruction`, `rewrite_mode` (≥1.6.4), `llm` (≥1.11.0). **No** `model`, `prompt`, `timestamps`, or `conversation_context` — those are `SyncTranscriptionConfig`.
- `DictationResponse.final_text` is a property: `llm_response` when present, else `text`. Never treat a non-`None` `llm_error` as a failed request.
- Failures raise `DictationError` (`status_code`, `error_code`, `retry_after` — seconds from `Retry-After` on a 429, `None` when absent). Constructor takes `api_key=`, `client=`, a default `config=`, and `max_workers=` (thread pool for `open_live` sessions).
- Settings: `aai.settings.dictation_base_url` (default `https://dictation.assemblyai.com`; set `dictation.us.` / `dictation.eu.` for residency) and `aai.settings.dictation_http_timeout` (300s, per socket operation).
- `AsyncDictationTranscriber` has the same surface (`await transcribe_live(...)`, `open_live(...)` → `AsyncDictationLiveSession`, awaitable `warm()`); `asyncio.create_task(transcriber.warm())` overlaps the handshake with the recording.

```python
import assemblyai as aai
import sounddevice as sd

aai.settings.api_key = "YOUR_API_KEY"
config = aai.DictationConfig(sample_rate=16000, channels=1)  # raw PCM: both required

with aai.DictationTranscriber() as transcriber:
    with transcriber.open_live(config) as session:
        stream = sd.RawInputStream(
            samplerate=16000, channels=1, dtype="int16",
            callback=lambda data, *_: session.write(bytes(data)),
        )
        with stream:
            input("Dictating, press Enter to stop... ")
    print(session.result().final_text)
```

See `references/dictation.md` for the endpoint, config limits, error shapes, and the raw-HTTP fallback.

---

## 13. Text-to-Speech (TTS, SDK ≥1.8.2)

AssemblyAI's Text-to-Speech API converts text into studio-quality audio in 25 languages on the default model, `assemblyai-tts-1-1` (`assemblyai-tts-1` speaks six of them). Set `language` to the language of your text by its full English name, such as `language="japanese"`. Name the voice with `voice_id`: a voice catalog slug, such as `aai-montgomery`, the recommended voice, or a cloned voice's ID or slug. Leave `voice_id` out for the language's default voice.

Requests route to `settings.tts_base_url` (`https://tts.us.assemblyai.com` by default; set `https://tts.eu.assemblyai.com` for EU data residency).

### Buffered Synthesis (`synthesize`)

Returns complete audio in `response.audio`:

```python
import assemblyai as aai

aai.settings.api_key = "YOUR_API_KEY"

tts = aai.TextToSpeech()

# Generate a WAV file with Montgomery, the recommended voice
config = aai.TTSConfig(
    voice_id="aai-montgomery",
    container=aai.TTSContainer.wav,
    sample_rate=24000,
)
response = tts.synthesize("Hello from AssemblyAI Text-to-Speech!", config=config)

with open("output.wav", "wb") as f:
    f.write(response.audio)
```

### Streamed Synthesis (`stream`)

Streams audio chunks in real-time as the server produces them:

```python
import assemblyai as aai

aai.settings.api_key = "YOUR_API_KEY"

tts = aai.TextToSpeech()

config = aai.TTSConfig(
    voice_id="aai-montgomery",
    encoding=aai.TTSEncoding.pcm_mulaw,
    sample_rate=8000,
)

with tts.stream("Streaming text directly to audio output.", config=config) as stream:
    for chunk in stream:
        pass
```

### WebSocket Session (`TTSSession`)

Persistent full-duplex session for voice agents and pipelined LLM token generation. Open it with `with`, which connects and, on exit, sends `Terminate`:

```python
import assemblyai as aai

aai.settings.api_key = "YOUR_API_KEY"

with aai.TTSSession(config=aai.TTSConfig(voice_id="aai-montgomery")) as session:
    # Flush at the end of each sentence, so its audio starts at once
    for sentence in [["Sure, I ", "can help. "], ["Your order ", "ships today."]]:
        for token in sentence:
            session.generate(token)  # Include the spaces
        flush_id = session.flush()

        for chunk in session.audio(flush_id):
            pass
```

Pass `audio()` the id `flush()` returned. With no id it reads the request still being written, so after `flush()` it waits for a request that never comes. `session.begin.id` is the session id, and after the `with` block `session.termination` is the session's summary, or `None`. Leaving the block raises the session's error if nothing has raised it yet.

See `references/text-to-speech.md` for splitting an LLM's tokens into sentences, barge-in, full voice lists, temporary token minting, error codes, and options.

---

## 14. Asyncio Support

Every product has an asyncio transcriber or client: `AsyncTranscriber` (`prerecorded.v2`), `AsyncSyncTranscriber` (`sync.v1`), `AsyncDictationTranscriber` (`dictation.v1`, ≥1.5.2), `AsyncTextToSpeech` / `AsyncTTSSession` (`tts.v1`, ≥1.8.2), `AsyncRealTimeTranscriber` (`streaming.v3`), and `AsyncLLMGateway` (`llm_gateway.v1`, ≥1.6.1).

The async HTTP transcribers hold a connection pool, so use them as async context managers and the pool is always released:

```python
import asyncio

from assemblyai.prerecorded.v2 import AsyncTranscriber, TranscriptionConfig


async def main():
    config = TranscriptionConfig(speech_models=["assemblyai-stt-3-7"])
    async with AsyncTranscriber(api_key="YOUR_API_KEY") as transcriber:
        transcript = await transcriber.transcribe(
            "https://example.com/audio.mp3",
            config=config,
            poll_timeout=300,
        )
        print(transcript.text)


asyncio.run(main())
```

`aclose()` is the explicit equivalent. A client you pass in with `client=` stays yours to close; anything the transcriber builds itself — including a client derived because you also passed `api_key=` — it closes itself.

---

## 15. Migrating from 0.x to 1.x

Most 0.x code runs on 1.x unchanged. No method signature was narrowed, every argument that worked in 0.x still works, and the new ones are optional keywords. Four things actually break:

| 0.x | 1.x |
|-----|-----|
| `aai.Lemur(...)` and every `aai.Lemur*` name | **Removed.** No drop-in replacement in the package — transcribe, then send `transcript.text` to the LLM Gateway (§9) |
| `pip install "assemblyai[extras]"` | **Removed** — the install fails. Use `pip install -U assemblyai` |
| `from assemblyai.extras import MicrophoneStream` | **Removed.** Capture PCM yourself and pass chunks to `RealTimeTranscriber.stream(...)` (§8) |
| `StreamingClient`, `AsyncStreamingClient`, `StreamingClientOptions`, `StreamingParameters`, `StreamingSessionParameters`, `StreamingEvents`, `StreamingError`, `StreamingErrorCodes` | Renamed `RealTimeTranscriber`, `AsyncRealTimeTranscriber`, `RealTimeTranscriberOptions`, `RealTimeParameters`, `RealTimeSessionParameters`, `RealTimeEvents`, `RealTimeError`, `RealTimeErrorCodes`. **The old names still work** — each is bound to the same object — so this one is a style migration, not a breakage |

What did *not* change:

- `aai.settings.api_key = "..."` still works and is still the default for any client not given a key.
- `aai.Transcriber()` / `aai.SyncTranscriber()` and the flat import paths (`assemblyai.transcriber`, `assemblyai.sync`, `assemblyai.sync_api`) still work and are not deprecated.

Worth adopting once you are on 1.x:

| Pattern | Why |
|---------|-----|
| `Transcriber(api_key="...")` | Keeps the key out of process-wide state; works per-tenant over a shared client |
| `transcribe(url, poll_timeout=300)` | An unbounded poll can hang a request handler indefinitely |
| `if transcript.status == TranscriptStatus.error:` | A failed transcription is **returned, not raised** — `text` and `words` are `None` |
| `async with AsyncTranscriber(...)` | Releases the HTTP connection pool |
| `SyncTranscriber.warm()` + `settings.keepalive_expiry` | Keeps the DNS + TCP + TLS handshake off the critical path (§11) |
| `DictationTranscriber().transcribe_live(...)` → `result.final_text` | Verbatim transcript + cleaned-up rewrite in one call for dictation flows (§12, SDK ≥1.5.2); no separate LLM Gateway round-trip needed |
| `transcribe(pathlib.Path(...))` | `Path` is accepted directly; no `str()` wrapping |
| `from assemblyai.prerecorded.v2 import Transcriber` | States the product and API version you are pinned to |

Upstream guide: https://github.com/AssemblyAI/assemblyai-python-sdk/blob/master/MIGRATION.md
