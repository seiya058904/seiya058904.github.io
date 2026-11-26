# Cloudflare Workers (`ppt-likes-api`)

- **Accepted KV trade-off**: likes KV read-modify-write concurrency and approximate IP rate limiting are intentional; do **not** introduce Durable Objects, D1, or storage migrations without explicit authorization.
- **Commands**: use `package.json` scripts (`npm run dev`, `npm run typecheck`, `npm run cf-typegen`). After editing bindings in `wrangler.jsonc`, run `npm run cf-typegen` — never hand-edit `worker-configuration.d.ts`.
- **Authorization & secrets**: `npm run deploy` / `wrangler deploy`, secret changes, and production mutations require explicit user authorization. Never read, print, or commit `.dev.vars` or `SUPABASE_SERVICE_ROLE_KEY`.
