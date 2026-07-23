# Demo login credentials

These are the same on local dev and production (https://app.gbicloud.in) —
the seed script (`npm run db:seed` in `biz_app-backend`) is what creates
them, and it's been run against both databases.

| Role | Email | Password |
|---|---|---|
| Universal demo | `demo@bizflow.in` | `demo123` |
| NGO Demo | `demo-ngo@bizflow.in` | `demo123` |
| Spa Demo | `demo-spa@bizflow.in` | `demo123` |
| Dev Co Demo | `demo-devco@bizflow.in` | `demo123` |
| Clinic Demo | `demo-clinic@bizflow.in` | `demo123` |
| Fitness / Salon / Education / Retail / Auto / Apartments / Property / Expense / Agency demos | `demo-<name>@bizflow.in` | `demo123` |
| Hope Foundation (NGO, non-demo-prefixed) | `owner@hopefoundation.in` | `Hope@123` |

> All demo accounts use password `demo123` (except the Hope Foundation owner
> login). Click the flask icon (bottom-right of the login page) to see the
> full list in-app. Full list of tenants is in `biz_app-backend/src/db/seed.js`.

## Super admin

- Email: `admin@bizflow.in`
- **Local dev password**: `Admin@123` (the `.env.example` default)
- **Production password**: intentionally different from the local default —
  lives in `biz_app-frontend/deploy/secrets.sh` (gitignored, not duplicated
  here). See [../deploy/production.md](../deploy/production.md).
