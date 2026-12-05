# ElevenLabs skill

An ElevenLabs usage guide for Claude Code. It covers Eleven v3 prompting and audio tags (tested
in production), notes on Eleven v4 from the official documentation, voice settings, Voice Design,
instant and professional voice cloning, Text-to-Dialogue, sound effects, music, Studio and the API
with streaming. It also records production lessons, such as writing numbers and abbreviations out
in full for non-English text.

The skill loads when you mention ElevenLabs, narration, voiceover or voice design.

## Install

In Claude Code:

```
/plugin marketplace add denizpan/elevenlabs-skill
/plugin install elevenlabs-skill@elevenlabs-skill
```

## Customise for your project

The skill holds platform knowledge and general technique. It knows nothing about your voices,
your characters or your budget. Put those in the `CLAUDE.md` file at the root of your project;
they win on conflict. Copy this block and fill it in:

```markdown
## Voice rules for this project (ElevenLabs)

- Voices: <role, voice name, voice ID> (the skill reads IDs from here, never from memory)
- Model: <for example: eleven_v3 for narration>
- Settings: <stability mode, any other fixed setting, seed policy>
- Language and pronunciation: <language code, how names are spelled or sounded out, numbers written out>
- Output: <audio format, folder, file naming>
- Budget: <who approves generations>
```

Never paste an API key into a prompt or into `CLAUDE.md`. Set it as the `ELEVENLABS_API_KEY`
environment variable; the code Claude writes reads it from there.

Official guidance is restated in the guide's own words, and each reference file names its source
pages and the date they were read. The prompting lessons were tested on Eleven v3; the Eleven v4
notes come from the documentation as of 2026-12-04 and have not been tested in production. Check
the current ElevenLabs documentation for critical jobs.

This is an independent guide. It is not affiliated with or endorsed by ElevenLabs.

## Related

- [kling-ai-skill](https://github.com/denizpan/kling-ai-skill): Kling AI video guide
- [translation-bible](https://github.com/denizpan/translation-bible): professional translation and natural writing standards
- [turkce-dil-uzmanlari](https://github.com/denizpan/turkce-dil-uzmanlari): Turkish and English language experts
- [denetci-ajani](https://github.com/denizpan/denetci-ajani): an independent auditor agent that checks work before it is called done (in Turkish)
- [chatgpt-claude-bridge](https://github.com/denizpan/chatgpt-claude-bridge): a local mailbox that lets Claude Code and Codex leave each other messages

## Licence

MIT. See `LICENSE`.

---

ElevenLabs ses rehberi (İngilizce). ElevenLabs, seslendirme ya da ses tasarımı söz konusu
olduğunda yüklenir. Kendi projene uyarlamak için "Customise for your project" bölümündeki bloğu
projenin kökündeki `CLAUDE.md` dosyasına kopyalayıp doldur: sesler ve ses kimlikleri (voice ID),
model, ayarlar, dil ve telaffuz, çıktı ve bütçe kuralları.
