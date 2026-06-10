# Supabase Schema & Migrations

Append-only SQL in [`supabase/migrations/`](https://github.com/StanfordCS194/spr26-Team-17/tree/main/personalized-youtube/supabase/migrations) — run `pnpm migrate`.

| Table | Purpose |
|---|---|
| `sites` | per-page base `PageConfig` (jsonb) |
| `visitors` | cookie-anonymous UUID identity |
| `preferences` | append-only patches — `visitor_id, site_id, mode_id, patch, created_at` |
| `chat_turns` | transcript + cost/cache metrics, per `mode_id` |
| `modes` | parallel save-slots per (visitor, site) — see [Modes](YouTube-Modes) |

`0002_modes.sql` adds `modes` + backfills a "Default" mode and `mode_id` onto existing rows. The SDK's `supabasePersistence` reads/writes these.
