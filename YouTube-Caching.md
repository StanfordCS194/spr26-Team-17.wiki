# Caching Layer

Server-side, keyed TTL caches over the `youtubei` reads (mirrors the Spotify clone's pattern) — [`lib/innertube/cache.ts`](https://github.com/StanfordCS194/spr26-Team-17/blob/main/personalized-youtube/apps/web/lib/innertube/cache.ts).

`withCache(key, ttlMs, fetcher, shouldCache)` memoizes; only successful (`kind:'ok'`) results are stored. Cached: home feed, library, playlist (`:id`), subscriptions, search (`:query`), comments (`:videoId`), video info, chip browses. **Not** cached: pagination/continuation pages (would risk stale infinite-scroll). Flushed together on session reset.
