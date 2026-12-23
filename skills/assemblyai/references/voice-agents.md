# Voice Agent Integrations

AssemblyAI covers both ends of a voice agent, streaming speech-to-text (AssemblyAI-STT-3.7-Realtime-Agent) and text-to-speech (`assemblyai-tts-1-1`), plus the LLM Gateway in between, on one API key. There are three paths:

1. **LiveKit Agents** — fastest path to deployment
2. **Pipecat (by Daily)** — open-source, maximum customizability
3. **Direct WebSocket** — fully custom builds (see `streaming.md` for STT and `text-to-speech.md` for TTS)

## Reference Voice Agents

Start from these maintained reference agents, which wire AssemblyAI streaming STT, LLM Gateway and AssemblyAI text-to-speech into each framework, with turn detection, browser and phone calling, tests and deployment:

- **LiveKit:** https://github.com/AssemblyAI-Solutions/assemblyai-livekit-reference-voice-agent
- **Pipecat:** https://github.com/AssemblyAI-Solutions/assemblyai-pipecat-reference-voice-agent

Read the matching repo before building a LiveKit or Pipecat agent from scratch, and follow its setup and versions. The sections below cover the STT and TTS configuration those agents rely on.

## Recommended Model

**`assemblyai-stt-3-7-realtime-agent`** (AssemblyAI-STT-3.7-Realtime-Agent) is the model for voice agents and the raw streaming API's default: on a direct WebSocket, leave `speech_model` out (if `Begin.configuration.model` shows an earlier model, see "Older accounts" in `SKILL.md`). **In LiveKit and Pipecat, leave the model out too.** There the plugin chooses the model, so what matters is the plugin version. These versions and later default to the newest model:

- LiveKit Python: `livekit-agents` **1.9.0+**
- LiveKit Node: `@livekit/agents-plugin-assemblyai` **1.11.0+**
- Pipecat: `pipecat-ai` **1.17.0+**

Older versions default to an older model, so upgrade the plugin instead of naming a model. In an existing project, tell the developer before you change a plugin version it has locked: say which version it has, which one it needs and why.

### If the project can't upgrade its plugin

This is the only case where you name the model in a LiveKit or Pipecat STT plugin without the user asking for a specific one. Use `assemblyai-stt-3-7-realtime-agent`, on these versions:

- `livekit-agents` **1.8.12 and 1.8.13**: `assemblyai.STT(model="assemblyai-stt-3-7-realtime-agent", ...)`. Without it they default to `universal-3-6-pro`.
- `@livekit/agents-plugin-assemblyai` **1.10.1**: the option is `speechModel`, as in `speechModel: 'assemblyai-stt-3-7-realtime-agent'`. Without it, it defaults to `universal-3-5-pro`.

Earlier versions, and every `pipecat-ai` release before 1.17.0, don't support that name: they raise an error when it's combined with options such as `prompt`. They need the upgrade. Remove the model name again once the project upgrades.

LiveKit Inference is separate: its strings must name a model, as in `stt="assemblyai/assemblyai-stt-3-7-realtime-agent"`.

### Model comparison

The table below compares it with the deprecated Universal-Streaming models, which retire Feb 1, 2027 (`universal-3-6-pro` is still GA).

| Feature | assemblyai-stt-3-7-realtime-agent | universal-streaming-english (deprecated) | universal-streaming-multilingual (deprecated) |
|---------|-----------------------------------|------------------------------------------|-----------------------------------------------|
| Turn detection | Punctuation-based | Confidence-based | Confidence-based |
| Custom prompting | Yes | No | No |
| Keyterms boosting | Yes | Yes | Yes |
| Speaker diarization | Yes | Yes | Yes |
| Dynamic mid-session updates | Yes | Yes | Yes |
| Multilingual code switching | Yes | No | Yes |
| Languages | 32 (af, ar, yue, ca, da, nl, en, et, fi, fr, gl, de, he, hi, it, ja, ko, zh, mr, no, nn, fa, pt, ro, ru, es, sv, tr, ur, vi, xh, zu) | English only | 6 (en, es, de, fr, pt, it) |

(`u3-rt-pro` / Universal-3 Pro Streaming is retired; requests that name it route to `universal-3-6-pro`.)

`end_of_turn_confidence_threshold` and `format_turns` do NOT work with the U3 Pro family (`assemblyai-stt-3-7-realtime-agent`, `universal-3-6-pro`); they only apply to the Universal Streaming (English/Multilingual) models.

## Turn Detection (U3 Pro family)

1. User pauses for `min_turn_silence` (e.g., 100ms)
2. Model checks for terminal punctuation (`.` `?` `!`)
3. If found: turn ends immediately (`end_of_turn: true`)
4. If not found: partial emitted, listening continues
5. If silence reaches `max_turn_silence`: turn forced to end regardless

API defaults come from `mode` (min/max turn silence): `min_latency` 128/640ms, `balanced` 128/1280ms (default), `max_accuracy` 512/1280ms (holds turns open longer so entities aren't split). On `assemblyai-stt-3-7-realtime`, `max_accuracy` is 512/2560ms. See `streaming.md` → Turn Detection.

## Silence Settings by Use Case

These are for **Universal Streaming** models. U3 Pro family defaults come from the `mode` preset above (640/768ms with `speaker_labels`).

| Profile | min_turn_silence | max_turn_silence | Use Case |
|---------|-----------------|-----------------|----------|
| **Aggressive** | 160ms | 400ms | IVR, yes/no, quick confirmations |
| **Balanced** | 400ms | 1280ms | Most voice agents (recommended default) |
| **Conservative** | 800ms | 3600ms | Healthcare, complex speech, long pauses |

Low `min_turn_silence` can split entities (phone numbers, emails) across turns. Dynamically increase `max_turn_silence` to 2000-3000ms during entity collection phases, then reduce it afterward.

---

## LiveKit Integration

### Setup

```bash
# livekit-agents 1.9.0+ defaults to the newest STT model.
# Older versions default to an older model, so upgrade the plugin instead of naming a model.
# assemblyai.TTS needs livekit-plugins-assemblyai 1.8.9+; 1.9.2+ is recommended for new projects.
# An existing 1.8.9+ project doesn't need to upgrade to add TTS.
pip install "livekit-agents[assemblyai,silero,codecs]>=1.9.2,<2" python-dotenv
# If using MultilingualModel turn detection, also install:
pip install "livekit-plugins-turn-detector~=1.0"
```

Required env vars: `ASSEMBLYAI_API_KEY`, `LIVEKIT_URL`, `LIVEKIT_API_KEY`, `LIVEKIT_API_SECRET`, plus your LLM provider's key. AssemblyAI STT and TTS share `ASSEMBLYAI_API_KEY`.

### Turn Detection Modes

#### STT-based (recommended)

```python
from dotenv import load_dotenv
from livekit import agents
from livekit.agents import AgentSession, Agent, TurnHandlingOptions
from livekit.plugins import assemblyai, silero

load_dotenv()

class Assistant(Agent):
    def __init__(self) -> None:
        super().__init__(instructions="You are a helpful voice AI assistant.")

async def entrypoint(ctx: agents.JobContext):
    await ctx.connect()
    session = AgentSession(
        turn_handling=TurnHandlingOptions(
            turn_detection="stt",
            endpointing={"min_delay": 0},  # CRITICAL: avoid additive 500ms delay
        ),
        stt=assemblyai.STT(
            # No model on purpose: the plugin picks the newest one. Don't add one from memory.
            mode="balanced",  # use the API's preset instead of the plugin's 100ms windows
            vad_threshold=0.3,
            # continuous_partials defaults to True: ~1s partials during long turns. Set False for ~3s.
            # interruption_delay=500,  # Optional: more confident first partial (~756ms effective). Default 0 (~256ms effective).
        ),
        tts=assemblyai.TTS(model="assemblyai-tts-1-1", voice="aai-montgomery"),
        vad=silero.VAD.load(activation_threshold=0.3),
    )
    await session.start(room=ctx.room, agent=Assistant())
    await session.generate_reply(instructions="Greet the user and offer your assistance.")

if __name__ == "__main__":
    agents.cli.run_app(agents.WorkerOptions(entrypoint_fnc=entrypoint))
```

Run with `python voice_agent.py dev`, test at `https://agents-playground.livekit.io/`.

#### MultilingualModel (LiveKit's own turn detection)

```python
from livekit.agents import AgentSession, TurnHandlingOptions
from livekit.plugins.turn_detector.multilingual import MultilingualModel

session = AgentSession(
    turn_handling=TurnHandlingOptions(
        turn_detection=MultilingualModel(),
        endpointing={"min_delay": 0.5, "max_delay": 3.0},
    ),
    stt=assemblyai.STT(
        # No model on purpose: the plugin picks the newest one. Don't add one from memory.
        vad_threshold=0.3,
    ),
    vad=silero.VAD.load(activation_threshold=0.3),
)
```

Other modes: **VAD-only** (purely silence-based) and **Manual** (explicit `session.commit_user_turn()`, `session.clear_user_turn()`, `session.interrupt()`).

### Text-to-Speech (`assemblyai.TTS`)

```python
from livekit.plugins import assemblyai

tts = assemblyai.TTS(
    model="assemblyai-tts-1-1",  # the default from plugin 1.9.2; 1.9.1 and earlier send assemblyai-tts-1
    voice="aai-montgomery",
)

# Another language: pick a voice recorded in it, and set language to match the text
japanese_tts = assemblyai.TTS(
    model="assemblyai-tts-1-1",
    voice="aai-kanon",
    language="japanese",
)
```

- The parameter is `voice` here, not the API's `voice_id`. Always name one: the plugin's own default can change between releases.
- `language` takes an English name (`"spanish"`) or a code (`"es"`). Prefer the name, which is what the API itself takes. On plugin **1.9.1 and earlier**, pass names for `"cantonese"`, `"norwegian"` and `"hebrew"`: some of their codes aren't converted, and `zh-HK` is read as Mandarin.
- On plugin **1.9.1 and earlier**, also set `word_timestamps=False` for Japanese, Chinese and Cantonese (see the pitfalls below).
- A cloned voice that is ready only on TTS 1 needs `model="assemblyai-tts-1"`. On TTS 1.1 it is refused with `voice_not_paired`.
- Call `tts.prewarm()` when the call starts, so the first reply doesn't wait for the connection.
- Set `use_tts_aligned_transcript=True` on `AgentSession` to keep only the words the user heard when they interrupt.
- For the EU data zone, set `base_url="wss://tts.eu.assemblyai.com"`.

### LiveKit Pitfalls

| Pitfall | Fix |
|---------|-----|
| The plugin sends **100ms** `min_turn_silence`/`max_turn_silence` on U3 Pro models unless you set `mode` (API `balanced` default is 128/1280ms). `max_turn_silence` has no default of its own: when unset, the plugin sends it equal to `min_turn_silence`, even with `mode` set | In STT mode, pass `mode="balanced"` (the plugin then drops its 100ms windows) or set both silences explicitly (e.g. `min_turn_silence=128, max_turn_silence=1280`). Don't set only `min_turn_silence` |
| `endpointing.min_delay` adds **500ms** on top of AssemblyAI endpointing | Set `endpointing={"min_delay": 0}` inside `TurnHandlingOptions` in STT mode |
| Silero VAD default threshold is 0.5, AssemblyAI's U3 Pro default is 0.2 | Set both to 0.3 (`vad_threshold=0.3` on the STT, `activation_threshold=0.3` on Silero). A mismatch creates a dead zone that delays interruption |
| Plugin runs an older STT model, or raises an error when you name `assemblyai-stt-3-7-realtime-agent` | The plugin is out of date. Upgrade to `livekit-agents` **1.9.0+** and leave `model` out. If the project can't upgrade, see "If the project can't upgrade its plugin" above |
| Old API: `turn_detection="stt"` directly on `AgentSession` | Use `turn_handling=TurnHandlingOptions(turn_detection="stt", ...)` (livekit-agents v1.5+) |
| `continuous_partials` defaults to **`true`** (both the API and the LiveKit plugin, as of June 2026) | ~1s partials during long turns. `continuous_partials=False` slows mid-turn partials to ~3s |
| TTS runs on the older `assemblyai-tts-1`, or a newer language such as Japanese is refused | `livekit-plugins-assemblyai` **1.9.1 and earlier** send `assemblyai-tts-1` unless you set `model`. Pass `model="assemblyai-tts-1-1"`, or use **1.9.2+**, where it is the default |
| Spaces between characters in Japanese, Chinese or Cantonese transcripts (`こ ん に ち は`) | Plugin **1.9.1 and earlier** put a space after every word-boundary entry, and these languages get one entry per character. Use **1.9.2+**, which fixes it, or set `word_timestamps=False` on `assemblyai.TTS`. Korean isn't affected |
| Want faster barge-in / TTFT | `interruption_delay` defaults to `0` on `assemblyai-stt-3-7-realtime-agent` (256ms effective first partial; the server adds a fixed 256ms). Raise it (e.g. `500` → 756ms effective) for more confident first partials |
| `mode`, `voice_focus`, `previous_context_n_turns` changed via `update_options()` | Connect-time only in the plugin; set them on `assemblyai.STT(...)` |

You can update `prompt`, `keyterms_prompt`, `min_turn_silence`, `max_turn_silence`, `continuous_partials`, and `interruption_delay` mid-session via `stt.update_options(...)` — e.g. raise `max_turn_silence` during entity dictation, or lower `interruption_delay` when the agent is speaking for faster barge-in.

LiveKit automatically forwards the agent's spoken replies to the STT as `agent_context` (on by default, livekit-agents 1.6.6+, and on LiveKit Inference 1.8.3+), so the STT knows what question the user is answering (see Context Carryover in `streaming.md`). Opt out with `AgentSession(..., stt_context_options={"forward_chat_context": False})`. The plugin's old `agent_context_carryover` param is **deprecated**. `language_codes` (max 10) is plugin-only; LiveKit Inference doesn't take it yet.

---

## Pipecat Integration

### Setup

```bash
# pipecat-ai 1.17.0+ defaults to the newest STT model.
# Older versions default to an older model, so upgrade the plugin instead of naming a model.
# AssemblyAITTSService needs 1.15.0+.
pip install "pipecat-ai[assemblyai,openai,silero]>=1.17"
# or swap the LLM provider:
pip install "pipecat-ai[assemblyai,anthropic,silero]>=1.17"
```

Configure the service with `settings=AssemblyAISTTService.Settings(...)`. The older `connection_params=AssemblyAIConnectionParams(...)` is **deprecated** (removed in Pipecat 2.0), and it can't carry newer fields like `mode`, `voice_focus`, `language_codes`, or `agent_context`. **Leave `model` out**: from `pipecat-ai` **1.17.0** the service defaults to the newest model. Older versions default to an older model, so upgrade the plugin instead of naming a model.

### Turn Detection Modes

#### AssemblyAI's built-in turn detection (recommended)

```python
import os

from pipecat.services.assemblyai.stt import AssemblyAISTTService

stt = AssemblyAISTTService(
    api_key=os.getenv("ASSEMBLYAI_API_KEY"),
    settings=AssemblyAISTTService.Settings(
        # No model on purpose: the plugin picks the newest one. Don't add one from memory.
        mode="balanced",  # or set min_turn_silence / max_turn_silence explicitly
    ),
    vad_force_turn_endpoint=False,  # AssemblyAI controls turns
)
```

#### Pipecat-controlled (Pipecat's default)

```python
stt = AssemblyAISTTService(
    api_key=os.getenv("ASSEMBLYAI_API_KEY"),
    settings=AssemblyAISTTService.Settings(
        # No model on purpose: the plugin picks the newest one. Don't add one from memory.
        min_turn_silence=100,
    ),
    vad_force_turn_endpoint=True,  # Default — Pipecat's VAD + Smart Turn control turns
)
```

In Pipecat mode, VAD + Smart Turn analyzer controls endpointing. `max_turn_silence` is always forced equal to `min_turn_silence`, and a `ForceEndpoint` message is sent to AssemblyAI when VAD detects silence.

### Keyterms and Prompting

```python
stt = AssemblyAISTTService(
    api_key=os.getenv("ASSEMBLYAI_API_KEY"),
    settings=AssemblyAISTTService.Settings(
        # No model on purpose: the plugin picks the newest one. Don't add one from memory.
        keyterms_prompt=["Xiomara", "Saoirse", "Pipecat", "AssemblyAI"],
        prompt="Dental office scheduling call.",  # combinable with keyterms_prompt on U3 Pro models
    ),
)
```

### Dynamic Mid-Session Updates

```python
from pipecat.frames.frames import STTUpdateSettingsFrame

await task.queue_frame(
    STTUpdateSettingsFrame(
        delta=AssemblyAISTTService.Settings(
            keyterms_prompt=["NewName", "NewCompany"],
            min_turn_silence=200,
            max_turn_silence=3000,
        )
    )
)
```

In `pipecat-ai` 1.12, only `agent_context` and `language_codes` are applied **live**, via `UpdateConfiguration`. Changing any other setting (keyterms, prompt, silences, `mode`, …) makes the service **reconnect** the WebSocket, which drops the server-side conversation history. The last `agent_context` is re-seeded on reconnect.

### Speaker Diarization

```python
stt = AssemblyAISTTService(
    api_key=os.getenv("ASSEMBLYAI_API_KEY"),
    settings=AssemblyAISTTService.Settings(
        # No model on purpose: the plugin picks the newest one. Don't add one from memory.
        speaker_labels=True,
    ),
    speaker_format="<Speaker {speaker}>{text}</Speaker {speaker}>",
)
```

### Text-to-Speech (`AssemblyAITTSService`)

```python
import os

from pipecat.services.assemblyai.tts import AssemblyAITTSService

tts = AssemblyAITTSService(
    api_key=os.getenv("ASSEMBLYAI_API_KEY"),
    settings=AssemblyAITTSService.Settings(voice="aai-montgomery"),
)

# Another language: pick a voice recorded in it, and set language to match the text
japanese_tts = AssemblyAITTSService(
    api_key=os.getenv("ASSEMBLYAI_API_KEY"),
    settings=AssemblyAITTSService.Settings(
        voice="aai-kanon",
        language="japanese",  # the full name: 1.18.0 and earlier don't convert Language.JA or "ja"
    ),
)
```

- `model` can stay unset: the service then runs on the API's default, `assemblyai-tts-1-1`.
- Always name a `voice`: the service's own default can change between releases.
- To change voice or language mid-call, queue a `TTSUpdateSettingsFrame(delta=AssemblyAITTSService.Settings(...))`. The service reconnects with the new settings.
- For the EU data zone, set `url="wss://tts.eu.assemblyai.com/v1/ws"`.

### Pipecat Pitfalls

- **TTS languages (`pipecat-ai` 1.18.0 and earlier):** `Language` values and codes are converted to the names the API needs only for English, Spanish, German, French, Italian and Portuguese. For the other 19 languages, pass the full English name as a string, such as `"japanese"`.
- **TTS spacing (`pipecat-ai` 1.18.0 and earlier):** in Japanese, Chinese and Cantonese, transcripts and the saved LLM context get a space between characters (`こ ん に ち は`). Before showing a transcript, remove spaces that sit between two Han, hiragana or katakana characters, and keep the rest. Korean isn't affected.
- `prompt` and `keyterms_prompt` **can** be combined on U3 Pro models (`assemblyai-stt-3-7-realtime-agent`, `universal-3-6-pro`); older Pipecat releases rejected the combination client-side. On Universal Streaming models only `keyterms_prompt` applies.
- The agent's replies are fed back as `agent_context` **automatically** by Pipecat's context aggregator. Set `agent_context` in `Settings` only to seed the opening line, and call `update_agent_context()` only in custom pipelines. `previous_context_n_turns=0` disables the automatic feed. The plugin clips `agent_context` to ~1500 characters.

---

## Barge-In / Interruption Handling

Monitor `SpeechStarted` events from AssemblyAI:
```json
{"type": "SpeechStarted", "timestamp": 14400, "confidence": 0.79}
```

On detection: stop TTS playback immediately, switch to listening mode, wait for full turn before responding.

---

## Dynamic Configuration by Conversation Stage

Both frameworks support updating parameters mid-session without reconnecting:

| Stage | Configuration |
|-------|--------------|
| Caller identification | Boost specific names via `keyterms_prompt` |
| Entity dictation (email, phone) | Increase `max_turn_silence` to 3000ms |
| Yes/no questions | Use prompt anticipating short responses |
| Payment collection | Boost card brand terms + extend silence |

---

## Latency Optimization

1. **Set `min_endpointing_delay=0`** in LiveKit STT mode — default 500ms is additive
2. **Use 16kHz sample rate** — higher rates don't improve accuracy
3. **Synchronize VAD thresholds** — set both local VAD and AssemblyAI `vad_threshold` to 0.3
4. **Avoid audio preprocessing/noise cancellation** before sending to AssemblyAI — artifacts cause more harm than background noise
5. **Only enable features you need** — skip `speaker_labels` unless required
6. **Use dynamic configuration** to adjust silence only when needed

### Latency Breakdown

| Component | Latency |
|-----------|---------|
| Network transmission | ~50ms |
| Speech-to-text processing | 200-300ms (sub-300ms P50) |
| `min_turn_silence` check | 100ms+ (configurable) |
| `max_turn_silence` fallback | 1000ms+ (only if no terminal punctuation) |

---

## Telephony Integration

Phone calls reach a voice agent through the framework: a SIP trunk into LiveKit rooms, or a carrier's media stream into a Pipecat transport. The reference agents above show phone calling end to end (the Pipecat agent answers Twilio Media Streams). Telephony audio is 8 kHz G.711; for any other carrier, check the current docs rather than assuming support either way.

### Telnyx — Via LiveKit
A Telnyx SIP trunk routes phone calls into LiveKit rooms, and the LiveKit agent uses `assemblyai.STT(...)` as above. Configure inbound/outbound trunks and dispatch rules.

### Telnyx — Via Pipecat
WebSocket media streaming with TeXML, using Pipecat's `FastAPIWebsocketTransport` with a `TelnyxFrameSerializer` (there is no `TelnyxTransport` class). **Critical: Telnyx uses 8kHz audio**, not 16kHz:

```python
import os

from pipecat.serializers.telnyx import TelnyxFrameSerializer
from pipecat.transports.websocket.fastapi import (
    FastAPIWebsocketParams,
    FastAPIWebsocketTransport,
)

transport = FastAPIWebsocketTransport(
    websocket=websocket,  # the FastAPI WebSocket Telnyx connected to
    params=FastAPIWebsocketParams(
        audio_in_enabled=True,
        audio_out_enabled=True,
        audio_in_sample_rate=8000,
        audio_out_sample_rate=8000,
        serializer=TelnyxFrameSerializer(
            stream_id=stream_id,
            inbound_encoding="PCMU",
            outbound_encoding="PCMU",
            call_control_id=call_control_id,  # needed for auto hang-up
            api_key=os.getenv("TELNYX_API_KEY"),
        ),
    ),
)
```

---

## Scaling

- Free tier: 5 new streams/minute
- Pay-as-you-go: 100 new streams/minute
- No hard cap on concurrent streams
- Automatic 10% capacity increase every 60 seconds at 70%+ utilization

---

## Accuracy Enhancement Priority

1. **Keyterms prompting** (highest impact) — up to 100 terms, max 50 chars each
2. **Dynamic configuration updates** — contextual adaptation per conversation stage
3. **Silence threshold tuning** — entity preservation
4. **Avoid preprocessing noise cancellation** — artifacts hurt more than noise
