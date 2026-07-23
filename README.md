# BizFlow — Planning Hub

Non-code hub for the BizFlow project. The application itself now lives in two
sibling folders:

- [`../biz_app-frontend`](../biz_app-frontend) — React 19 + TypeScript + Vite client
- [`../biz_app-backend`](../biz_app-backend) — Node.js + Express + PostgreSQL API

This folder holds everything *about* the project that isn't application code:
architecture notes, deployment guides, planning docs, task tracking, progress
logs, and reusable skills/playbooks.

## Structure

| Folder | Purpose |
|---|---|
| [`docs/`](docs) | Architecture, data model, conventions — how the system works |
| [`deploy/`](deploy) | Local setup, environment variables, deployment steps |
| [`planning/`](planning) | Roadmap, feature specs, open decisions |
| [`tasks/`](tasks) | Backlog and active task tracking |
| [`progress/`](progress) | Dated progress log — what shipped, when, why |
| [`skills/`](skills) | Reusable playbooks/runbooks for working on this project |

## Quick links

- [Architecture overview](docs/architecture.md)
- [Local setup](deploy/local-setup.md)
- [Progress log](progress/log.md)
