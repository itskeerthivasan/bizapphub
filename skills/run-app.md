# Runbook: start the app locally

Quick reference — see [../deploy/local-setup.md](../deploy/local-setup.md)
for first-time setup (DB, migrations, seed).

## Start backend

```bash
cd ../biz_app-backend
npm run dev        # nodemon, http://localhost:4000
```

## Start frontend

```bash
cd ../biz_app-frontend
npm run dev         # vite, http://localhost:5174
```

## Health check

```bash
curl http://localhost:4000/health
# {"status":"ok","env":"development"}
```

## Stop

Find and kill whatever owns ports 4000 / 5174, e.g. on Windows:

```powershell
Get-NetTCPConnection -LocalPort 4000,5174 -State Listen |
  ForEach-Object { Stop-Process -Id $_.OwningProcess -Force }
```
