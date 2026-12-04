# ElevenLabs Models: Selection, Limits, Languages

Source: elevenlabs.io/docs/overview/models + choosing-the-right-model (read 2026-07-18). The model table, related model IDs, character limits, concurrency table and the Eleven v4 section were re-checked against elevenlabs.io/docs/overview/models, the Eleven v4 page and the API model list on 2026-12-04. The choosing-the-right-model page and the plan facts at the bottom were not re-read. Official guidance is restated in our own words.

## Speech models comparison

| Model ID | Char limit (~audio) | Latency | Languages | Key traits |
|---|---|---|---|---|
| `eleven_v4` | 100,000 (~100 min) | not published on the models page | 90+ | Current flagship according to ElevenLabs (it arrived after this skill was first written). Highest quality and expressiveness, audio tags, multi-speaker dialogue, PVCs fully supported. No SSML, no Style, no Speed. Not production-tested here: see the v4 section below. |
| `eleven_v4_turbo` | not listed | ~100 ms median | 90+ | Real-time v4 with audio tags, aimed at agents. The docs say it is reached through the Text to Dialogue websocket. Not production-tested here. |
| `eleven_v3` | 5,000 (~5 min) | slower (large model) | 70+ | Previous generation (the flagship until v4). Audio tags, multi-speaker dialogue. No SSML breaks, no stitching, no websocket. Every rule marked v3 in this skill was tested on it. |
| `eleven_v3_conversational` | not listed | ~165 ms median | 70+ | Real-time v3 with audio tags, reached through the Text to Dialogue websocket. |
| `eleven_multilingual_v2` | 10,000 (~10 min) | medium | 29 | Most stable on long-form. Best text normalization (reads numbers correctly). Does NOT accept `language_code`. |
| `eleven_flash_v2_5` | 40,000 (~40 min) | ~100 ms median | 32 | 50% lower price/char. Numbers NOT normalized by default (see the normalization section in tts-best-practices.md). |
| `eleven_flash_v2` | 30,000 (~30 min) | ~135 ms median | English only | English-only Flash. Required for phoneme dictionaries in Studio. |
| `eleven_turbo_v2_5` / `eleven_turbo_v2` | n/a | n/a | n/a | DEPRECATED → use flash_v2_5 / flash_v2. |

Latency figures are the medians ElevenLabs publishes for the model alone, without network or application time. In July 2026 the docs gave ~75 ms for both Flash models; on 2026-12-04 they give ~100 ms and ~135 ms.

Related model IDs:
- Voice Design (text-to-voice): `eleven_multilingual_ttv_v2` (29 langs), `eleven_ttv_v3` (70+ langs)
- Speech-to-speech (voice changer): `eleven_multilingual_sts_v2` (29 langs, often beats the English model even on English), `eleven_english_sts_v2`
- Sound effects: `eleven_text_to_sound_v3` (newest) and `eleven_text_to_sound_v2` (still the default when `model_id` is omitted, deprecated, removal announced for 2027-03-01)
- Music: `music_v2_5` (newest), `music_v2`; `music_v1` is deprecated, removal announced for 2027-01-31
- Speech to text: `scribe_v3` (recorded audio), `scribe_v3_live` (real time); the `scribe_v2` family is still available, `scribe_v1` is deprecated
- Dubbing: Dubbing v2 Alpha (default), v1 legacy (not re-checked)

## Official selection guidance (2026-12-04)

- Quality first, content creation, audiobooks, video narration: `eleven_v4` or `eleven_multilingual_v2`.
- Low latency: `eleven_v4_turbo`. For agents the docs also list `eleven_flash_v2_5`, `eleven_flash_v2` and `eleven_multilingual_v2`, with `eleven_v4_turbo` as the most expressive of them.
- Bulk and cheap: Flash v2.5 (half the price per character).
- Voice changer: `eleven_multilingual_sts_v2`.
- v3 or v4: ElevenLabs calls v4 a net upgrade over v3 in almost every case and recommends switching, but also says a voice can sound quite different on v4 and that some people will prefer the v3 result. Generate the same passage on both with your own voice before you move a project.
- English-only content → English-only models are fine; anything else → multilingual models (read 2026-07-18).

## Eleven v4: what the documentation says

Added on 2026-12-04 from the official Eleven v4 page and the prompting guide. None of this has been production-tested by the authors of this skill; the field-tested lessons elsewhere in the skill come from Eleven v3.

- **Variants:** `eleven_v4` (highest quality) and `eleven_v4_turbo` (real time). The docs' own v4 code samples call the normal Text to Speech endpoint with `model_id: "eleven_v4"`; Text to Dialogue accepts v4 as well.
- **Voice settings:** only Stability and Similarity. With a PVC selected there is also a Clone Strength slider: low values smooth the voice a little and leave more room for performance, high values stay closer to the training recordings (useful for distinctive voices and accents). The docs suggest starting at 0%.
- **Not available on v4:** Style, Speed, SSML.
- **Audio tags:** supported, and described as followed more reliably than on v3, even for a delivery the voice was never recorded in (a voice that never whispered can still follow `[whispering]`, with less certainty). A tag can be mistaken for a sound-effect request, so describe the voice quality you want in the tag itself.
- **Pronunciation:** inline IPA between forward slashes works, and the docs call it more consistent than on earlier models. It still varies by voice.
- **Cloning:** IVCs are more accurate. PVCs are fully supported; an existing PVC has to be fine-tuned for v4 from My Voices before use. v4 copies the source closely, flaws included (noise, plosives, uneven volume), so clean recordings matter more than before. For now the docs recommend one speaking style per training set.
- **Accent handling changed:** when the text is in the voice's own language, the accent is kept. When the text is in another language, v4 speaks that language natively and does not carry the original accent over. This is the opposite of v3 and the v2 models. If a project depends on the carried-over accent, test before migrating.
- **Voice Design voices** work on v4 and take audio tags, but the docs warn they may be less performative there than on earlier models.
- **Languages:** 90+. `language_code` takes ISO 639-1 codes, and ISO 639-3 for languages without one (`ast`, `yue`, `ceb`, `fil`, `kam`, `ckb`).
- **Still changing:** ElevenLabs says the model is under active development and that behaviour may shift. Re-test from time to time.

## v3 feature gaps (critical)

Not supported on `eleven_v3`:
- SSML `<break time="x"/>` tags (use audio tags + `...` + text structure)
- `similarity_boost`, `speed`, `use_speaker_boost` settings (playground: "not available on Eleven v3")
- Request stitching: `previous_text` / `next_text` / request IDs → 400 `unsupported_model` (confirmed in production)
- Websocket streaming (`stream-input`)
- PVC voices are not fully tuned for v3 (the docs still say so on 2026-12-04); prefer IVC or designed voices for v3 work

Supported on v3: `language_code` (ISO 639-1); use it to pin the language of short/ambiguous text (e.g. single foreign words), audio tags, inline `/IPA/` pronunciation, `seed`.

v3 stability = 3 modes (Creative / Natural / Robust), not a 0-1 slider. See tts-best-practices.md.

## Languages

- **v3 (70+):** Afrikaans, Arabic, Armenian, Assamese, Azerbaijani, Belarusian, Bengali, Bosnian, Bulgarian, Catalan, Cebuano, Chichewa, Croatian, Czech, Danish, Dutch, English, Estonian, Filipino, Finnish, French, Galician, Georgian, German, Greek, Gujarati, Hausa, Hebrew, Hindi, Hungarian, Icelandic, Indonesian, Irish, Italian, Japanese, Javanese, Kannada, Kazakh, Kirghiz, Korean, Latvian, Lingala, Lithuanian, Luxembourgish, Macedonian, Malay, Malayalam, Mandarin Chinese, Marathi, Nepali, Norwegian, Pashto, Persian, Polish, Portuguese, Punjabi, Romanian, Russian, Serbian, Sindhi, Slovak, Slovenian, Somali, Spanish, Swahili, Swedish, Tamil, Telugu, Thai, **Turkish**, Ukrainian, Urdu, Vietnamese, Welsh. (This is the list the API returns for `eleven_v3`; the docs page names a few more, such as Burmese, Cantonese and Maltese.)
- **v4 family (90+):** the v3 list plus Amharic, Asturian, Burmese, Cantonese, Fula, Kamba, Lao, Luganda, Maltese, Maori, Mongolian, Occitan, Odia, Shona, Sorani Kurdish, Tajik, Uzbek, Wolof, Yoruba, Zulu (API model list, 2026-12-04).
- **Multilingual v2 (29):** English (USA/UK/AU/CA), Japanese, Chinese, German, Hindi, French (FR/CA), Korean, Portuguese (BR/PT), Italian, Spanish (ES/MX), Indonesian, Dutch, **Turkish**, Filipino, Polish, Swedish, Bulgarian, Romanian, Arabic (SA/UAE), Czech, Greek, Finnish, Croatian, Malay, Slovak, Danish, Tamil, Ukrainian, Russian.
- **Flash v2.5 (32):** the 29 above + Hungarian, Norwegian, Vietnamese.
- On v3 and the v2 models a voice must be trained/designed in the target language or its original accent bleeds through (an English clone speaking French keeps an English accent). v4 behaves differently: see the v4 section above.

## Concurrency limits by plan (Multilingual / Flash)

Free 2/4 · Starter 3/6 · Creator 5/10 · Pro 10/20 · Scale & Business 15/30 · Enterprise elevated.
- Queue wait adds ~50ms. Rule of thumb: concurrency 5 ≈ 100 simultaneous conversations.
- Monitor via response headers `current-concurrent-requests` / `maximum-concurrent-requests`.
- Text to Speech websocket connections count only during active generation. Text to Dialogue websockets are metered differently: each open connection holds one dialogue session from a separate pool for as long as it stays open.

## Plans and account facts

Read 2026-07-18, not re-checked.

- Free tier: 10,000 chars/month, personal non-commercial only, no Voice Library via API, SynthID watermark applied to TTS output.
- Commercial rights require a paid plan; you own the generated audio.
- Default/premade voices were announced to expire on **December 31, 2026** (being replaced with perpetual voices). Check that any premade voice ID you rely on still resolves.
- Output nondeterministic; `seed` (0-4294967295) gives approximate consistency, not a guarantee.
- 2 free regenerations per generation (dashboard, identical params).
- Regional API bases: api.elevenlabs.io (global), api.us.elevenlabs.io, api.eu.residency.elevenlabs.io, api.in.residency.elevenlabs.io, api.sg.residency.elevenlabs.io.
