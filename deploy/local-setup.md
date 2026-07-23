# Local setup

## Prerequisites

- Node.js 18+
- PostgreSQL 15+ (running on port 5432)

## 1. Install dependencies

```bash
cd ../biz_app-frontend && npm install
cd ../biz_app-backend && npm install
```

## 2. Configure environment

- Frontend: `biz_app-frontend/.env.local` → `VITE_API_URL=http://localhost:4000`
- Backend: `biz_app-backend/.env` (copy from `.env.example` if missing) — see
  [environment-variables.md](environment-variables.md) for the full list.

## 3. Create the database

```bash
psql -U postgres -c "CREATE DATABASE bizflow;"
```

## 4. Run migrations

```bash
cd ../biz_app-backend
npm run db:init
```

## 5. Seed the database

Creates the super admin account and demo tenants — see
[../docs/login-credentials.md](../docs/login-credentials.md).

```bash
cd ../biz_app-backend
npm run db:seed
```

## 6. Start the backend

```bash
cd ../biz_app-backend
npm run dev
```

Runs at `http://localhost:4000` (see `PORT` in `.env`).

## 7. Start the frontend

```bash
cd ../biz_app-frontend
npm run dev
```

Runs at `http://localhost:5174`.

## Common issues

**"Connection refused" on port 5432** — PostgreSQL is not running. Start it
via Windows Services (`postgresql-x64-18`) or `pg_ctl start`.

**"password authentication failed"** — check `DB_PASSWORD` in
`biz_app-backend/.env` matches your PostgreSQL password.

**"database does not exist"** — run:
`psql -U postgres -c "CREATE DATABASE bizflow;"`

**Leads menu missing for a tenant** — the tenant's `allowed_modules` in the
DB doesn't include `leads`. Super Admin → select the tenant → Modules →
check Leads → Save. Or run:
```sql
UPDATE tenants SET allowed_modules = array_append(allowed_modules, 'leads')
WHERE NOT (allowed_modules @> ARRAY['leads']);
```
