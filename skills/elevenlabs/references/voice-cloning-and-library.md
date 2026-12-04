# Voice Cloning (IVC / PVC) and the Voice Library

Source: elevenlabs.io/docs/eleven-creative/voices/* + api concepts (read 2026-07-18). Official guidance is restated in our own words. The Eleven v4 remarks were added from the official Eleven v4 page on 2026-12-04; the rest was not re-checked.

## Choosing: IVC vs PVC

| | Instant Voice Cloning (IVC) | Professional Voice Cloning (PVC) |
|---|---|---|
| Mechanism | Few-shot conditioning at inference; no training | Fine-tunes model weights on your audio |
| Availability | Most plans, instant | Creator plan+, 3-6h training queue |
| Audio needed | 1-2 min clean (min 1 min; **>3 min can be DETRIMENTAL**) | 30 min minimum; **2-3 hours ideal**; split into ~30-min samples |
| Quality | Good; ceiling = reference audio; generalizes less across styles | Closest to the real voice; consistent across styles/emotion |
| Best for | Prototypes, speed, limited audio | Production, brand/real-person voices, distinctive accents |
| v3 / v4 support | Fine on v3 (recommended there); more accurate on v4 per the docs | NOT fully tuned for v3, lower quality on v3; fully supported on v4 after a v4 fine-tune started from My Voices |
| Library sharing | No | Yes (only PVC can be shared) |
| Whose voice | Consent confirmation checkbox | **Own voice only** + voice-captcha verification |

Note (IVC limitation): a clone made from calm narration can sound different when it is pushed into strong emotion. Very unusual accents that are rare in the training data → use PVC.

Eleven v4 changes several cloning behaviours (closer copies of the source, flaws included; native pronunciation in other languages; a Clone Strength slider for PVCs). See the v4 section in models.md.

## Audio requirements (both)

- Volume: RMS between **-23 dB and -18 dB**, true peak **-3 dB** (record peaks -6 to -3 dB, average ~-18 dB).
- No reverb, noise, music, artifacts, mouth clicks. Multiple samples OK; total runtime is what counts.
- Format: WAV 44.1/48 kHz 24-bit+ for recording; MP3 ≥128 kbps acceptable for IVC upload.
- **The AI mimics EVERYTHING it hears:** speed, inflection, accent, breathing pattern and strength, monotony, stutters, filler words. Monotone in = monotone out.
- Consistency is king: same tone/performance/quality across and within samples; wide pitch/volume fluctuation = unpredictable results.
- Record in the delivery style you want out (audiobook tone for audiobooks).
- Language: record in the language the clone will mainly speak; on v3 and the v2 models cross-language use keeps the source accent (v4 does not carry it over). Unsupported-language samples are rejected.

Recording setup guidance (official): XLR mic + interface (AT2020 or Rode NT1 + Focusrite, ~$300-500 total), pop filter mandatory, ~2 fists (~20 cm) from mic, speak at an angle (plosives), treated room (blanket fort OK), no post-processing or denoisers, REAPER/Audacity.

## IVC specifics

- UI flow: Voices → + → Instant Voice Clone → upload/record → name + labels → consent checkbox → Save.
- For expressive v3 use: include a broad emotional range in samples (neutral + dynamic).
- API: `POST /v1/voices/add` (multipart): `name`, `files[]`, `remove_background_noise` (default false; enabling it on clean audio makes quality WORSE), `description`, `labels`.

## PVC specifics

- Training 3-6h (queue-dependent). No singing (spoken voice only). Single speaker throughout. One consistent style.
- Verification (voice captcha): read prompts with same equipment/tone as samples. Fail → wait 24h or contact support.
- Built-in tools can remove noise and separate speakers (approximation: artifacts carry into training; prefer clean source).
- Latency note: PVC adds per-generation overhead; `use_pvc_as_ivc=true` is a documented speed workaround.

## Voice Library

- 10,000+ community voices; only PVCs are shareable. **Not available via API on free tier.**
- Search: name, keyword, voice ID, or upload an audio file (finds original + similar). Sorts: Trending, Latest, Most users, Character usage.
- Filters: Language (voices perform best in tagged language), Accent, Category (Conversational, Narration, Characters, Social Media, Educational, Advertisement, Entertainment), Gender, Age, Notice period, Live Moderation, Quality (Studio Quality = QA-reviewed, artifact-free).
- Saving a library voice does NOT consume a custom voice slot (slots = own creations: design + clones).
- **Notice period:** how long you keep access after the owner unshares (max 2 years; none = immediate loss). Using a voice locks in its notice period even without saving.
- **Live Moderation** (shield icon): generation-time prohibited-content checks; adds latency.
- My Voices badges: yellow tick = PVC, black tick = Studio-Quality PVC, lightning = IVC, no icon = Voice Design.
- Sharing: private link (+email allowlist) or "Publish to the Voice Library" (team review). Custom preview must be an existing generation of 70-150 chars. Governed by Voice Library Addendum (elevenlabs.io/vla).
- Naming rules: "Name - trait, trait", max 40 chars; NO real people/entities, handles, ALL CAPS, emojis, or the word "voice". Honest descriptions (spammy use-case stuffing → rejection).

## Payouts (sharing your PVC)

- Stripe Connect; requires active paid subscription; weekly payouts above ~$10 threshold (country-dependent); ~60-85 supported countries incl. Turkey. ElevenReader earnings need Studio Quality + "Available in ElevenReader" toggle. Metrics: My Voices → View Metrics. The docs cite more than $14M paid out to voice owners (figure read 2026-07-18).

## Compliance

- IVC consent confirmation is contractual; PVC is own-voice-only, verified. Terms: elevenlabs.io/terms-of-use, /safety, /vla. Questions: legal@elevenlabs.io.
