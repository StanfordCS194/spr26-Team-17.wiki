# Modes (Save-Slots)

A **mode** is an independent (config + chat history) pair a visitor can name and switch between — the SDK [chat panel](Chat-Panel) ships the pills.

- **DB:** the `modes` table; `preferences` and `chat_turns` carry `mode_id` ([migration `0002_modes.sql`](Database-Schema)).
- **Server:** `/api/modes` (list/create + set the active cookie), `/api/modes/active` (switch). [`lib/modes.ts`](https://github.com/StanfordCS194/spr26-Team-17/blob/main/personalized-youtube/apps/web/lib/modes.ts) resolves the active mode (explicit → `mode_id` cookie → Default).
- **Client:** the SDK panel tracks the active mode; the YT wrapper mirrors it into the `mode_id` cookie so SSR renders the right slot.
