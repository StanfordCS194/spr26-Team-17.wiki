# Library & Playlists

The **You** nav renders YouTube's Library — real saved playlists via `youtubei.js`.

- **Backend** ([`lib/innertube/client.ts`](https://github.com/StanfordCS194/spr26-Team-17/blob/main/personalized-youtube/apps/web/lib/innertube/client.ts)): `getLibrary()` reads `playlists_section` + Watch Later (`WL`) + Liked (`LL`) + history; `getPlaylistVideos(id)` returns a playlist's metadata + videos (with a raw `playlistVideoRenderer` fallback for the auto-playlists whose typed parse comes back empty).
- **Routes:** `/api/yt/library`, `/api/yt/playlist?id=`.
- **UI** ([`components/site/LibraryView.tsx`](https://github.com/StanfordCS194/spr26-Team-17/blob/main/personalized-youtube/apps/web/components/site/LibraryView.tsx)): a Playlists grid (cards) + a two-column detail view (sticky gradient panel + numbered rows). Capped to 5 playlists / 5 videos each to stay snappy.
