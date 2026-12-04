---
name: elevenlabs
description: Complete ElevenLabs usage guide covering TTS (Eleven v3 prompting, Eleven v4 notes, audio tags, voice settings), Voice Design, voice cloning (IVC/PVC), Text-to-Dialogue, sound effects, music, avatars, Studio, API and streaming. ALWAYS use this skill for ANY ElevenLabs work in ANY project - generating narration or voiceover, writing v3 text with audio tags, designing a voice, cloning a voice, picking a model, making sound effects or music, dubbing, or calling the ElevenLabs API. Triggers - ElevenLabs, eleven_v3, eleven_v4, seslendirme, ses üret, voice design, ses tasarımı, ses klonlama, voice clone, audio tag, TTS, narration, voiceover, sound effect, ses efekti, dublaj, dubbing, text to dialogue.
---

# ElevenLabs Master Skill

A guide for all ElevenLabs work. Built from a full read of the official docs (elevenlabs.io/docs, read 2026-07-18) plus lessons from production use. Official guidance is restated in our own words; every reference file names its source pages and the date they were read.

**Where this skill stands on Eleven v4.** The prompting rules and the field-tested lessons below were written and tested on Eleven v3. ElevenLabs has since released Eleven v4 and now calls v3 the previous generation. The model line-up, Text to Dialogue and the v4 notes were added from the official docs on 2026-12-04 and have not been production-tested here. Platforms change fast: for anything that matters, check the current docs (`https://elevenlabs.io/docs/llms.txt` is the index).

**Project-specific rules override this skill.** Check the active project's CLAUDE.md and memory for locked voice IDs, model mandates (e.g. a project that always requires `eleven_v3`), and canon rules before generating anything. NEVER write a voice ID from memory, always read it from the project's own list.

**API key.** Read it from the `ELEVENLABS_API_KEY` environment variable. Never paste a key into a prompt, a script, a config file that gets committed, or a chat message.

## Reference files: read the one that matches the task

| Task | File |
|------|------|
| Pick a model, limits, languages, concurrency | `references/models.md` |
| Write text for TTS: v3 prompting, audio tags, punctuation, settings, pauses, pronunciation, normalization, long-form | `references/tts-best-practices.md` |
| Design a new voice from a text prompt | `references/voice-design.md` |
| Clone a voice (IVC/PVC), use the Voice Library | `references/voice-cloning-and-library.md` |
| Multi-speaker dialogue via API | `references/dialogue-api.md` |
| Sound effects, music, voice changer, voice isolator | `references/sfx-music-audio-tools.md` |
| API endpoints, params, streaming, websockets, latency | `references/api-and-streaming.md` |
| Studio, audiobooks, Flows, dubbing, avatars, Audio Native, transcripts | `references/platform-products.md` |

## The 12 rules that prevent 90% of failures

1. **Voice choice beats everything.** The single most important quality factor. A voice can't perform outside its character: a shouting voice won't whisper with a `[whispering]` tag, a calm clone can't do rage. Match the voice to the desired delivery FIRST, then prompt.
2. **Model per job:** `eleven_v4` = the current flagship per ElevenLabs: audio tags, 90+ languages, 100,000-char limit (from the docs, not tested here). `eleven_v3` = previous generation and the model this skill was tested on: expressive, audio tags, 70+ languages, 5,000-char limit, proven for narration, character work, audiobooks. `eleven_multilingual_v2` = most stable for long-form, best number reading, 10,000 chars, 29 languages. `eleven_flash_v2_5` = real-time (~100 ms median model latency), 40,000 chars, 32 languages, half price. `eleven_v4_turbo` = real-time v4. Before moving a project from v3 to v4, generate the same passage on both: voices can sound different.
3. **v3 does NOT support:** SSML `<break>` tags, `similarity_boost`, `speed`, `speaker_boost`, request stitching (`previous_text`/`next_text` → 400 error), websocket streaming. It DOES accept `language_code`. Control pacing with paragraph breaks, `...`, and audio tags instead. (v4 per the docs: no SSML, no Style, no Speed; settings are Stability and Similarity.)
4. **v3 stability is 3 modes, not a slider:** Creative (expressive, can hallucinate), Natural (balanced, closest to source), Robust (stable but ignores tags). For audio-tag expressiveness use Creative or Natural.
5. **Audio tags: few and purposeful.** `[excited] [whispers] [sighs] [laughs] [curious]` etc. Over-tagging = overacted, grating output. Tags must fit the voice's character. Place immediately before (or after) the segment they modify. Tags describe sound only, never scene directions like `[grinning]` or `[music]`.
6. **Punctuation is a control surface:** `...` = pause/weight, CAPS = emphasis, short sentences = punchy rhythm. Narrative guides like `she said sadly` WILL be spoken aloud: either use tags instead or trim in post.
7. **Style exaggeration stays at 0** (ElevenLabs recommends leaving it at 0 always) unless you have a tested reason; non-zero adds latency and instability.
8. **Long-form:** chunk at natural scene/paragraph breaks, keep sections under ~800 chars for stability, same voice + same settings + same `seed` across chunks. v2 models can stitch with `previous_text`/`previous_request_ids` (max 3, expire in 2h); v3 cannot; join chunks in post.
9. **Numbers and symbols:** write them out as words in the target language ("1" → "one"/"bir", "$" → "dollars"). Multilingual v2 normalizes best; Flash barely normalizes. For single foreign words on v3, pass `language_code` to prevent language drift.
10. **Voice Design: description = TIMBRE ONLY.** Performance directions in a description ruin the timbre; performance comes later via tags in TTS. Preview text sets the voice's permanent rhythm: a breathless preview bakes in a rushed voice forever. 3 previews per run; regenerate 3-4 times before blaming the prompt.
11. **Cloning: quality over quantity.** IVC: 1-2 min clean audio; MORE THAN 3 MINUTES CAN HURT. PVC: 30 min minimum, 2-3h ideal, Creator plan+, own voice only, 3-6h training. PVCs are NOT fully tuned for v3, so for v3 work prefer IVC or designed voices (the docs list PVCs as fully supported on v4). The clone mimics everything it hears: pace, breathing, noise, monotony.
12. **Regenerate before re-prompting.** Output is nondeterministic; the dashboard gives 2 free regenerations (same params), and by ElevenLabs' own benchmark a regeneration fixes roughly half of quality problems. Corrupt or muffled output usually just needs a regen, not a rewrite.

## Quick numbers (memorize-grade)

- Character limits: v4 = 100,000 · v3 = 5,000 · Multilingual v2 = 10,000 · Flash v2.5 = 40,000 · Dialogue API = 2,000 total, 10 unique voices as the safe ceiling (see dialogue-api.md)
- Voice Design: description 20-1,000 chars · preview text 100-1,000 chars · 3 previews · only preview-text credits charged
- SFX: `eleven_text_to_sound_v3` (newest; set `model_id` yourself), 0.5-30s (`duration_seconds`), `loop` for seamless ambience, `prompt_influence` default 0.3, 40 credits/sec when duration specified, WAV only for non-looping
- Music: 3s-5min, `music_v2_5` (newest) or `music_v2`, artist/band names in prompts are rejected
- Voice changer: max 5 min / 50 MB per segment · Voice isolator: max 1h / 500 MB
- SSML `<break time="1.5s"/>`: v2 models only, max 3s, too many = instability
- Speed setting range 0.7-1.2 (not on v3 or v4)
- Default (premade) voices were announced to expire on 2026-12-31 (read 2026-07-18, not re-checked)
- Free tier: 10k chars/month, non-commercial, no Voice Library via API, SynthID watermark on output

## Decision tree

```
Need speech?
├─ One narrator/character, quality matters → eleven_v4 (current flagship) or eleven_v3 (what this skill was tested on); compare both on your voice (models.md, tts-best-practices.md)
├─ Long audiobook, max stability, no tags needed → eleven_multilingual_v2
├─ Real-time / agent / bulk-cheap → eleven_flash_v2_5 (eleven_v4_turbo for expressive real time)
├─ Conversation between 2+ voices in one request → Text-to-Dialogue API (dialogue-api.md)
Need a NEW voice?
├─ Voice exists in the world (recordings available) → clone: IVC fast / PVC production (voice-cloning-and-library.md)
├─ Voice doesn't exist / fictional character → Voice Design (voice-design.md)
└─ Close-but-not-quite existing voice → Voice Remixing (own/designed voices only)
Need non-speech audio?
├─ SFX/ambience → sound effects API (sfx-music-audio-tools.md)
├─ Music → Eleven Music (check project rules first: a project may mandate a different music tool)
└─ Clean up noisy recording → Voice Isolator
Need video? → Avatars / Image&Video (platform-products.md; UI only, no API yet)
```

## Field-tested lessons (production experience on Eleven v3, not in the docs)

- **Child character voices:** Voice Design BLOCKS literal child descriptions ("seven-year-old boy" → Prohibited Use Policy). The filter is not beatable and shouldn't be. What works: describe a *cartoon character timbre*, "A youthful male cartoon character voice for a Pixar-style animated children's series. Boyish and warm..." Words that skew too young/thin: `bright`, `light`, `high`. Words that age the voice: `full-bodied`, `husky`, `rich`, `recording booth`. "Adult woman performing a young boy" (the industry-standard trick) does NOT land in ElevenLabs voice design.
- **Preview text needs breath.** Paragraph gaps and `...` in the preview text put breathing room into the voice's DNA. A wall of flowing text produces a voice that permanently rushes, and adding pauses to later TTS text will not fix it; you must redesign the voice.
- **Don't fix pacing with the Speed setting**: it stretches everything unnaturally. Fix pacing in the text (paragraph breaks, ellipses) or in the voice itself.
- **Softness vocabulary trap:** describing a voice as "soft/mellow" to warm up its timbre also slows its energy. Use timbre words (warm, round, full) and keep energy words (playful, lively) separate.
- **One story = one voice ID + one settings block** across every chunk, or the narrator audibly changes between scenes.
- **Character lines use the character's voice**, never a narrator voice, even for one line. Audiences notice instantly.
