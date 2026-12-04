# Voice Design: Creating Voices from Text Prompts

Source: elevenlabs.io/docs/eleven-creative/voices/voice-design + API reference (read 2026-07-18; the Voice Design page was read again on 2026-12-04), plus production lessons. Official guidance is restated in our own words. The example prompts are ours. The official page has its own table of example prompts with preview texts and guidance-scale values, and it is worth reading next to this file.

## Mechanics

- UI: Voices → My Voices → Add a new voice → Voice Design. API: `POST /v1/text-to-voice/design`.
- Each run generates **3 voice previews**. You are charged only the preview-text credits, once, even though 3 samples are made. Saving one preview consumes a voice slot.
- Two-step API flow: (1) `text_to_voice.design(...)` → 3 previews with `generated_voice_id`; (2) `text_to_voice.create(voice_name, voice_description, generated_voice_id)` saves it.
- Models: `eleven_multilingual_ttv_v2` (default, 29 langs) and `eleven_ttv_v3` (70+ langs; audio tags work in previews; supports `reference_audio_base64` + `prompt_strength`).
- Positioning: Voice Design = quick exploration/iteration. PVC is still the highest-quality voice type for production.
- Designed voices work with Eleven v3 and Eleven v4 and take audio tags. The docs warn that on v4 they may be less performative than on earlier models (2026-12-04).
- Voice Design voices canNOT be shared to the Voice Library.

## Hard limits

- `voice_description`: **20-1,000 characters** (required)
- `text` (preview): **100-1,000 characters** (optional; or `auto_generate_text: true`)
- Other API params: `loudness` (-1..1, default 0.5, 0 ≈ -24 LUFS), `guidance_scale` (default 5), `seed` (same seed + same inputs = same voice), `quality` (higher = less variety), `should_enhance` (AI-enhances description, default false), `stream_previews`, `output_format`.

## The description: write TIMBRE, not performance

**Rule learned the hard way: description = only what the voice IS (timbre, age band, accent, quality). Performance (speed shifts, "gets excited then whispers") belongs in TTS audio tags later. Performance directions in the description corrupt the timbre.**

The prompt structure ElevenLabs recommends (kept exactly, because the slots are the point):
```
Native <Language>. <Gender>, <Age range>. <Quality level>.
Persona: <2-5 words>. Emotion: <2-3 adjectives>.
<1-2 sentences about timbre, pacing, delivery>
```
Our example in that structure: "Native Turkish, Istanbul accent. Male, 45-55. Good quality. Persona: late-night radio host. Emotion: warm, unhurried, wry. Low, rounded timbre with a little grain, close to the microphone. Speaks at an easy pace and lets each sentence settle before the next one starts."

More descriptive = more accurate. A short prompt is fine for a neutral voice (one line naming a calm narrator is enough).

### Attribute vocabulary

What the documentation says each attribute responds to. The example phrases are ours.

- **Age:** name an age band (young adult, middle-aged, elderly) or a decade ("in her 40s", "a man in his 70s").
- **Tone/timbre:** single physical descriptors work: deep or low-pitched, smooth, rich, gravelly, raspy, nasal, shrill, airy, breathy, booming, resonant, light, thin, warm, mellow, tinny, metallic, buttery, throaty, harsh, robotic, ethereal.
- **Gender nuance:** describe the sound, not only the category: "a low, husky female voice", "a light, androgynous voice in the middle of the range".
- **Accent:** name a real region and a degree. The docs' tip: "thick" tends to give more consistent results than "strong". Examples: "a thick Glaswegian accent", "a slight Kentucky drawl", "a soft Welsh lilt", "a neutral Canadian accent". Avoid vague words such as "foreign" or "exotic". For fantasy characters, borrow a real-world accent: "a dwarf blacksmith with a thick Yorkshire accent, blunt and warm".
- **Pacing:** say it outright ("speaks slowly", "at a brisk pace") or describe how it feels: "measured, every word placed", "loose and chatty", "clipped and staccato", "uneven, with sudden stops and rushes".
- **Audio quality:** the documented quality levels are exact phrases: Ok quality / Good quality / Very good quality / Excellent quality / Studio quality / Broadcast quality. "Perfect audio quality" or "studio-quality recording" also push fidelity up. For lo-fi on purpose, leave quality words out or ask for it ("low-fidelity audio", "poor audio quality"), or name the medium (a voicemail, an old tape recorder). Two caveats from the docs: a quality phrase can make a very specific or niche prompt less accurate, and word order matters ("perfect audio quality" and "the audio quality is perfect" can give different results), so try both.
- **Character/profession shortcuts:** a role alone carries a lot of information: a pirate, a therapist, a TV announcer, an ogre.

### Pitfalls the documentation warns about

- Write "intonation" or "emphasis" when that is what you mean. The word "accent" can pull the voice into a different dialect.
- Keep effect words (reverb, echo, phone, tape) out of the description unless lo-fi is the goal. They can lower output quality.
- Name the language and the regional variant in the first sentence, so the voice does not drift.

## The preview text: it becomes the voice's DNA

- The documentation treats the preview text as a performance script: the voice tries to match its tone, pacing and emotional delivery.
- It must COMPLEMENT the description; contradiction (calm voice + angry text) = unnatural results.
- Longer preview text gives more stable and more expressive results, according to the docs. A full paragraph beats a short phrase.
- **Production lesson: put BREATH in the preview text.** Paragraph gaps + `...` pauses bake breathing room into the voice. A breathless wall of text creates a permanently rushed voice, and no later TTS text will fix it; the voice must be redesigned.
- With `eleven_ttv_v3`, audio tags work inside preview text (`[laughs]`, `[sighs]`...).

## Guidance Scale

- Documented behaviour: a higher value follows the prompt more strictly, at the risk of worse audio when the prompt is very niche. A lower value gives the model more freedom and costs prompt accuracy.
- Use LOW when performance/audio quality matters most; HIGH when accent or tone accuracy is paramount.
- Pattern in the official examples: character/creature voices 20-30%, accent- or quality-critical realistic voices 30-40%.

## Example prompts (ours)

Written for this guide to show the patterns above. They are starting points, not benchmarked results: run them, listen, change one thing at a time. The guidance-scale values follow the ranges the official examples use. Every preview is over the 100-character minimum.

- **High-energy character, in-character preview with CAPS (GS 25):** "A fast-talking male auctioneer in his 50s with a thick Kentucky accent. Punchy, nasal and bright." Preview: "SOLD, to the lady in the red hat! ... Now, who'll start me at FIFTY? Fifty, fifty, do I hear fifty? Sixty at the back, thank you sir! ... Going once, going TWICE..."
- **Creature, short description (GS 30):** "A small, grumbling cave troll with a croaky, damp voice." Preview: "Who goes there? [sniffs] ... This is MY bridge. Nobody crosses without paying. The toll is three shiny buttons... or one very large cheese."
- **Tiny character, one line is enough (GS 20):** "A proud little songbird, chirpy and thin." Preview: "Good morning, good MORNING! [giggles] ... I have been up for hours, you know. Somebody has to tell the whole garden that the sun is back."
- **Realistic and conversational, quality phrase first, v3 tags in the preview (GS 40):** "Excellent audio quality. A woman in her late 20s with a soft Dublin accent, talking at an easy pace, like catching up with a friend." Preview: "[laughs] No, listen... it wasn't even my idea. [exhales] I just said yes before I had thought it through, and now there are forty people coming on Saturday."
- **Genre voice (GS 20):** "A hushed nature documentary narrator, male, in his 60s, patient and close to the microphone." Preview: "Before the sun clears the ridge, the valley is already awake. ... A single heron stands at the water's edge, perfectly still, waiting for the first ripple."
- **Localized agent voices:** use the "Native <Language>..." structure shown above.

## Iteration discipline

- Every run gives 3 random previews. **Don't rewrite the prompt because one batch was bad; re-run 3-4 times first.** Only change the description when a specific describable flaw repeats.
- When iterating, change ONE attribute at a time; note which word caused which shift (words interact: adding "husky" can age a voice a decade).
- `seed` reproduces a voice exactly with identical inputs; record seeds for candidates you like.

## Child / young character voices (production lesson)

- Voice Design **blocks literal child descriptions** ("seven-year-old boy" → Prohibited Use Policy). The filter is intentional; do not try to evade it.
- What legitimately works for animation: describe a **cartoon character timbre**: "A youthful male cartoon character voice for a Pixar-style animated children's series. Boyish and warm, clear, with a little grain. Playful and curious, with a grin you can hear. Neutral American accent. Unhurried, leaving room between thoughts. Clean, close studio recording."
- Words that make a voice too thin/high: `bright` (any form), `light`, `high`, `slight rasp`, standalone `youthful` as a timbre word (use `boyish`).
- Words that age a voice into a slow adult: `full-bodied`, `husky`, `rich`, `weight`, `skilled voice actor`, `recording booth`.
- Words that cause gabbling: `fast`, `eager`, `impatient`, `words tumble out`.
- "Adult woman performing a young boy" (the Bart Simpson industry trick) does not land in ElevenLabs voice design: output reads as a woman.
- Softness trap: `soft/mellow` slows energy as well as warming timbre. Separate the axes: timbre = warm/round/full; energy = playful/lively.

## Voice Remixing (related feature)

- Transforms voices you own (IVC, PVC, designed) or library voices with infinite notice period. Adjusts gender, accent, style, pacing, audio quality via natural-language prompt. Original unchanged; creates a new variant; unlimited iterations.
- Prompt Strength: Low (subtle) / Medium / High (may change tonality) / Max (full transformation, changes the voice entirely).
- Output is a full-quality v3 voice model, backward compatible with other models. Priced by test-script length. Quality lands between IVC and PVC.
- NOT usable on arbitrary Voice Library voices (only own/default; library needs infinite notice period).
