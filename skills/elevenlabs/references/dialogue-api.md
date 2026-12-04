# Text-to-Dialogue API: Multi-Speaker Conversations

Source: elevenlabs.io/docs/overview/capabilities/text-to-dialogue + API reference (read 2026-07-18). Official guidance is restated in our own words and the example lines are ours. The overview page was read again on 2026-12-04 (models, speaker and length guidance); the API reference was not.

## What it is

- Generates expressive multi-voice dialogue. One request, multiple voices, natural interplay: overlapping dialogue, interruptions, varied emotional responses.
- Models: **Eleven v4 and Eleven v3**, with v4 recommended by ElevenLabs (docs, 2026-12-04). When this file was first written v3 was the only model, and it is the one our lessons come from.
- For: game conversations, podcast dialogue, audiobook scenes, character/emotional dialogue.
- **NOT for real-time agents** (batch API). May need multiple generations (nondeterministic; `seed` helps; dashboard gives 2 free regens with identical params).

## Endpoints

- `POST https://api.elevenlabs.io/v1/text-to-dialogue` (binary audio response)
- `POST https://api.elevenlabs.io/v1/text-to-dialogue/stream` (SSE stream, same body)
- Header: `xi-api-key`. Query: `output_format` (default `mp3_44100_128`), `enable_logging` (false = zero retention, Enterprise only).

## Request body

```json
{
  "inputs": [
    {"text": "[whispering] Did you lock the back door?", "voice_id": "VOICE_ID_A"},
    {"text": "[sighs] I... I thought YOU did.", "voice_id": "VOICE_ID_B"}
  ],
  "model_id": "eleven_v3",
  "language_code": "en",
  "settings": {"stability": 0.5},
  "seed": 12345,
  "apply_text_normalization": "auto"
}
```

- `inputs` (required): ordered lines; each `{text, voice_id}` (TS SDK: `voiceId`). `VOICE_ID_A` and `VOICE_ID_B` are placeholders: read real IDs from your own voice list, never from memory.
- `model_id`: `eleven_v3` or `eleven_v4`.
- `settings.stability` 0-1 (default 0.5) → Creative/Natural/Robust behavior as in v3 TTS.
- `pronunciation_dictionary_locators`: up to 3.
- `audio_effects`: places the whole conversation in a scene (phone line, café, large hall). API only (docs, 2026-12-04).
- SDKs: Python `elevenlabs.text_to_dialogue.convert(inputs=[...])`; TS `elevenlabs.textToDialogue.convert({inputs: [...]})`.

## Hard limits

- **Total characters across ALL `inputs[].text`: ≤ 2,000 per request.** The overview page words this as the ceiling for reliable generation. Longer scenes: split into multiple requests, stitch audio client-side.
- **Max 10 unique voice IDs per request** according to the API reference read on 2026-07-18. The overview page says there is no limit on the number of speakers; treat 10 unique voices as the safe ceiling until you have tested more.

## Writing natural dialogue

- Distinct voice per speaker, chosen for the role's emotional register (voice choice matters more than tags, as with all v3).
- Audio tags inline per line: `[cheerfully] [stuttering] [laughing] [whispering] [sarcastic] [curious] [excited] [crying] [mischievously] [giggling]` + audio events `[applause] [leaves rustling] [gentle footsteps]` + context tags like `[auctioneer]`.
- Interruptions: end the interrupted line with a dash or `...`; the model times cut-offs and reactions itself when the script reads naturally.
- Ellipses = trailing/hesitant; CAPS = emphasis; punctuation = rhythm (same v3 rules).
- For expressive dialogue voices on v3: IVC or designed voices (PVCs are not fully tuned for v3).

## vs plain TTS

| | TTS `/v1/text-to-speech/{voice_id}` | Dialogue `/v1/text-to-dialogue` |
|---|---|---|
| Voices per request | 1 | up to 10 unique |
| Char limit | 100,000 (v4) / 5,000 (v3) / 10,000 (v2) / 40,000 (flash) | 2,000 total |
| Conversational timing | manual | automatic (interplay, overlaps) |
| Models | all | eleven_v4, eleven_v3 |

Single-narrator content → plain TTS. True back-and-forth scenes → Dialogue API.
