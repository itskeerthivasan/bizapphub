# Environment variables

## Frontend — `biz_app-frontend/.env.local`

| Variable | Example | Purpose |
|---|---|---|
| `VITE_API_URL` | `http://localhost:4000` | Base URL the frontend calls for the API. Must match the backend's `PORT`. |

## Backend — `biz_app-backend/.env`

| Variable | Example | Purpose |
|---|---|---|
| `DB_HOST` | `localhost` | PostgreSQL host |
| `DB_PORT` | `5432` | PostgreSQL port |
| `DB_NAME` | `bizflow` | Database name |
| `DB_USER` | `postgres` | Database user |
| `DB_PASSWORD` | — | Database password |
| `JWT_SECRET` | — | Signing secret for auth tokens — long random string in production |
| `JWT_EXPIRES_IN` | `7d` | Token lifetime |
| `PORT` | `4000` | Port the API listens on — must match frontend's `VITE_API_URL` |
| `NODE_ENV` | `development` | Node environment |
| `FRONTEND_URL` | `http://localhost:5174` | Used for CORS origin |
| `SUPER_ADMIN_EMAIL` | `admin@bizflow.in` | Seeded super admin login |
| `SUPER_ADMIN_PASSWORD` | — | Seeded super admin password |
| `SUPER_ADMIN_NAME` | `BizFlow Admin` | Seeded super admin display name |

## Deployment checklist

- [ ] Rotate `JWT_SECRET` to a long random value (not the dev default)
- [ ] Set `NODE_ENV=production`
- [ ] Point `FRONTEND_URL` at the deployed frontend origin (CORS)
- [ ] Point frontend's `VITE_API_URL` at the deployed backend origin
- [ ] Use a managed/production PostgreSQL instance, not local dev DB
- [ ] Change `SUPER_ADMIN_PASSWORD` from the default
