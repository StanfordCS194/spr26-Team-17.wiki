# Onboarding & Local Setup

Welcome! The codebase lives under [`personalized-youtube/`](https://github.com/StanfordCS194/spr26-Team-17/blob/main/personalized-youtube) — a pnpm monorepo with one engine (`@showcase/sdk`) and two reference hosts (YouTube + Spotify clones).

## Prerequisites
- **Node 20+** and **pnpm 9+** (`corepack enable && corepack prepare pnpm@9 --activate`)
- An [Anthropic API key](https://console.anthropic.com)
- A [Supabase](https://supabase.com) project (free tier)
- *(YouTube real-feed)* macOS + Chrome logged in to YouTube

## Setup
```bash
cd personalized-youtube
pnpm install
cp .env.example .env        # Anthropic + Supabase keys (both apps read this file)
pnpm migrate                # apply the Postgres schema
```

## Run
```bash
pnpm --filter @showcase/web dev        # YouTube clone → :3000
pnpm --filter spotify-client server    # Spotify API → :8787
pnpm --filter spotify-client start     # Spotify app → :3001
```

Next: [Architecture](Architecture) · [Getting Started (SDK)](Getting-Started) · full [README](https://github.com/StanfordCS194/spr26-Team-17/blob/main/personalized-youtube/README.md).
