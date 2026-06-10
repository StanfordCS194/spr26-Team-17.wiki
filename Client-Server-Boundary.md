# The Client / Server Boundary

The SDK ships four entry points because of how React Server Components treat `'use client'`:

| Import | Use from | Runs on |
|---|---|---|
| `@showcase/sdk` | `PersonalizationRoot`, `ChatPanel`, hooks | **client** components |
| `@showcase/sdk/core` | `defineHost`, `defineTokens`, `defineFonts`, patch model | **server + client** (pure) |
| `@showcase/sdk/server` | `createNextHandler`, `createChatHandler` | **server** route handlers |
| `@showcase/sdk/supabase` | `supabasePersistence` | **server** |

**Rule:** any module that runs on the server — including a *schema imported by* a route — must import builders from `@showcase/sdk/core`. The root barrel bundles the client components and throws "called from the server" if you call its functions in an RSC. More: [Concepts](Concepts).
