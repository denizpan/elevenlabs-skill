# Sound Effects, Music, Voice Changer, Voice Isolator

Source: elevenlabs.io/docs/overview/capabilities/{sound-effects,music,voice-changer,voice-isolator} + API refs (read 2026-07-18). Official guidance is restated in our own words and the prompt examples are ours. Model IDs and deprecation dates were re-checked against the models page on 2026-12-04; the capability pages themselves were not re-read.

## Sound Effects (Text-to-SFX)

- Models: `eleven_text_to_sound_v3` is the newest; per the docs it follows multi-part prompts and prompts with music or vocals better, and clips less on high-pitched sounds. `eleven_text_to_sound_v2` is still what you get when `model_id` is omitted, but it is deprecated, with removal announced for 2027-03-01. Set `model_id` yourself and compare both on your own prompts.
- Endpoint: `POST /v1/sound-generation`. SDK: `elevenlabs.text_to_sound_effects.convert(text=...)`.
- Each playground generation returns **4 options**; API returns one per call.

### Parameters
- `text` (required): the SFX description.
- `duration_seconds`: 0.5-30s (API; overview page says 0.1 min, trust 0.5). Default null = auto from prompt. **40 credits/second when duration is specified.**
- `prompt_influence`: 0-1, default **0.3**. High = literal; low = creative variation.
- `loop`: default false; seamless loop (supported on `eleven_text_to_sound_v2` and `_v3`) for ambience that must run past the 30s cap. **WAV (48 kHz) export only for NON-looping; loops are MP3.**
- `output_format`: mp3/pcm/ulaw/alaw/opus variants.

### Prompting SFX
- Use pro audio vocabulary; the model understands it:
  - **Impact** (collisions), **Whoosh** (air movement), **Ambience** (background atmosphere), **One-shot** (single non-repeating), **Loop**, **Stem** (isolated component), **Braam** (big brassy cinematic hit), **Glitch** (malfunction/jitter), **Drone** (continuous textured atmosphere).
- Sequence multi-part effects with "then": "Heavy rain on a tin roof, then a single thunderclap".
- Musical SFX: give BPM and key: "lo-fi boom-bap drum loop, 86 BPM", "muted trumpet stabs in D minor", "...bass stem, 92 bpm in G minor".
- Simple concrete prompts work: "Ceramic plate smashing on a tile floor", "boots crunching through fresh snow", "Sub-heavy cinematic braam, sci-fi".
- Raise `prompt_influence` for literal adherence; specify duration only when timing must be exact (that's when per-second billing kicks in).

## Eleven Music

- Text-to-music in any style; understands conversational + musical terminology. Check project rules first: a project may mandate a different music tool.
- Models: `music_v2_5` (newest; better quality and prompt adherence per the docs) and `music_v2`. `music_v1` is deprecated, with removal announced for 2027-01-31. Duration **3s-5min** via `music_length_ms`. API is paid-plans-only.
- v2 capabilities: section-by-section long-form composition, mid-track genre transitions, fast rap/complex vocals, inpainting, embedded SFX.
- **Copyright guard:** prompts naming artists/bands/copyrighted works → rejected (`bad_prompt` error with suggestions).
- Prompting: genre/era + instrumentation + mood + tempo + use case. Brevity boosts creativity (a prompt as short as "jingle for a bakery ad" works). Stems: "solo upright bass", "a cappella male choir". Control: "118 BPM", "in E minor", vocal qualities ("raw", "breathy", "aggressive"), "two voices trading lines", timing cues ("vocals enter at 0:20", "instrumental from 2:10 onward"), "instrumental only".
- Editor: add/drag sections, per-section include/exclude style lists, conversational edit bar; iterative build (30s intro first, then verse/chorus/bridge/outro).
- Export MP3 44.1kHz 128-192 kbps (Pro+ = studio-grade). Licensing: broad commercial clearance, per-plan details at elevenlabs.io/music-terms.
- Finetunes (v1 only when read in July 2026; with `music_v1` on its way out, check the current music docs): your own non-copyrighted audio, max 50 tracks, 10-600s each, ≤30 MB/track, ≤250 min total, ready in ~5-10 min; rejected (copyright-screened) finetunes are non-refundable. Division of labour: the Finetune sets the stylistic identity, the prompt sets content, mood, tempo, language and structure.

## Voice Changer (Speech-to-Speech)

- Re-voices audio while preserving the performance: whispers, laughs, cries, accents, emotional detail. Input cadence/language/accent transfer to output.
- Models: `eleven_multilingual_sts_v2` (29 langs; often beats English model even on English), `eleven_english_sts_v2`.
- Limits: **5 min / 50 MB per segment** (split longer). Billing: 1,000 characters per minute of audio.
- Params: `voice_id` (any voice incl. cloned/designed), `remove_background_noise` optional.
- Use cases: keep a human performance but change identity; consistent character voice across languages; fixing lines in recordings. Expressive input = better output.

## Voice Isolator (Audio Isolation)

- Strips background noise/music/interference → clean studio-quality speech. Audio AND video input.
- Formats: AAC, AIFF, OGG, MP3, OPUS, WAV, FLAC, M4A; video MP4, AVI, MKV, MOV, WMV, FLV, WEBM, MPEG, 3GPP.
- Limits: **500 MB, 1 hour max.** Billing: 1,000 chars per minute of audio.
- Caveat: not built for isolating vocals from music (may or may not work).
- API: `/v1/audio-isolation` (docs: api-reference/audio-isolation/convert).

## Speech to Text (adjacent)

- Dashboard transcription: 90+ languages, max **3 GB** file, language auto-detect, audio-event tagging (laughter, applause), **keyterm prompting up to 1,000 words/phrases** to bias recognition, renamable speakers, exports (text/JSON/HTML/SRT/VTT) → feeds the Transcript Editor.
