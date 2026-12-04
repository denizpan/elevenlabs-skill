# TTS Best Practices: Prompting, Audio Tags, Settings, Pronunciation, Long-form

Source: elevenlabs.io/docs/overview/capabilities/text-to-speech + /best-practices (read 2026-07-18). Official guidance is restated in our own words and the examples are ours. On 2026-12-04 the best-practices page was read again for the v4 notes and for the pause, pronunciation and normalization sections; the rest was not re-checked.

**Which model this file is about.** The prompting sections were written for and tested on Eleven v3. ElevenLabs has since released Eleven v4 and says the same techniques (voice choice, audio tags, punctuation, multi-speaker dialogue) carry over between v3 and v4. The v4 differences are collected in models.md and flagged here where they matter. They come from the documentation, not from our own production use.

## 1. Voice selection (the #1 quality lever)

- ElevenLabs' v3 guidance puts the choice of voice first: it has to sit close to the delivery you want. A shouting voice + `[whispering]` tag won't work on v3. (For v4 the docs say a voice can follow a tag for a delivery it was never recorded in, less reliably.)
- Neutral voices are most stable across languages and styles: a reliable baseline.
- For expressive IVC voices: include both neutral AND dynamic emotional samples in the training recording. For a targeted niche (e.g. sports commentary): keep emotion consistent throughout the dataset.
- PVCs are not fully tuned for v3 → for v3 features prefer an IVC or designed voice. (On v4 the docs list PVCs as fully supported.)

## 2. Eleven v3 prompting

### Stability modes (the most important v3 setting)
- **Creative**: the most emotional and expressive mode; it can hallucinate.
- **Natural**: balanced and neutral; stays closest to the original voice recording.
- **Robust**: very stable, but reacts less to directional prompts; behaves like v2.
- For maximum expressiveness with audio tags use **Creative or Natural**. Robust dampens tag response.

### Audio tags (v3 and v4, not the v2 models)
Emotion/delivery: `[happy] [sad] [excited] [angry] [annoyed] [appalled] [thoughtful] [surprised] [sarcastic] [curious] [mischievously] [deadpan] [nervously] [alarmed] [sheepishly] [dismissive] [warmly] [reassuring] [sympathetic] [professional] [questioning] [dramatically] [impressed] [delighted] [amazed]`
Non-verbal: `[laughs] [laughs harder] [starts laughing] [giggles] [chuckles] [wheezing] [stifling laughter] [cracking up] [sighs] [frustrated sigh] [exhales] [exhales sharply] [inhales deeply] [clears throat] [gasps] [happy gasp] [crying] [snorts] [swallows] [gulps] [whispers]`
Pacing: `[short pause] [long pause] [pauses]` (paragraph breaks and `...` are stronger and more reliable)
Sound events: `[applause] [clapping] [gunshot] [explosion] [leaves rustling] [gentle footsteps]`
Special/experimental: `[strong X accent]` (replace X), `[sings] [singing quickly] [woo] [robotic voice] [binary beeping]`
Dialogue flow: `[overlapping] [interrupting] [jumping in]`

Rules:
- Place a tag immediately before (or after) the dialogue segment it modifies.
- Tags must describe something audible, voice-only. Never scene directions: `[standing]`, `[grinning]`, `[pacing]`, `[music]` are wrong.
- Match tags to the voice's character: a serious professional voice responds badly to `[giggles]`.
- Combining tags works; experiment. The documented list is not exhaustive; descriptive emotional states often work.
- Experimental tags vary by voice; test before production.
- **Moderation in practice: sparse and purposeful.** Over-tagging produces overacted, grating audio. Tag only where the emotion actually shifts.

### Punctuation and structure (v3)
- Ellipses `...` add pauses and weight. Also signal trailing/interrupted delivery.
- CAPITALIZATION increases emphasis: "I told you NOT to open it."
- Standard punctuation = natural rhythm; short sentences = punchy delivery.
- Example: `"We waited SIX hours [sighs] ... and then they cancelled."`
- Text structure strongly influences output: natural speech patterns and clear emotional context beat stage directions.
- **No SSML `<break>` in v3.** Strongest pause tool: paragraph break; second: `...`. Do NOT fix pacing with the speed setting (v3 doesn't have one anyway; on v2 it stretches everything).

### Multi-speaker in plain v3 TTS
Format each line as `Speaker 1: [tag] text`. Assign distinct voices when using the Dialogue API instead (see dialogue-api.md). Interruptions: cut the interrupted line off with a dash; use `[overlapping]`/`[interrupting]`.

## 3. Voice settings (API `voice_settings`, v2 models + partial v3)

| Parameter | Range | Default | Effect |
|---|---|---|---|
| `stability` | 0-1 | 0.5 | Lower = broader emotion, more random; higher = monotonous, consistent. UI: 10-40 expressive, 70-100 flat. On v3 this maps to Creative/Natural/Robust. |
| `similarity_boost` | 0-1 | 0.75 | Adherence to original voice. High + poor source audio reproduces artifacts. NOT on v3. |
| `style` | 0+ | 0 | Style exaggeration. ElevenLabs recommends leaving it at 0 always: it adds latency and causes instability (speed drift, mispronunciation, extra sounds). |
| `use_speaker_boost` | bool | true | Subtle similarity gain, more compute/latency. NOT on v3. |
| `speed` | 0.7-1.2 | 1.0 | Extremes degrade quality. NOT on v3. |

Eleven v4 exposes only Stability and Similarity (plus Clone Strength when a PVC is selected). Style and Speed are not available on v4 (docs, 2026-12-04).

Consistency rule: one project = one voice + one settings block + same model across all chunks. Add same `seed` for extra cohesion.

## 4. Emotion without tags (works on v2 too)

- Narrative context steers delivery: `"The door was open," she said, her voice barely above a whisper.` BUT the model reads the narration aloud as well, so it has to be cut out of the audio afterwards if you don't want it. Explicit dialogue tags are more predictable than context alone.
- Pacing via narrative: `"We... we can still fix this," he said, slowing down, weighing every word.`
- Creative control techniques (official): narrative styling (write like a script), layered outputs (generate segments, mix in editor), phonetic experimentation (alternate spellings), manual post-editing, feedback iteration.

## 5. Pauses (v2 models)

- `<break time="1.5s" />`: max 3 seconds, v2 models only (neither v3 nor v4 accepts SSML breaks). Too many break tags in one generation → instability (speed variation, artifacts).
- Softer alternatives: dashes `-`/`--` for brief pauses, `...` for hesitation (less consistent than break tags).
- Websocket: SSML parsing needs `enable_ssml_parsing=true`.

## 6. Pronunciation control

### v3 and v4: inline IPA
- Wrap IPA in forward slashes inside the text, for example `/ʃɪˈvɔːn/` for the name Siobhan. No XML.
- On v3: ~80-90% consistency (not deterministic). The docs describe v4's IPA handling as more consistent, still varying by voice and phrase.
- Include stress markers ˈ and ˌ. Apply selectively; test with your voice.

### Flash v2 only: `<phoneme>` tags
- The docs (2026-12-04) say phoneme tags work only with `eleven_flash_v2`. Multilingual v2 does not support them: use alias tags there.
- `<phoneme alphabet="cmu-arpabet" ph="R EH1 D IH0 NG">Reading</phoneme>` for the English town, not the verb (or `alphabet="ipa"`).
- CMU Arpabet recommended for predictability. Stress numbers required (`AH0`, `EY1`).
- Works on individual words only; multi-word names need one tag per word.
- In Studio, phoneme dictionaries work on Eleven Flash v2 only.

### Alias tags + pronunciation dictionaries (all models)
- `<lexeme><grapheme>Cholmondeley</grapheme><alias>Chumley</alias></lexeme>`; expand acronyms the same way: WHO → "World Health Organization".
- Dictionaries: TXT or W3C .PLS; case-sensitive; only the FIRST matching replacement applies; max 3 `pronunciation_dictionary_locators` per request.

## 7. Text normalization (numbers, dates, symbols)

- Default: the best-practices page says normalization is enabled on all TTS models, while the models page says it is disabled by default on Flash v2.5 to keep latency low (both read 2026-12-04). Do not count on it for Flash.
- Capability differs hugely between models. ElevenLabs' own example: "$1,000,000" → Multilingual v2 reads "one million dollars", Flash v2.5 reads "one thousand thousand dollars".
- Problem inputs: phone numbers, currencies, dates, times, addresses, URLs, unit abbreviations, keyboard shortcuts, Roman numerals.
- Mitigations, in order: (1) use Multilingual v2; (2) pre-normalize with an LLM ("$18.75" → "eighteen dollars and seventy-five cents", "312-555-0142" → "three one two, five five five, zero one four two"); (3) regex/`inflect` preprocessing.
- Safest universal practice: **write numbers/symbols out as words in the target language yourself.**

### Abbreviations in non-English text: write them out (field-tested, Turkish)

The normalizer handles English abbreviations far better than other languages. In Turkish,
era and unit abbreviations are read wrong or spelled letter-by-letter:

| Written | Read as | Write instead |
|---|---|---|
| `MÖ 3000` | "mö" as a word, or "em-ö" | `Milattan Önce üç bin` |
| `MS 640` | same failure | `Milattan Sonra altı yüz kırk` |
| `13. yy.` | "yy" spelled out | `on üçüncü yüzyıl` |
| `vb.` `vs.` `bkz.` | letter salad | `ve benzeri` · `vesaire` · `bakınız` |
| `1.250 m` | thousands separator misread | `bin iki yüz elli metre` |
| `I. Ahmet` | "I" as English "eye" | `Birinci Ahmet` |

Rule: for any language other than English, **spell out every abbreviation, numeral and
symbol in the target language before sending.** Do not rely on `apply_text_normalization`.
Catch it with a pre-flight check in your generation script; a written rule gets forgotten,
a script does not.

- API: `apply_text_normalization` = auto|on|off. For Flash v2.5 the API reference read in July 2026 limited switching it on to Enterprise plans, while the models page on 2026-12-04 only says to set it to `on`; test it on your plan. `apply_language_text_normalization` (Japanese only, slow); `optimize_streaming_latency=4` disables the normalizer.

## 8. Long-form content

- Chunk at natural paragraph/scene boundaries. Troubleshooting guidance: keep sections **under ~800 characters** for stable quality (long single generations degrade).
- ElevenLabs lists Multilingual v2 as its most stable model for long-form generation.
- Eleven v4 accepts up to 100,000 characters per request and the docs say it keeps the speaker steady across long generations. We have not tested that; the chunking advice here comes from v3 and v2 work.
- **Stitching (v2 only, NOT v3):** pass `previous_text`/`next_text` strings, or `previous_request_ids`/`next_request_ids` (max 3 each, from the `request-id` response header). Request IDs expire after 2 hours; prior request must have fully completed; unavailable with `enable_logging=false`. Same model across chunks for best effect.
- v3 long-form: chunk (~250+ chars per chunk is fine and more stable than tiny fragments), same voice ID + settings + seed, join in post-production.
- Language drift: model infers language from text; short ambiguous chunks can drift. On v3 pin with `language_code` (e.g. `"tr"` for single Turkish words).

## 9. Troubleshooting

- Corrupt/muffled/glitchy audio → regenerate (2 free regens, fixes ~half of issues). Breath glitch at paragraph boundary → regenerate the preceding paragraph.
- Emotion mismatch → add tags or narrative context (then trim narrative in post).
- Mispronunciation → pronunciation dictionary / inline IPA; more common on multilingual models.
- Inconsistent volume/tone → source-audio problem: RMS -23 to -18 dB, true peak ≤ -3 dB, no noise/music.
- Unnaturally fast speech from a cloned voice → the training samples were rushed; re-record with longer continuous calm samples.
- UI auto-normalizes digits; API may not (model-dependent): write words.
