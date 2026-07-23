# Production deployment

Live at **https://app.gbicloud.in**. Deployed 2026-07-23.

This is the narrative summary — for the actual deploy scripts and full
step-by-step operational detail, see
[`../../biz_app-frontend/deploy/README.md`](../../biz_app-frontend/deploy/README.md).
Keep that file authoritative for anything script-related; update both if the
high-level picture here changes.

## Server

aaPanel-managed Ubuntu 24.04 box at `root@195.250.20.52`, hosting several
unrelated sites. Only `app.gbicloud.in`'s docroot, ports, and nginx rewrite
conf were touched — nothing else on the box was modified.

## What runs where

| Component | How | Where |
|---|---|---|
| Frontend | Static files (Vite `dist/`), served directly by nginx | `/www/wwwroot/app.gbicloud.in/` (docroot root) |
| Backend | Node process, `nohup` + PID file (no pm2 on this server) | port `4002`, proxied via nginx `/api` |
| Database | PostgreSQL 18, already running via aaPanel's `pgsql_manager` | `127.0.0.1:5432`, db `bizflow_db` |

Frontend and backend source/build directories (`docroot/frontend/`,
`docroot/backend/`) sit inside the docroot but are nginx-blocked from direct
web access (`location ^~ /frontend { deny all; }` etc.) — only the built
static assets and the proxied API are reachable.

## Two deliberate deviations from the original plan

1. **Frontend has no Node process.** The original plan assumed a Node
   process per side (matching another app on this server), reserving port
   3002 for the frontend. Since this is a plain Vite SPA with no SSR need,
   it's served as static files by nginx instead — `vite preview` is
   explicitly documented as not production-ready, and a static SPA doesn't
   need a live process at all. Port 3002 went unused.
2. **`pgcrypto` extension removed from `schema.sql`.** The schema only used
   it for `gen_random_uuid()`, which has been built into PostgreSQL core
   since v13 — this server's Postgres 18 build doesn't ship the `pgcrypto`
   contrib module, and doesn't need to.

## Credentials

Real values are **not** duplicated here. They live in
`biz_app-frontend/deploy/secrets.sh` (gitignored, local-only) and, on the
server, in `docroot/backend/.env` (written once on first deploy, never
overwritten by redeploys).

- Super admin: `admin@bizflow.in` — password in `secrets.sh`
- Demo accounts: see [../docs/login-credentials.md](../docs/login-credentials.md)

## Redeploying

```bash
cd biz_app-frontend
deploy/deploy.sh              # full: nginx conf + backend + frontend + verify
deploy/deploy-backend.sh      # backend only
deploy/deploy-frontend.sh     # frontend only
```

All idempotent, safe to re-run any time.

## Verifying it's healthy

```bash
curl -I https://app.gbicloud.in/
curl https://app.gbicloud.in/api/__check__     # expect JSON 404 from backend, proves proxy works
ssh root@195.250.20.52 'curl http://127.0.0.1:4002/health'
ssh root@195.250.20.52 'ps aux | grep "[n]ode src/app.js"'
```

## Known follow-up (non-blocking)

Production JS bundle is a single ~1.09 MB chunk. Fine for now; if load time
becomes a concern, look at route-based code splitting (`React.lazy` per
page) in the frontend. Tracked in [../tasks/backlog.md](../tasks/backlog.md).
