# Captions / Subtitles

Dual/multi-language captions, designed **anchor-first**: YouTube's native captions provide both the timestamps *and* the source text, so additional languages are a pure **translation** of the timed anchor cues (index-aligned, same timestamps) — no transcription, no time-sync guesswork.

- Shared design lives in the SDK (`core/captions`: `CaptionCue`/`CaptionTrack`, `translateCues`).
- Anchor source: `youtubei.js` `getTranscript()`; gated on a video having a caption track (auto-captions count).
- P1 (transcript panel) needs no player time-sync; live in-video overlay (iframe API) is a later phase.
