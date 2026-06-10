# Deployment

The apps run cleanly in the cloud in **anonymous / showcase mode** (full chat personalization + Supabase persistence).

⚠️ Serving a **logged-in real account** from a cloud host is constrained: the YouTube real-data path reads the *server machine's* Chrome cookies, which a serverless host doesn't have, and YouTube actively throttles datacenter IPs. So the real-data path is happiest running locally; cloud deploys use the anonymous feed.

- **YouTube clone** → Vercel-native; `createInnertube` falls back to anonymous when no cookies are present. Make the `better-sqlite3` import lazy so the native dep doesn't break the build.
- **Spotify clone** → already Dockerized; server has no local-cookie dependency. Deploy the Hono server + static build; set Spotify OAuth redirect for the prod domain.

Chat-route wiring for either: [Server](Server).
