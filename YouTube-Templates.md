# Section Templates & Registry

Each YouTube-shaped region is a React component keyed by section `type` in the [registry](https://github.com/StanfordCS194/spr26-Team-17/blob/main/personalized-youtube/apps/web/components/templates/registry.tsx). Components are **config-driven** — e.g. [`VideoCard`](https://github.com/StanfordCS194/spr26-Team-17/blob/main/personalized-youtube/apps/web/components/templates/VideoCard.tsx) reads `theme.cardPreset`/tokens for aspect ratio, layout, hover, metadata — so chat edits reshape them with no code change.

Types include TopBar, Sidebar, CategoryChips, VideoGrid, RecommendedRow, ShortsRow, ContinueWatchingRow, MoodBoard, AmbientBackground, SubtitleTrack, and more. Each maps 1:1 to a Zod schema in `packages/shared` — see [Sections](Sections).
