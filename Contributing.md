# Contributing

pnpm monorepo: the engine (`@showcase/sdk`) + two reference hosts. Most changes land in one of those three.

## Setup & run
See [Onboarding](Onboarding).

## Where things live
- `packages/sdk/` — the engine ([docs](SDK-Overview))
- `packages/shared/` — Zod schemas the YouTube clone builds on
- `apps/web/` — [YouTube clone](YouTube-Architecture)
- `spotify-react-web-client/` — [Spotify clone](Spotify-Architecture)
- `supabase/migrations/` — append-only Postgres schema

## Before a PR
```bash
pnpm typecheck   # CI gates on this
pnpm lint
pnpm test
```
Keep changes scoped to one workspace; update SDK docs in the same PR; respect the [Conventions](Conventions). Full guide: [CONTRIBUTING.md](https://github.com/StanfordCS194/spr26-Team-17/blob/main/personalized-youtube/CONTRIBUTING.md).
