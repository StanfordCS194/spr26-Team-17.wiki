# Spotify — Hono Server

[`server/index.ts`](https://github.com/StanfordCS194/spr26-Team-17/blob/main/personalized-youtube/spotify-react-web-client/server/index.ts) — a Hono backend with no local-machine dependency:

- **`POST /api/chat`** — the SDK's `createChatHandler(host)`.
- **Modes/page/reset/history** — thin routes over the SDK persistence (mode-aware).
- **`/api/lyrics`** — [LRClib](https://lrclib.net) synced lyrics ([Lyrics](Spotify-Lyrics)).
- **`/api/music-video`** — `youtubei.js` (anonymous) for an official-video background.

Persistence is Supabase ([`server/host.ts`](https://github.com/StanfordCS194/spr26-Team-17/blob/main/personalized-youtube/spotify-react-web-client/server/host.ts) wires `supabasePersistence`).
