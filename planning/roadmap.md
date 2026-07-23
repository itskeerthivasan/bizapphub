# Roadmap

Living document — high-level direction, not a commitment. Move items to
[`../tasks/backlog.md`](../tasks/backlog.md) once they're scoped enough to
work on.

## Now

- (empty — add current focus here)

## Next

- (empty — add near-term ideas here)

## Later / ideas

- (empty — add longer-term ideas here)

## Decisions log

Record notable architectural or product decisions here with a one-line
rationale, e.g.:

- 2026-07-23 — Split the single `biz_app` folder into
  `biz_app-frontend` / `biz_app-backend` / `biz_app-planning-hub`, each with
  its own git repo. Reason: frontend and backend were never actually coupled
  (no shared package, communicate only over HTTP) — separate repos make that
  explicit and let them be deployed/versioned independently.
