# Anthropic & Prompt Caching

The chat call (Claude Opus) is structured so [Anthropic prompt caching](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching) reuses the expensive prefix. Four segments, stable → volatile:

1. **Role + tool definitions** — stable across everyone.
2. **Schema catalog** — changes only when a schema changes.
3. **Editing rules + few-shots** — changes only when `promptHints` change.
4. **Per-visitor state** — page snapshot + recent prefs (not cacheable across visitors).

Anything appended *before* segment 4 busts the cache for everyone, so per-visitor state goes last. First request warms the cache (~seconds); the rest are fast/cheap. Details: [Concepts](Concepts).
