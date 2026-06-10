# Real YouTube Data

The feed is the visitor's **real** logged-in YouTube account, fetched via [`youtubei.js`](https://github.com/LuanRT/YouTube.js) — no public API.

- **Cookie reader** ([`lib/innertube/chrome-cookies.ts`](https://github.com/StanfordCS194/spr26-Team-17/blob/main/personalized-youtube/apps/web/lib/innertube/chrome-cookies.ts)): snapshots Chrome's cookie SQLite, decrypts `encrypted_value` (AES-128-CBC; key from the macOS Keychain "Chrome Safe Storage").
- **Client** ([`lib/innertube/client.ts`](https://github.com/StanfordCS194/spr26-Team-17/blob/main/personalized-youtube/apps/web/lib/innertube/client.ts)): `Innertube.create({ cookie })`, then `getHomeFeed`, `getLibrary`, `getPlaylistVideos`, `searchVideos`, `getVideoComments`, … each mapped to the app's flat `Video` shape.
- **Fallback:** no Chrome / not macOS / not signed in → **anonymous** generic feed (the personalization layer still works).

First run triggers a one-time macOS keychain prompt → **Always Allow**.
