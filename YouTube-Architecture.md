# YouTube Clone — Architecture

A Next.js 15 (App Router) host built on [`@showcase/sdk`](SDK-Overview). The YouTube-shaped UI is data-driven: a typed `PageConfig` of sections renders through a [template registry](YouTube-Templates), and chat edits fold onto it as patches.

- **Host wiring:** [`apps/web/lib/personalization.ts`](https://github.com/StanfordCS194/spr26-Team-17/blob/main/personalized-youtube/apps/web/lib/personalization.ts) — `defineHost({ theme, sections, persistence, … })`.
- **Render path:** [`app/page.tsx`](https://github.com/StanfordCS194/spr26-Team-17/blob/main/personalized-youtube/apps/web/app/page.tsx) → [`lib/queries/page.ts`](https://github.com/StanfordCS194/spr26-Team-17/blob/main/personalized-youtube/apps/web/lib/queries/page.ts) loads the base config from Supabase, folds the visitor's patches (per [mode](YouTube-Modes)), and substitutes real videos from the [data adapter](YouTube-Data-Adapter).

Subsystems: [Data](YouTube-Data-Adapter) · [Feed](YouTube-Feed) · [Watch Page](YouTube-Watch-Page) · [Library](YouTube-Library) · [Modes](YouTube-Modes) · [Caching](YouTube-Caching) · [Captions](YouTube-Captions) · [Templates](YouTube-Templates).
