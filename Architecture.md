# Architecture Overview

One reusable product, two apps that prove it out:

| | What it is |
|---|---|
| 🧩 **[`@showcase/sdk`](SDK-Overview)** | The chat-driven personalization engine — typed page model, chat panel, theming, persistence. |
| ▶️ **[YouTube clone](YouTube-Architecture)** (`apps/web`) | Next.js host on real YouTube data. |
| 🎧 **[Spotify clone](Spotify-Architecture)** | CRA + Hono host (a [fork](Spotify-Architecture)). |

The two apps share **zero** personalization code — they just configure the SDK differently.

## The core loop
```
visitor types in <ChatPanel>  →  POST /api/chat (createChatHandler)
   →  Claude returns tool calls → typed Patches (streamed back)
   →  <PersonalizationRoot> applies patches → your components re-render
   →  persistence.write(...) → reload-safe, per-mode
```

You define **what's editable** (a theme schema + section schemas); the SDK derives the Claude tools, prompt, and validators from them. Deep dive: [Concepts](Concepts).
