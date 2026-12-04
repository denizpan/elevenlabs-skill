# API Reference, Streaming, Websockets, Latency

Source: elevenlabs.io/docs/api-reference/text-to-speech/* + latency guides (read 2026-07-18). Official guidance is restated in our own words. On 2026-12-04 only the Flash latency figures, the `audio_effects` row and the Text to Dialogue websocket note were added from the models and Text to Speech overview pages; the API reference and the latency guides were not re-read.

## Core TTS endpoints

- `POST /v1/text-to-speech/{voice_id}`: full file in one response. Use when input text is fully known and you want one file.
- `POST /v1/text-to-speech/{voice_id}/stream`: SSE audio chunks. For text that is fully known in advance when playback should start as soon as possible. Also `stream-with-timestamps`.
- `wss://api.elevenlabs.io/v1/text-to-speech/{voice_id}/stream-input?model_id=...`: websocket, for text arriving in real time (LLM output). **No eleven_v3.** Not for prototyping or known-up-front text. The real-time v4 and v3 models (`eleven_v4_turbo`, `eleven_v3_conversational`) use a separate Text to Dialogue websocket, which this file does not cover.
- Auth header: `xi-api-key`. Regional bases: api.elevenlabs.io, api.us.elevenlabs.io, api.eu.residency.elevenlabs.io, api.in.residency.elevenlabs.io, api.sg.residency.elevenlabs.io.

## Request body (convert/stream)

| Param | Notes |
|---|---|
| `text` | required |
| `model_id` | default `eleven_multilingual_v2` |
| `language_code` | ISO 639-1. NOT supported by multilingual_v2 (ignored/error); v3 and flash accept it |
| `voice_settings` | `{stability, similarity_boost, style, use_speaker_boost, speed}`, see tts-best-practices.md |
| `seed` | 0-4294967295; approximate determinism |
| `previous_text` / `next_text` | prosody context strings (v2 only; v3 → 400). Ignored if request IDs supplied |
| `previous_request_ids` / `next_request_ids` | max 3 each; from `request-id` response header; expire 2h; prior request must be fully complete; not with `enable_logging=false` |
| `pronunciation_dictionary_locators` | max 3 `{pronunciation_dictionary_id, version_id}` |
| `apply_text_normalization` | auto/on/off (for flash_v2_5 see the normalization section in tts-best-practices.md) |
| `apply_language_text_normalization` | bool, Japanese only, slow |
| `use_pvc_as_ivc` | speed workaround for PVC latency |
| `audio_effects` | post-processing at no extra cost: filter preset, distance, environment (reverb), background noise, pan. Reverb or a non-zero pan makes the output stereo, and such requests are rejected with the mono `pcm_*`, `ulaw_*` and `alaw_*` formats. Also on Text to Dialogue (docs, 2026-12-04) |

Query: `output_format` (default `mp3_44100_128`), `optimize_streaming_latency` (0-4), `enable_logging` (false = zero retention, Enterprise; kills history + stitching).

Responses: 200 binary audio (`application/octet-stream`; stream = `text/event-stream`); 422 validation error. Useful headers: `request-id`, `character-cost`, `current-concurrent-requests` / `maximum-concurrent-requests`, `x-region`.

## Output formats

- MP3: `mp3_22050_32`, `mp3_44100_{32,64,96,128,192}`; 192 kbps needs Creator+.
- PCM (S16LE): `pcm_8000`...`pcm_48000`; 44.1k PCM needs Pro+.
- WAV: `wav_8000`...`wav_48000` (on some endpoints). μ-law/A-law 8kHz (telephony). Opus 48kHz 32-192 kbps.

## Websocket protocol

- Query params: `model_id`, `language_code`, `enable_logging`, `enable_ssml_parsing` (default false), `output_format`, `inactivity_timeout` (default 20s), `sync_alignment`, `auto_mode` (enable to generate ASAP instead of waiting for chunk schedule), `apply_text_normalization`, `seed`.
- Flow: init message `{"text": " "}` (single space) + optional `voice_settings`, `generation_config`, auth → text messages (end each with a space) → `{"flush": true}` at end of a turn → keep-alive `" "` → close with `""`.
- `generation_config.chunk_length_schedule`: default `[120, 160, 250, 290]` (chars buffered before each successive generation; entries 50-500). Keep defaults unless latency demands otherwise: smaller = faster + lower quality. Locked after first message; voice_settings must stay constant.
- Alignment responses: `chars`, `charStartTimesMs`, `charDurationsMs` (raw + normalized).

## Latency checklist

1. Flash v2.5 / v2 (median model latency ~100 ms / ~135 ms on the models page as of 2026-12-04, ~75 ms when first read in July; model time only, not TTFB).
2. `optimize_streaming_latency`: 1 ≈ 50% better, 2 ≈ 75%, 3 max, 4 = max + normalizer OFF (pronunciation risk).
3. Voice speed ranking: Default > Synthetic (designed) > IVC > PVC (`use_pvc_as_ivc` to mitigate).
4. Lower output quality format = faster. `style > 0` and `use_speaker_boost` add latency.
5. TTFB by region: NA/EU/SE-Asia 100-150ms; South/NE-Asia 150-200ms. Servers: USA, Netherlands, Singapore. Check `x-region`.
6. TTFA budget: network 20-200ms + server single-digit + inference ~75-135ms + player buffering ~500ms typical + app pipeline (LLM).
7. Streaming doesn't reduce inference time; it reduces PERCEIVED latency.

## SDKs

- Python: `pip install elevenlabs` → `from elevenlabs.client import ElevenLabs; elevenlabs.text_to_speech.convert(...)`, `.text_to_dialogue.convert(...)`, `.text_to_sound_effects.convert(...)`, `.text_to_voice.design(...)/.create(...)`, `.music.compose(...)`, `.audio_native.create(...)`.
- TypeScript: `@elevenlabs/elevenlabs-js` → camelCase equivalents (`textToSpeech.convert`, `textToDialogue.convert`...).
- API key: read it from the `ELEVENLABS_API_KEY` environment variable (the SDKs pick it up by default). Never hard-code a key or paste it into a prompt, a script or a commit. Keys: https://elevenlabs.io/app/settings/api-keys
- LLM-ready docs dumps: `https://elevenlabs.io/docs/llms.txt` and `llms-full.txt` (use these to re-verify anything in this skill against current docs).

## Cost control

- Character billing per request (`character-cost` header). Flash = 50% cheaper per char.
- Playing already-generated audio is free; regeneration charges EXCEPT the 2 free dashboard regens (identical params).
- Batch/pre-generate + host statically when the same audio is served repeatedly (pay once, instant playback). This is the default pattern for websites.
- SFX with explicit duration = 40 credits/sec; auto-duration billing not documented; prefer auto unless timing is critical.
- Voice changer + isolator: 1,000 chars per minute of audio.
