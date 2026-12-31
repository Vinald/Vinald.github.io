---
layout: post
title: "Building Asterisk Audio & Transcription"
date: 2026-12-28
tags: [asterisk, ivr, tts, stt]
---

One recurring annoyance in IVR work: every call flow needs audio prompts, and every new prompt (a new menu option, a new language, a one-word tweak to existing wording) means someone has to produce a clean, Asterisk-compatible MP3 and drop it in the right place. Doing that by hand, per language, does not scale. So I built [Asterisk Audio & Transcription](https://github.com/Vinald/Asterisk-Audio-Transcription): a small web tool that turns text into IVR-ready prompts, and audio back into text, across whichever backend fits the job.

## What it actually does

Two workflows, one app:

**Text-to-speech**: type text (or upload a CSV of many), pick a language and voice, get back an Asterisk-ready MP3. Three backends, selected per request:

| Language coverage | Provider | Notes |
|---|---|---|
| English (12 voices) | Kokoro TTS | Local model, no internet, no API key |
| Luganda, Swahili, Acholi, Ateso, and 14 more | Sunbird AI | Cloud, 48 speakers across 17 languages |
| Swahili (4 voices) | edge-tts | Microsoft neural cloud, no API key |

**Speech-to-text**: upload an audio file, get a transcript back, with optional per-segment timestamps. Also backend-selectable: Sunbird AI (51 African languages), local faster-whisper (~90 languages, auto-detect), or the OpenAI Whisper API.

Here's roughly how a text-to-speech request gets routed:

<div class="mermaid">
flowchart LR
    A[Text + language + voice] --> B{Which backend?}
    B -->|English, no key needed| C[Kokoro TTS - local model]
    B -->|Luganda/Swahili/Acholi/...| D[Sunbird AI - cloud]
    B -->|Swahili, no key needed| E[edge-tts - cloud]
    C --> F[sox: convert to Asterisk-ready MP3]
    D --> F
    E --> F
    F --> G[Atomic write to media/]
</div>

## The gotcha that actually matters: audio format

Asterisk is picky about prompt audio, and three TTS backends producing three different sample rates, channel counts, and encodings isn't something you want callers to notice. Every generated file gets piped through `sox` to normalize it into one consistent, Asterisk-ready format regardless of which backend produced it: 48 kHz mono MP3, every time.

## Bugs that only show up when you go looking

Most of this app's interesting bugs didn't show up from normal use. They showed up from a deliberate full-project review (shipped as v1.2), going file by file asking "what's the worst input this could get." A few worth remembering:

- **Partial file writes under concurrency.** Two requests for the same filename, or a failed conversion mid-write, could leave a half-written MP3 on disk. Fix: `sox` now writes to a temp file first, then atomically renames it onto the final path, so a reader never sees a partial file, win or lose.
- **Integer wraparound clicks.** Kokoro's raw audio samples weren't clamped before the int16 conversion. An out-of-range sample wraps instead of clipping, which sounds like a sharp click in the output: exactly the kind of artifact that's obvious on a phone call and invisible in a quick local test.
- **Filename sanitization eating valid names.** A filename like `ivr-press1-mp3` (no dot) got mangled into `ivr-press1-.mp3` by the sanitizer. Edge cases in "clean this user input" code are always this shape: the fix that's obviously correct for 99% of inputs quietly breaks the 1% you didn't think to type during testing.
- **Error messages leaking internals.** Exceptions returned to API callers weren't being truncated the same way existing `sox` stderr output already was, meaning a stack trace could leak an internal file path or hostname to whoever's calling the API. Small inconsistency, real information-disclosure risk.
- **Defensive parsing applied unevenly.** The Sunbird transcription path handled a missing field defensively; the OpenAI Whisper path doing the structurally identical job did not, and could throw a bare `KeyError` on the same kind of malformed response. Same category of input, different robustness: the kind of asymmetry that only shows up when you line both code paths up side by side.

None of these were found by a user filing a bug report. They were found by treating my own finished project the way I'd want someone to treat a production health system: assume the input will eventually be wrong, and go looking for where that breaks things before it does it on its own schedule.

## Shipping it

Multi-arch Docker images (amd64/arm64) publish to GHCR on every version tag, so running it doesn't require building locally. The two mounted volumes matter: `media/` is where generated prompts land, and `models/` is where Kokoro's weights get cached after the first download, so neither one disappears on a container restart.

```bash
docker run -d --name asterisk-audio -p 8000:8000 \
  --env-file .env \
  -v "$(pwd)/media:/app/media" \
  -v "$(pwd)/models:/app/models" \
  ghcr.io/vinald/asterisk-audio-transcription:latest
```

English (Kokoro) and Swahili (edge-tts) work with zero API keys out of the box. Everything else, including the wider language coverage and the cloud STT backends, is opt-in via an `AUTH_TOKEN` or `OPENAI_API_KEY` in `.env`.

If you're generating IVR prompts across multiple languages by hand right now, this is the tool I wished existed before I built it.
