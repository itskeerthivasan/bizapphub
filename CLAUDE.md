# BizFlow — Project Context

This is the **one source of truth** for the BizFlow project. If you're working
in `biz_app-frontend` or `biz_app-backend` and need context beyond that repo's
own code, it lives here. Read this file first, then the linked docs as needed.

## What this project is

BizFlow is a multi-tenant business-management SaaS (donors/CRM/billing/etc.,
with per-industry labeling — NGO, spa, clinic, dev agency, and more). Live in
production at **https://app.gbicloud.in**.

## Repo layout

Three sibling folders, each its own independent git repo:

- [`../biz_app-frontend`](../biz_app-frontend) — React 19 + TypeScript + Vite SPA
- [`../biz_app-backend`](../biz_app-backend) — Node.js + Express + PostgreSQL API
- `../biz_app-planning-hub` (this folder) — no application code; docs, deploy
  runbooks, planning, tasks, progress log, skills

Frontend and backend are **not** a monorepo/workspace — they share no code,
only talk over HTTP. Don't assume changes in one require touching the other
unless the API contract itself changes.

## Where to look for what

| Question | Look here |
|---|---|
| How is the system architected? | [docs/architecture.md](docs/architecture.md) |
| How do I run it locally? | [deploy/local-setup.md](deploy/local-setup.md), [skills/run-app.md](skills/run-app.md) |
| What env vars does each side need? | [deploy/environment-variables.md](deploy/environment-variables.md) |
| Where/how is it deployed in production? | [deploy/production.md](deploy/production.md) |
| What are the demo/login credentials? | [docs/login-credentials.md](docs/login-credentials.md) |
| What's planned / decided architecturally? | [planning/roadmap.md](planning/roadmap.md) |
| What's the current backlog? | [tasks/backlog.md](tasks/backlog.md) |
| What's shipped recently, and why? | [progress/log.md](progress/log.md) |

## Working conventions

- **Update this hub, not just code, when something changes the shared
  picture** — a new env var, a deploy change, an architectural decision, a
  finished task. The hub decays fast if only code changes get tracked.
- **Production deploy scripts live in `biz_app-frontend/deploy/`** (not
  here) — they need to be colocated with the repo they build/ship. This
  hub's [deploy/production.md](deploy/production.md) is the narrative
  summary; the frontend repo's `deploy/README.md` is the operational detail
  for actually running a redeploy.
- **Real secrets never live in this hub or in git.** Production credentials
  are in `biz_app-frontend/deploy/secrets.sh` (gitignored, local-only). Docs
  here reference where a secret lives, never the value itself.
- **The production server (`app.gbicloud.in`) hosts other unrelated sites**
  on the same aaPanel box — any server-side change must stay scoped to this
  app's docroot/ports. See [deploy/production.md](deploy/production.md) for
  the exact boundaries.
- Before making a nontrivial architectural call, check
  [planning/roadmap.md](planning/roadmap.md)'s decisions log — it may already
  be settled, with rationale.
