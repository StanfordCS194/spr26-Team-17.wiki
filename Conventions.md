# Conventions

These aren't style nits — breaking them breaks the system (full list in [CONTRIBUTING](https://github.com/StanfordCS194/spr26-Team-17/blob/main/personalized-youtube/CONTRIBUTING.md)):

- **🔑 Import boundary.** From any server-evaluated module (Next RSC, route handler, or a schema imported by one), import SDK builders from **`@showcase/sdk/core`**, never the root barrel (it carries a hoisted `'use client'`). See [The Client / Server Boundary](Client-Server-Boundary).
- **Zod schemas are the single source of truth** — React props, Claude tools, and validators all derive from one schema.
- **Migrations are append-only** and idempotent (`create … if not exists`).
- **Section IDs are stable** — never regenerate an existing section's `id`.
- **Keep props flat** — Claude edits `props.headline`, not `props.content.heading.text`.
- **Don't bust the prompt cache** — per-visitor state goes last in the system prompt.
