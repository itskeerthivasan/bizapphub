# Roadmap

Living document — high-level direction, not a commitment. Move items to
[`../tasks/backlog.md`](../tasks/backlog.md) once they're scoped enough to
work on.

## Now

- (empty — add current focus here)

## Next

- (empty — add near-term ideas here)

## Later / ideas

- (empty — add longer-term ideas here)

## Decisions log

Record notable architectural or product decisions here with a one-line
rationale, e.g.:

- 2026-07-23 — Split the single `biz_app` folder into
  `biz_app-frontend` / `biz_app-backend` / `biz_app-planning-hub`, each with
  its own git repo. Reason: frontend and backend were never actually coupled
  (no shared package, communicate only over HTTP) — separate repos make that
  explicit and let them be deployed/versioned independently.
- 2026-07-23 — Deployed to production at https://app.gbicloud.in. See
  [../deploy/production.md](../deploy/production.md).
- 2026-07-23 — Frontend is served as static files by nginx in production,
  not a Node process. Reason: it's a plain Vite SPA with no SSR need, and
  Vite's own `vite preview` is documented as not production-ready — static
  serving is simpler, faster, and has one less process to keep alive.
- 2026-07-23 — Removed `CREATE EXTENSION "pgcrypto"` from
  `biz_app-backend/src/db/schema.sql`. Reason: the production server's
  PostgreSQL 18 build doesn't ship the `pgcrypto` contrib module, and
  `gen_random_uuid()` (the only thing it was used for) has been built into
  Postgres core since v13 — the extension was unnecessary.
- 2026-07-23 — Deleted 13 unused per-industry mock-data-generator functions
  from `biz_app-frontend/src/data/industryData.ts` (dead code from before
  the app was wired to the real API — confirmed `generateSeedData`, the only
  live caller, was already a stub returning empty data). Removing them was
  required to get `tsc`'s unused-variable check to pass for a production
  build.
