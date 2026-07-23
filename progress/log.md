# Progress log

Dated entries — what shipped, when, and why. Newest first.

## 2026-07-23 — Deployed to production (app.gbicloud.in)

Live at **https://app.gbicloud.in** on the existing aaPanel server (shared
with other unrelated sites). Full detail in
[../deploy/production.md](../deploy/production.md); operational runbook and
scripts in `biz_app-frontend/deploy/`.

Summary:

- Backend (Node/Express) runs as a `nohup` process on port 4002, proxied by
  nginx at `/api`.
- Frontend is served as static files directly by nginx (no Node process —
  it's a plain SPA build, not SSR).
- PostgreSQL 18 was already running on the server via aaPanel's
  `pgsql_manager`; created a dedicated `bizflow_db` database/user rather than
  reusing another project's.
- Ran the full migration + seed — super admin and all demo tenant accounts
  are live (see [../docs/login-credentials.md](../docs/login-credentials.md)).
- Two real bugs found and fixed along the way (not scope creep — both
  blocked a working production build/schema):
  - `schema.sql` required the `pgcrypto` extension, unavailable on this
    server's Postgres build; removed it since `gen_random_uuid()` is native
    since PG13 (see roadmap decisions log).
  - `tsc` build failed on 13 unused dead-code mock-data functions in
    `industryData.ts`, left over from before the app used the real API;
    deleted them.
- Verified via public curl (home page, API proxy, static assets, SPA
  deep-link fallback, blocked `/backend` and `/frontend` paths) and a
  headless-Chromium smoke test (login flow, dashboard render, zero console
  errors).

## 2026-07-23 — Repo split into frontend / backend / planning-hub

Previously `biz_app/` contained the Vite frontend at its root and the
Express backend nested under `server/`, as a single uncommitted (no git)
folder.

Restructured to:

- `biz_app-frontend/` — the Vite/React app (was repo root)
- `biz_app-backend/` — the Express API (was `server/`)
- `biz_app-planning-hub/` — this hub (docs, deploy, planning, tasks,
  progress, skills)

Each now has its own independent git repo and its own `node_modules`
(reinstalled fresh rather than moved, to avoid stale native binaries).

No application code changed — `VITE_API_URL` (frontend) and `PORT`
(backend) still point at each other over `localhost`, so both still run
exactly as before, just from new folders.
