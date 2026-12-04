# ElevenCreative Platform Products: Studio, Audiobooks, Flows, Dubbing, Avatars, Audio Native

Source: elevenlabs.io/docs/eleven-creative/* + image-video/avatars (read 2026-07-18, not re-checked since). Official guidance is restated in our own words. Product screens change often, and Eleven v4 arrived after this file was written, so model lists in Studio and Flows may have grown.

## ElevenCreative Studio (flagship timeline editor)

- Multi-track audio/video editor: video, narration, music, SFX, captions tracks.
- Models: Multilingual v2 (default), v3 (via Project Settings), Flash v2 (required for phoneme dictionaries).
- Project starts: upload media, faceless-video wizard, add captions, dubbing, voiceover, auto soundtrack, generate podcast (from .epub .pdf .txt .html .docx .xml .fdx or URL), narrate article ("Auto-assign voices" character detection), audiobook, blank.
- **Studio Agent** (video projects, web only, no API): conversational co-editor, frame-level analysis; Create mode (edits timeline) vs Plan mode (non-destructive). Token-billed + generation costs.
- Credits: Generate charges; **2 free regenerations per paragraph** (text/voice unchanged); export runs auto quality checks (volume, similarity, mispronunciation, missing/extra words) with up to 2 free auto-regens; playing existing audio is free; ungenerated paragraphs are charged at export.
- Narration sidebar: volume -30..+5 dB, fades, per-selection "Override settings", generation history (restore old takes), Enhance text, Remove background audio, Voice changer, **Actor Mode** (record your own performance to direct delivery).
- Breaks: default 1s, max 3s; newer models may override break tags; trim on the timeline for precise pauses.
- Settings defaults: Stability ~50, Similarity ~75, Speed 1.0 (0.7-1.2), Style 0 (recommended always), per-project character Alias names.
- Chapters auto-detect from documents (use Heading 1); EPUB is the recommended import format; verify imports, preserve line breaks.
- Export: MP3/WAV; plan-gated quality (Pro+ = 44.1kHz 16-bit WAV / 192 kbps MP3 "Ultra Lossless"); video export needs captions + video track; watermark-free video Creator+; metadata (Title/Author/ISBN/Description) embedded; single file or ZIP per chapter.
- Collaboration: read-only share links, timestamped comment threads, works for non-registered users.
- Keep sections under ~800 chars for stable long generations.

## Audiobooks

- Input: document/paste/URL. Paragraph-level generation per chapter; playing audio that is already generated costs no credits.
- Narration modes: Original audio (fixed voice) vs **Dynamic narration** (listener picks voice at playback; music/SFX excluded).
- Model changes don't update existing audio (regeneration costs). Phoneme rules English-model-only; alias rules all; first match wins; new generations only.
- Export: MP3/WAV, AAF timeline, subtitles; per chapter or full; ZIP or single.
- Publishing: ElevenReader (profile → metadata/cover → distribution → payout agreement → review), Spotify, InAudio, ElevenLabs Video, Audio Native.

## Flows (alpha) + Templates (beta)

- Node-based canvas chaining 50+ image/video models + TTS (incl. v3) + music + SFX + lipsync + upscale + composition nodes.
- Non-destructive re-runs per node; failed nodes NOT charged; re-run = new charge; downstream-only propagation. Costs shown on hover before Run.
- Flows Agent permissions: approve-each / auto-run / auto-under-cost-threshold.
- **Avatar node** lives here: batch personalized avatar videos (see Avatars below).
- API execution was announced for a later release; Flows was UI-only when read.
- Templates: packaged one-click flows; billed at the same model rates, with no markup on top.

## Dubbing

- 90+ languages, speaker detection, preserves original voices. Input: file upload or URL (YouTube, TikTok supported).
- Models: Dubbing v2 Alpha (default; per-minute USD pricing; API "coming"), v1 legacy (credit-based).
- **Cloning Strength** (default 7): higher = more voice similarity but may keep source accent; lower = more natural target-language delivery.
- Failed jobs fully refunded; stuck jobs cancelable. No live dubbing.
- **Dubbing Studio** (legacy, maintenance mode): per-clip transcription/translation editing, Fixed (duration preserved) vs Dynamic (length follows text) generations, clip/track cloning, voiceover + SFX tracks, Manual Dub via CSV (`speaker,start_time,end_time,transcription,translation`), export AAC/MP3/WAV/AAF/SRT/CSV.

## Avatars (Image & Video)

- Persistent visual identities (person/character/animal) + any ElevenLabs voice → talking-head video with lip sync. **All paid plans. UI + Flows only, NO API at launch.**
- Create: Image & Video → Avatar → New → upload **3-5 reference images from different angles** (or text prompt) → name → optional default voice.
- Styles: per-avatar variations (angle, outfit, background, lighting) via prompt or reference image, keeping core identity.
- Generate: select avatar → Create Lip Sync → choose voice → enter script → Generate speech (or reuse a TTS generation from History) → optional visual prompt → Generate. Platform auto-picks lip-sync model (changeable). Video length = audio length.
- Pricing follows Image & Video structure (varies by lip-sync model, resolution, duration).
- Image & Video generally: beta; free tier images only (3/day); video needs paid plan; many models US-restricted (Kling, Seedance, Seedream, Wan, OmniHuman); resolutions 480p-4K; durations 2-20s model-dependent; batch max 4; aspect ratios 21:9...9:21; export MP4 (H.264/H.265, up to 4K upscaled) / PNG; Topaz upscale 1x-4x; lipsync via OmniHuman 1.5 (image+audio) or Veed LipSync (video+new audio); Enterprise workspaces have all models disabled until admin approval.

## Audio Native

- Embeddable auto-narration player for web pages. Setup: Audio Tools → Audio Native → colors → **URL allowlist** (required; per-page or domain) → copy HTML snippet. Voice + model in Settings; pronunciation dictionaries supported; listener analytics included.
- API: `elevenlabs.audio_native.create(name=...)` → returns `html_snippet`. CMS guides exist for React, Ghost, Squarespace, Framer, Webflow, WordPress, Wix.

## Other tools

- **Voiceover Studio:** sunset date 2026-05-15 per the docs; use ElevenCreative Studio instead.
- **Audio Detector:** checks for Google DeepMind SynthID watermark (applied to all free-tier TTS + select premium features; nothing before June 2026 carries it; detects only ElevenLabs watermarks). Legacy AI Speech Classifier = statistical, false positives possible.
- **Transcripts editor:** WYSIWYG, word-level timing ("align words" after edits), speaker management, export text/JSON/HTML/SRT/VTT.
- **Subtitles editor:** separate from transcript; red/green rule validation (chars/line, lines, cue duration; editable rules); SRT/VTT export only; cues can't overlap.
- **Productions (human services):** human-edited transcripts $2.00/min, subtitles from $2.20/min, dubs, audiobooks; languages incl. English + Turkish; productions@elevenlabs.io.

## Playground quick facts

- TTS playground: 5,000-char input, auto-normalizes digits.
- Voice Changer playground: <50 MB, <5 min.
- SFX playground: 4 effects per generation, MP3 44.1kHz / WAV 48kHz downloads.
- Speech to Text: 3 GB max, 90+ languages, keyterm prompting (1,000 terms).
