# Progress log

Dated entries — what shipped, when, and why. Newest first.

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
