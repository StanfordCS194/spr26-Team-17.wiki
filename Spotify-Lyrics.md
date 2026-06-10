# Spotify — Lyrics

Synced lyrics come from [LRClib](https://lrclib.net) via `/api/lyrics` → `{ synced: [{t, line}], plain, found }`. [`LyricsView.tsx`](https://github.com/StanfordCS194/spr26-Team-17/blob/main/personalized-youtube/spotify-react-web-client/src/components/Lyrics/LyricsView.tsx) renders karaoke-style, picking the active line from the Web Playback SDK position, with a client cache by track id.

This timed-lyrics track is the natural **anchor** for translated/dual-language captions (same model as [YouTube captions](YouTube-Captions)).
