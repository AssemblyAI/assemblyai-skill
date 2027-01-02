# AssemblyAI JavaScript/TypeScript SDK Reference

```bash
npm i assemblyai@latest
```

**Use the latest release** (4.44.1 as of Dec 15, 2026) rather than pinning an older one. Requires Node `>=18`.

Anything below **4.42.0** has no `client.tts`, below **4.40.0** no `client.dictation`, and below **4.38.0** no `client.llmGateway` — check `npm ls assemblyai` before writing code against them in an existing project, and fall back to raw `fetch` (see `references/dictation.md`) if the project can't upgrade yet.

The oldest release with the current API surface is **4.37.0** (Aug 28, 2026), which **removed LeMUR** (`client.lemur`, `LemurService`, and every Lemur request/response type) — the counterpart to Python 1.0.0 doing the same. Nothing else broke in it: no renames, no signature changes, so upgrading from 4.36.x is a drop-in unless you called `client.lemur`.

Auth header format: `Authorization: KEY` (no Bearer prefix).

Recent additions worth knowing about, newest first:

| Version | Change |
|---------|--------|
| 4.43.7 | `assemblyai-tts-1-1` and its 19 new languages added to the TTS types (any release with `client.tts` can use the model) |
| 4.43.4 | `assemblyai-stt-3-7-realtime-agent` and `assemblyai-stt-3-7-realtime` added to `StreamingSpeechModel` |
| 4.42.0 | **`client.tts`** for the Text-to-Speech API (§12): `synthesize()`, `stream()`, `session()`, `createTemporaryToken()`, `ttsBaseUrl` option, `TextToSpeechError` |
| 4.41.7 | Typed Speech Understanding `summarization` request and response in the transcript config |
| 4.41.6 | Dictation `rewrite_mode` (`"fast"` / `"smart"`) in the dictation config |
| 4.41.5 | `speakerLabelsRevisionIntervalMs` streaming param (mid-session `speakerRevision` events; server clamps non-zero values to 120000–300000ms of audio) |
| 4.41.2 | Opt-in `acknowledgeSilence` streaming param: a `silence` event (`start_ms`, `end_ms`) about once per second while no speech is transcribed. Not in the public docs, and support varies by streaming model, so test it on yours before relying on it. Ranges can overlap audio already reported as speech, so trim them with a running maximum |
| 4.41.1 | Dictation/sync config caps raised to match the service (`stt_prompt` 6000, keyterms 100 / 8000, `llm_instruction` 2048) |
| 4.40.0 | **`client.dictation`** for the Dictation API (§11); `client.sync.transcribeLive()` / `openLive()` streaming upload; no-speech fallback options for transcripts |
| 4.38.0 | `client.llmGateway` (`chatCompletions()`, `listModels()`, `understanding()`), `llmGatewayBaseUrl` option, `LlmGatewayError` |
| 4.37.1 | `universal-3-6-pro` added to `StreamingSpeechModel` (Universal-3.6 Pro Streaming) |
| 4.37.0 | **LeMUR removed.** Use the LLM Gateway (§9) |
| 4.36.7 | `StreamingTranscriber.close()` no longer hangs when the socket closes without a `Termination` message; new optional `terminationTimeout` argument on `close()` (5000ms default, `0` waits indefinitely) |
| 4.36.6 | `effort` (`"low"` \| `"medium"`) on the Speech Understanding feature requests |
| 4.36.4 | `aac` streaming encoding; opt-in `sessionHeartbeat` streaming param with a `heartbeat` event |
| 4.36.3 | Targets the canonical `/v1` sync API routes |
| 4.36.2 | Opt-in `timestamps` sync config option (`SyncWord.start`/`end` are optional and absent unless requested) |
| 4.36.0 | `client.sync` — synchronous transcription (§10) |

---

## 1. Basic Transcription

### Simple transcription

```typescript
import { AssemblyAI } from "assemblyai";

const client = new AssemblyAI({ apiKey: process.env.ASSEMBLYAI_API_KEY! });

const transcript = await client.transcripts.transcribe({
  audio: "https://example.com/audio.mp3",
  speech_models: ["assemblyai-stt-3-7"],
});

console.log(transcript.text);
```

### With speaker labels

```typescript
const transcript = await client.transcripts.transcribe({
  audio: "https://example.com/audio.mp3",
  speech_models: ["assemblyai-stt-3-7"],
  speaker_labels: true,
});

for (const utterance of transcript.utterances!) {
  console.log(`Speaker ${utterance.speaker}: ${utterance.text}`);
}
```

### Choosing the model

Set `speech_models` in every request. For the current model and the docs check, see "Current speech models" in `SKILL.md`. `transcript.speech_model_used` reports which model ran. The singular `speech_model` field is legacy (its TypeScript union lists only old values such as `best`/`nano`/`slam-1`/`universal`); don't use it.

AssemblyAI-STT-3.7 covers 32 languages. Only for an app that needs others, add Universal-2, which takes the detected languages 3.7 doesn't support:

```typescript
const transcript = await client.transcripts.transcribe({
  audio: "https://example.com/audio.mp3",
  speech_models: ["assemblyai-stt-3-7", "universal-2"],
  language_detection: true,
});
```

---

## 2. Error Handling

```typescript
import { AssemblyAI } from "assemblyai";

const client = new AssemblyAI({ apiKey: process.env.ASSEMBLYAI_API_KEY! });

try {
  const transcript = await client.transcripts.transcribe({
    audio: "https://example.com/audio.mp3",
    speech_models: ["assemblyai-stt-3-7"],
  });

  if (transcript.status === "error") {
    console.error("Transcription failed:", transcript.error);
    return;
  }

  console.log(transcript.text);
} catch (err) {
  console.error("API request failed:", err);
}
```

---

## 3. Speaker Diarization

```typescript
const transcript = await client.transcripts.transcribe({
  audio: "https://example.com/audio.mp3",
  speech_models: ["assemblyai-stt-3-7"],
  speaker_labels: true,
  speakers_expected: 3, // optional hint
});

for (const utterance of transcript.utterances!) {
  console.log(`Speaker ${utterance.speaker} [${utterance.start}-${utterance.end}]: ${utterance.text}`);
}
```

---

## 4. PII Redaction

```typescript
import { AssemblyAI, PiiPolicy } from "assemblyai";

const client = new AssemblyAI({ apiKey: process.env.ASSEMBLYAI_API_KEY! });

const transcript = await client.transcripts.transcribe({
  audio: "https://example.com/audio.mp3",
  speech_models: ["assemblyai-stt-3-7"],
  redact_pii: true,
  redact_pii_policies: [
    PiiPolicy.PersonName,
    PiiPolicy.PhoneNumber,
    PiiPolicy.EmailAddress,
    PiiPolicy.CreditCardNumber,
  ],
  redact_pii_sub: "hash", // "hash" or "entity_name"
});

console.log(transcript.text); // PII is redacted in the text
```

---

## 5. Audio Intelligence Features

### Sentiment analysis

```typescript
const transcript = await client.transcripts.transcribe({
  audio: "https://example.com/audio.mp3",
  speech_models: ["assemblyai-stt-3-7"],
  sentiment_analysis: true,
});

for (const result of transcript.sentiment_analysis_results!) {
  console.log(`${result.text} — ${result.sentiment} (${result.confidence})`);
}
```

### Entity detection

```typescript
const transcript = await client.transcripts.transcribe({
  audio: "https://example.com/audio.mp3",
  speech_models: ["assemblyai-stt-3-7"],
  entity_detection: true,
});

for (const entity of transcript.entities!) {
  console.log(`${entity.entity_type}: ${entity.text}`);
}
```

### Chapters

The top-level `auto_chapters: true` param is **deprecated**. Use Speech Understanding `summarization` (below) instead. It returns ordered topic sections, each with `start`, `end`, a `headline`, and the summary in `text` (`bullets` for the `bullets` type). Read `text` instead of `summary`, and `headline` instead of `gist`, which has no direct equivalent.

### Summarization

The top-level `summarization: true` param is **deprecated**. Use Speech Understanding summarization instead. Since 4.41.7 the SDK types it (`SummarizationRequest`, `SummarizationResponse`):

```typescript
const transcript = await client.transcripts.transcribe({
  audio: "https://example.com/audio.mp3",
  speech_models: ["assemblyai-stt-3-7"],
  speaker_labels: true,
  speech_understanding: {
    request: {
      summarization: { summary_type: "bullets", effort: "low" }, // summary_type is required
    },
  },
});

const summary = transcript.speech_understanding?.response?.summarization;
console.log(summary?.block_summary);
for (const chapter of summary?.summary ?? []) {
  console.log(chapter.headline, chapter.bullets ?? chapter.text);
}
```

`action_items` is still not in the types (as of 4.42.0). The SDK sends `speech_understanding` through unchanged, so it works at runtime: add `action_items: { effort: "low" }` under `request` with a cast (`as any`), and read `(transcript as any).speech_understanding?.response?.action_items?.items`.

### Content safety

```typescript
const transcript = await client.transcripts.transcribe({
  audio: "https://example.com/audio.mp3",
  speech_models: ["assemblyai-stt-3-7"],
  content_safety: true,
});

for (const result of transcript.content_safety_labels!.results!) {
  for (const label of result.labels) {
    console.log(`${label.label}: ${label.confidence}`);
  }
}
```

---

## 6. Prompting

`prompt` and `keyterms_prompt` are **complementary** — use either or both together. `prompt` is a contextual *description* of the audio (domain → scenario → full detail), **not** formatting/behavioral instructions (those are ignored). `keyterms_prompt` is an explicit list of terms to boost (up to 1,000 for async). Start with neither and add only for vocabulary the model gets wrong.

```typescript
const transcript = await client.transcripts.transcribe({
  audio: "https://example.com/audio.mp3",
  speech_models: ["assemblyai-stt-3-7"],
  prompt: "Cardiology consultation about chest pain symptoms.",
  keyterms_prompt: ["Dr. Smith", "ECG", "hypertension"],
});
```

---

## 7. Real-Time Streaming v2

Uses `RealtimeTranscriber` with event-based handling.

```typescript
import { AssemblyAI, RealtimeTranscriber } from "assemblyai";

const client = new AssemblyAI({ apiKey: process.env.ASSEMBLYAI_API_KEY! });

const transcriber = client.realtime.transcriber({
  sampleRate: 16_000,
});

transcriber.on("open", ({ sessionId }) => {
  console.log("Session opened:", sessionId);
});

transcriber.on("transcript.partial", (transcript) => {
  if (transcript.text) {
    process.stdout.write(`\rPartial: ${transcript.text}`);
  }
});

transcriber.on("transcript.final", (transcript) => {
  if (transcript.text) {
    console.log("\nFinal:", transcript.text);
  }
});

transcriber.on("error", (err) => {
  console.error("Realtime error:", err);
});

transcriber.on("close", (code, reason) => {
  console.log("Session closed:", code, reason);
});

await transcriber.connect();

// Send audio data (PCM16 chunks)
// transcriber.sendAudio(audioBuffer);

// When done:
// await transcriber.close();
```

---

## 8. Streaming v3 Turn-Based

Uses `client.streaming.transcriber` with a turn-based event model.

```typescript
import { AssemblyAI } from "assemblyai";

const client = new AssemblyAI({ apiKey: process.env.ASSEMBLYAI_API_KEY! });

const transcriber = client.streaming.transcriber({
  speechModel: "assemblyai-stt-3-7-realtime-agent",
  sampleRate: 16_000,
});

transcriber.on("turn", (turn) => {
  console.log(`Turn ${turn.turn_order}: ${turn.transcript}`);

  if (turn.end_of_turn) {
    console.log("-- End of turn --");
  }
});

await transcriber.connect();

// Send audio data (PCM16 chunks)
// transcriber.sendAudio(audioBuffer);

// When done:
// await transcriber.close();
```

Set `speechModel` to `assemblyai-stt-3-7-realtime-agent` for voice agents and most live audio, or `assemblyai-stt-3-7-realtime` for live meetings and notetakers. Both type-check from **4.43.4**; there is no runtime check.

**Mid-stream updates:** `transcriber.updateConfiguration({...})` takes **snake_case** keys (it forwards them as the raw `UpdateConfiguration` message), unlike the camelCase connect params:

```typescript
transcriber.updateConfiguration({ min_turn_silence: 1000 });
transcriber.updateConfiguration({ agent_context: "What's your callback number?" });
```

Typed keys: `min_turn_silence`, `max_turn_silence`, `vad_threshold`, `keyterms_prompt`, `prompt`, `agent_context`, `interruption_delay`, `language_codes`, `filter_profanity`, `session_heartbeat` (plus `end_of_turn_confidence_threshold` / `format_turns` for Universal Streaming). There is **no `mode`** key in the type (the object is forwarded as-is, so `{ mode: "balanced" } as any` works at runtime), and `previous_context_n_turns` isn't a connect param in the SDK either. `TurnEvent` doesn't type `utterance` or `speaker_confidence`, and `BeginEvent` doesn't type `configuration`, but the SDK passes the raw JSON through, so the fields are there at runtime. With `speakerLabels: true`, listen for `"speakerRevision"`.

`close()` waits for the server's `Termination` message. Since 4.36.7 that wait is bounded: the signature is `close(waitForSessionTermination = true, terminationTimeout = 5000)`, with `terminationTimeout` in milliseconds and `0` meaning wait indefinitely. The socket closes either way.

### Streaming PII redaction

Enable real-time PII redaction in streaming sessions with `redactPii: true`:

```typescript
const transcriber = client.streaming.transcriber({
  speechModel: "universal-3-5-pro",
  sampleRate: 16_000,
  redactPii: true,
  redactPiiPolicies: [
    "person_name",
    "phone_number",
    "email_address",
  ],
  redactPiiSub: "entity_name", // or "hash"
});
```

---

## 9. LLM Gateway

Use `fetch` to call the AssemblyAI LLM Gateway directly. Auth is `Authorization: KEY` (no Bearer).

```typescript
const response = await fetch(
  "https://llmgw.us.assemblyai.com/v1/chat/completions",
  {
    method: "POST",
    headers: {
      Authorization: process.env.ASSEMBLYAI_API_KEY!,
      "Content-Type": "application/json",
    },
    body: JSON.stringify({
      model: "claude-sonnet-4-6",
      messages: [
        { role: "user", content: "Summarize this transcript..." },
      ],
    }),
  }
);

const data = await response.json();
console.log(data.choices[0].message.content);
```

---

## 10. Sync STT (Short-Form Audio, ≤120s)

`client.sync` is a `SyncTranscriber` wrapping the Sync STT API — one HTTP round trip, no polling. Set `model: "universal-3-6-pro"`: when it's omitted, the SDK sends `universal-3-5-pro`, which is retired for Sync and routes to `universal-3-6-pro`:

```typescript
import { AssemblyAI } from "assemblyai";

const client = new AssemblyAI({ apiKey: process.env.ASSEMBLYAI_API_KEY! });

await client.sync.warm(); // optional: pre-establish the connection (idempotent, cheap)

const result = await client.sync.transcribe("/path/to/local/recording.wav", {
  model: "universal-3-6-pro",
  prompt: "Customer voice message about an online order.",
  keyterms_prompt: ["AssemblyAI"],
  timestamps: true, // opt-in word-level start/end (ms)
});
console.log(result.text);
```

The first argument accepts a local file path, raw audio bytes, a Blob, or a readable stream — **not a URL**. The config (second argument) mirrors the REST `config` part: `model`, `prompt`, `keyterms_prompt`, `conversation_context`, `language_codes`, `timestamps`, and `sample_rate`/`channels` for raw PCM. Word `start`/`end` appear only when `timestamps: true`. The client-side request timeout defaults to 60s (see `SyncTranscribeOptions`). See `references/api-reference.md` §16 for limits and error codes.

---

## 11. Dictation (Short-Form Dictation, ≤120s, Transcript + Rewrite)

`client.dictation` is a `DictationTranscriber` wrapping the **Dictation API** (`dictation.assemblyai.com`) — a separate service from `client.sync` that returns the verbatim transcript **and** an LLM-cleaned, send-ready rewrite in one call. Cleanup runs by default; `llm_instruction` asks for a different shape.

**Version gate:** added in **4.40.0** (Sept 11, 2026); install the latest. Anything older (e.g. 4.37.x) has no `client.dictation` — check `npm ls assemblyai` in an existing project and fall back to the raw `fetch` example in `references/dictation.md` if it can't upgrade yet.

```typescript
import { AssemblyAI } from "assemblyai";

const client = new AssemblyAI({
  apiKey: process.env.ASSEMBLYAI_API_KEY!,
  // dictationBaseUrl: "https://dictation.eu.assemblyai.com", // US/EU data residency
});

await client.dictation.warm(); // optional: as soon as you know audio is coming (idempotent)

const result = await client.dictation.transcribeLive("/path/to/local/recording.wav", {
  stt_prompt: "A doctor dictating a patient visit note.", // context, not instructions (≤6000 chars)
  keyterms_prompt: ["amoxicillin", "lisinopril", "metoprolol"], // ≤100 terms / 8000 chars
  llm_instruction: "Remove filler words and rewrite as a concise clinical chart note.", // ≤2048 chars
});

console.log(result.text); // verbatim transcript — never altered by the LLM
console.log(result.llm_response); // the rewrite, or null if the best-effort rewrite failed
console.log(result.final_text); // llm_response ?? text (derived by the SDK)
```

- `transcribeLive(audio, config?, options?)` accepts a local path, a data URL, `Uint8Array`/`ArrayBuffer`, `Blob`/`File`, a web `ReadableStream`, a Node stream, or any (async) iterable of `Uint8Array` chunks — the request starts immediately and uploads as chunks arrive. **Not an http(s) URL** (throws; use `client.transcripts` for URLs). `options`: `{ timeout?: number /* default 300_000 ms for the whole request */, signal?: AbortSignal }`.
- `openLive(config?, options?)` is the **push-style** counterpart for callback-driven sources — returns a `DictationLiveSession`: `session.write(chunk)` (never blocks), `session.close()` ends the audio, `await session.result()` resolves the `DictationResponse`, `session.abort()` drops the request.
- **Raw PCM** needs `sample_rate` **and** `channels` in the config (setting either marks the audio as PCM and both become required); leave both unset for WAV. The SDK's endpoint rejects compressed formats with `415`; post those to `/v1/transcribe` over HTTP (see `references/dictation.md`).
- `DictationConfig` is exactly `{ sample_rate, channels, language_codes, stt_prompt, keyterms_prompt, llm_instruction, rewrite_mode }` (the SDK drops the API's `llm` field, so send that over HTTP) — **no** `model`, `prompt`, `timestamps`, or `conversation_context` (those are `client.sync`). Caps are validated client-side; keyterms are trimmed and empties dropped.
- `DictationResponse`: `text`, `words[{text, confidence}]` (no timestamps), `confidence`, `llm_response`, `llm_error`, `audio_duration_ms`, `session_id`, `request_time_ms`, `sync_time_ms`, plus the SDK-derived `final_text`. The API also returns `auth_time_ms`; it's there at runtime but missing from the type (as of 4.45.0), so read it with a cast: `(result as any).auth_time_ms`. Never treat a non-null `llm_error` as a failed request.
- Failures throw `DictationError` (`.status`, `.errorCode`, `.retryAfter`). Auth, rate-limit, size and capacity errors can surface **mid-upload**.

```typescript
import { AssemblyAI } from "assemblyai";

const client = new AssemblyAI({ apiKey: process.env.ASSEMBLYAI_API_KEY! });

// Push-style: raw S16LE PCM from a microphone callback.
const session = client.dictation.openLive({ sample_rate: 16000, channels: 1 });
mic.on("data", (chunk) => session.write(chunk));
mic.on("end", () => session.close());
const { final_text } = await session.result();
console.log(final_text);
```

See `references/dictation.md` for the endpoint, config limits, error shapes, and the raw-`fetch` fallback.

---

## 12. Text-to-Speech (SDK ≥4.42.0)

`client.tts` speaks text with AssemblyAI's Text-to-Speech API. Requests go to `ttsBaseUrl` (`https://tts.us.assemblyai.com` by default; set `https://tts.eu.assemblyai.com` for the EU data zone). Name the voice with `voice_id` (sessions: `voiceId`); `aai-montgomery` is the recommended voice. Requests run on `assemblyai-tts-1-1` (25 languages) unless you set `model_id` (sessions: `modelId`). Set `language` to the language of your text by its full English name, such as `"japanese"`.

```typescript
import { AssemblyAI } from "assemblyai";

const client = new AssemblyAI({
  apiKey: "YOUR_API_KEY",
  // ttsBaseUrl: "https://tts.eu.assemblyai.com", // EU data zone
});

// One text in, the whole clip out (request fields are snake_case)
const response = await client.tts.synthesize({
  text: "Hello from AssemblyAI.",
  voice_id: "aai-montgomery",
  container: "wav",
});
// response.audio is a Uint8Array

// A WebSocket session for text streamed from an LLM (session params are camelCase)
const session = client.tts.session({ voiceId: "aai-montgomery" });
await session.connect();
const userStartedSpeaking = () => false; // Wire this to your STT turn detection

// Flush the sentence and read its audio. Returns false on barge-in.
async function speakSentence() {
  const flushId = session.flush();
  for await (const chunk of session.audio(flushId)) {
    if (userStartedSpeaking()) {
      session.cancel(); // Stops this request and drops anything queued
      return false;
    }
    // Play chunk: raw 16-bit PCM at 24 kHz
  }
  return true;
}

let text = ""; // Sent but not flushed yet
let interrupted = false;
for (const token of ["It holds ", "1.", "5 liters.", " Anything ", "else?"]) {
  // A sentence ends once a space follows its punctuation, so "1." then "5" isn't split.
  // Or use your own sentence splitter.
  const ended = /[.!?]\s+$/.test(text) || (/[.!?]$/.test(text) && /^\s/.test(token));
  if (ended) {
    interrupted = !(await speakSentence());
    if (interrupted) break;
    text = "";
  }
  session.generate(token); // Texts are joined exactly as sent: include the spaces
  text += token;
}
if (!interrupted) await speakSentence(); // The last sentence
await session.close(); // Sends Terminate and waits for the summary
```

- Flush at the end of each sentence, not once per reply: a flush starts that sentence's audio at once. Don't flush mid-sentence or per token.
- Read a flushed request with `session.audio(flushId)`, using the id `flush()` returned. `audio()` with no id is the request still being written, so after `flush()` it waits for a request that never comes. `session.speak(text)` does `generate()`, `flush()` and `audio()` in one call.
- Audio chunks are `Uint8Array` (raw 16-bit PCM at 24 kHz unless the session sets `sampleRate` or `encoding`). Session params: `voiceId`, `modelId`, `language`, `sampleRate`, `encoding` (`pcm_s16le`, `pcm_mulaw`, `pcm_alaw`), `wordBoundaries`, `inactivityTimeout`.
- `flush()` and `cancel()` are synchronous and return the request's id; `cancel()` is the barge-in, and the session stays open for the next reply. Between replies further apart than the 120 s idle timeout, call `session.keepAlive()`.
- A `synthesize()` result is camelCase, unlike the request: `audio`, `voiceId`, `model`, `language`, `sampleRate`, `encoding`, `container`, `audioDurationMs`, `billedCharacters`, `requestId`.
- `await session.connect()` resolves to the `Begin` frame (`id`, `expires_at`, `configuration`), and `await session.close()` to the `Termination` summary, or `undefined` if the session had already ended or the wait timed out. Both keep their snake_case wire names, such as `total_input_char_length`. If the session failed and nothing has thrown that error yet, the first `close()` throws it as `TextToSpeechError`, so catch it when you call `close()` in a `finally` block.
- Save a plain Node script as `.mjs`, so that `import` and top-level `await` work.
- `client.tts.stream({...})` returns the audio as it is generated (`for await (const chunk of stream)`).
- In a browser, mint a token on your server with `await client.tts.createTemporaryToken({ expires_in_seconds: 60 })` and open the session with it; never ship the API key.
- Failures throw `TextToSpeechError` (`errorCode`, `status`, `param`, `retryable`, `retryAfter`, `requestId`, `closeCode`, `body`); `import { TextToSpeechError } from "assemblyai"` for `instanceof` checks.

See `references/text-to-speech.md` for voices, parameters, the WebSocket protocol, limits and error codes.
