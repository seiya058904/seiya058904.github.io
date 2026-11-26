# Repository Guidelines

## Architecture & Gotchas
- No frontend build, lint, or format step; `design-system/` predates the latest redesign (`6f47e72`). For Worker changes also read `ppt-likes-api/AGENTS.md`.
- **Script order (no bundler)**: keep `js/comments-config.js` before `js/auth.js`/`js/comments.js`, and `js/ppt-catalog.js` before `js/main.js`.
- **Desktop vs mobile variants**: `index.html` + `css/style.css` (WebGL backgrounds) and `mobile.html` + `css/mobile-legacy.css` (`assets/page-bg.webp`, no WebGL) are separate surfaces — verify parity when changing shared features. Both CSS files use chronological override blocks; append narrow final overrides unless full consolidation is requested.
- **Coordinated CSP + CORS**: any new external origin requires updating CSP across HTML files AND Worker CORS (`ppt-likes-api/wrangler.jsonc` / `cors.ts`).
- **Supabase SQL**: `supabase/` has no migration runner; review and apply SQL (including `supabase/harden_comments_permissions.sql`) manually only when authorized.
- **Adding a new card**: sync `data-like-id` across `index.html`, `mobile.html`, `js/ppt-catalog.js`, and `ppt-likes-api/src/allowedLikeIds.ts` (requires Worker redeploy before live likes/comments work); update hardcoded PPT counts in `tests/ppt-discovery.test.js`, `tests/scroll-reveal.test.js`, and `README.md`; verify `GET /api/comments?itemId=<id>`.

## Commands & Verification
- Start static preview first (`npx serve . -l 4173`), then run `npm test` (15 suites, `tests/ppt-discovery.test.js` expects port `4173`).
- For UI changes verify desktop + `390x844` mobile layout/CSP; for Worker changes run `npm run typecheck` in `ppt-likes-api` and verify `/api/health`, CORS, and auth contracts.
- **Playwright pin**: keep `playwright` exact `1.64.1` in `package.json` (no `^`/`~`/`latest`) with Chromium build `1248` in `%LOCALAPPDATA%\ms-playwright`; never upgrade, downgrade, or download a second browser without explicit dependency authorization.

## Accepted Decisions & Known Issues
- **KV likes & rate limit**: read-modify-write KV counters and approximate IP rate limiting are accepted trade-offs; do **not** introduce Durable Objects or migrate storage without explicit authorization (even though `ppt-likes-api/src/rateLimit.ts` mentions DO).
- **`localStorage` fallback**: falling back to session memory without resending the same like direction (losing state on refresh) is accepted.
- **Audit A08 (2026-10-24)**: pending sign-in can close a reopened signup modal (`js/auth.js:closeAuthModal`); intentionally deferred unless auth UI maintenance is explicitly authorized.

## Security & Authorization
- Public comments never select `user_email`; comment writes go through the Worker service role only. `js/comments-config.js` holds public config only; server secrets stay in Worker env/secrets.
- Never read, print, or commit `.env`, `.dev.vars`, or secrets. Explicit authorization is required before commits, pushes, deploys, releases, tags, DB/SQL writes, auth/permission/prod/billing changes, dependency installs, auto-fixes, or whole-repo formatting.
