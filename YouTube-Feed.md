# Home Feed & Category Chips

- **Home feed:** `getHomeFeed()` walks the real `youtubei` home + continuations to ~30 videos + shorts + the account's real category chips.
- **Category chips** ([`components/templates/CategoryChips.tsx`](https://github.com/StanfordCS194/spr26-Team-17/blob/main/personalized-youtube/apps/web/components/templates/CategoryChips.tsx)): each chip carries a real `params` token → `/api/yt/browse` swaps the grid videos.
- **Infinite scroll:** the grid pages via continuation tokens.

Chip/category browses are cached; continuation/pagination calls are not (see [Caching](YouTube-Caching)).
