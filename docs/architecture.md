# Architecture

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React 19, TypeScript, Vite, Tailwind CSS v4 |
| State | Zustand v5 with persist middleware |
| Backend | Node.js, Express |
| Database | PostgreSQL (pg) |
| Auth | JWT (stored in localStorage as `bizflow-token`) |

## Repo layout

Frontend and backend are separate, independently installable projects — not an
npm/yarn workspace, no shared package. They only communicate over HTTP.

- `biz_app-frontend/` — root is the Vite app (`type: module`, ESM)
- `biz_app-backend/` — root is the Express app (`type: commonjs`)
- `biz_app-planning-hub/` — this folder; no code, docs/planning only

Frontend talks to backend via `VITE_API_URL` (`biz_app-frontend/.env.local`),
which must match the backend's `PORT` (`biz_app-backend/.env`).

## Dual-mode data (API vs localStorage)

The app runs in two modes controlled by `isApiMode` in `useDataStore`:

- **API mode** (`isApiMode: true`) — used when a real JWT token is present.
  All reads/writes go to the Express backend. Activated after a successful
  API login via `setApiMode(true)` + `loadAll()`.
- **localStorage mode** (`isApiMode: false`) — used when the server is
  unreachable, or for offline fallback. Data persists in the browser via
  Zustand's `persist` middleware.

## Multi-tenant / module system

Each tenant has an `allowedModules` array controlling which nav items appear.
Modules are assigned by the super admin per tenant. Default modules by
industry are defined in `src/data/adminData.ts → getDefaultModules()`.

Available modules: `dashboard`, `leads`, `customers`, `donors`, `appointments`,
`events`, `campaigns`, `billing`, `inventory`, `employees`, `tasks`,
`analytics`, `team`, `members`, `proposals`, `projects`, `support`, `amc`

## Industry label system

Different industries use different labels for the same concept (e.g.
"Customers" → "Beneficiaries" for NGO, "Patients" for Clinic). Handled by
`src/lib/industryLabels.ts → getIndustryLabels(industry)`.

## Leads → conversion flow

All business types have a **Leads** module — a 3-column Kanban
(Interested / Considering / Not Now). A lead marked "Interested" can be
converted:
- NGO → adds as a **Donor**
- All other industries → adds as a **Customer**

## camelCase / snake_case conversion

No shared type layer between frontend and backend — this is how they stay
in sync:
- API responses (PostgreSQL) use `snake_case` → converted to `camelCase` by
  `toCamel()` in `src/lib/api.ts` (frontend)
- Frontend update payloads use `camelCase` → converted to `snake_case` by
  `toSnake()` in each server route's PATCH handler, before the allowed-field
  filter runs (backend)

## Super Admin workflow

1. Log in as `admin@bizflow.in`
2. Go to the **Admin** panel (auto-redirected)
3. Dashboard shows all registered businesses by type with client counts
4. Click a business type → 3-panel view:
   - **Left**: Industry filter + Add Client button
   - **Center**: Searchable client list
   - **Right**: Client detail, module assignment, status control, notifications

### Creating a new client (tenant)

1. Super Admin → Manage Clients → **+ Add Client**
2. Fill in Business Name, Industry, Plan, Owner Email, Password, Expiry Date
3. Select the modules this client can access (Leads is always included)
4. Click **Create Client**

The client can then log in with their email and password. Their account
starts empty — they enter their own real data.
