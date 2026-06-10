# Watch Page & Player

[`components/site/WatchPage.tsx`](https://github.com/StanfordCS194/spr26-Team-17/blob/main/personalized-youtube/apps/web/components/site/WatchPage.tsx): YouTube's two-column watch layout rebuilt in Tailwind.

- **Player:** the real YouTube **embed iframe** (`/embed/{id}?autoplay=1&rel=0`) in a 16:9 frame.
- **Metadata:** title, channel avatar + subscriber count, Subscribe pill, Back.
- **Up next:** reuses the current section's videos; clicking swaps the player in place.
- **Comments:** fetched live via `/api/yt/comments` with an `idle|loading|ok|error` state machine.
- URL syncs to `?v=` for shareable links + working back button.
