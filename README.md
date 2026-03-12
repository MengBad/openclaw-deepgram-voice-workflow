# OpenClaw Deepgram Voice Workflow

A public OpenClaw-compatible skill for Deepgram-based voice workflows.

## What it provides

- Speech-to-text with Deepgram STT
- Text-to-speech with Deepgram TTS
- A small end-to-end shell pipeline for audio-in, transcript-out, and optional MP3 reply generation

## Skill contents

- `SKILL.md`
- `scripts/deepgram-transcribe.sh`
- `scripts/deepgram-tts.sh`
- `scripts/deepgram-voice-pipeline.sh`
- `references/`
- `RELEASE-NOTES.md`

## Requirements

- `curl`
- `python3`
- `DEEPGRAM_API_KEY`

The scripts also try to read `DEEPGRAM_API_KEY` from `/root/.openclaw/.env` when present.

## Quick examples

Transcribe audio:

```bash
./scripts/deepgram-transcribe.sh /path/to/audio.ogg
```

Generate MP3 from text:

```bash
./scripts/deepgram-tts.sh "这是一段测试语音。"
```

Run the full workflow:

```bash
./scripts/deepgram-voice-pipeline.sh /path/to/audio.ogg --reply "Received. This is a test reply."
```

## Publishing flow

Recommended flow:

1. keep this repository as the public source of truth
2. tag a release such as `v0.1.0`
3. package and publish the skill to ClawHub from the skill directory

## Notes

- The STT script defaults to `model=nova-2` and `language=zh`.
- The TTS script defaults to `model=aura-2-luna-en`; override the model when a different voice or language is preferred.
- For non-OGG audio, pass an explicit content type to the STT script.
- See `RELEASE-NOTES.md` for the ClawHub publish gotcha discovered during the first public release.
