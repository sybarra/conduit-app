# conduit-app

**Purpose:** Fork of TonyMckes/conduit-realworld-example-app (React/Vite front end, Express API, Sequelize, PostgreSQL; RealWorld spec). The system under test.
**Owner:** Dev agent. Steve writes any Docker/Compose/pipeline files.

## How to run (no Docker yet)
1. Postgres: throwaway container, e.g. `docker run --rm -d -p 5432:5432 -e POSTGRES_PASSWORD=... postgres`.
2. `backend/.env`: copy `.env.example`, set `DEV_DB_DIALECT=postgres` (example is MySQL and has a `LOGGGIN` typo).
3. `npm install`, then start the app once (`sequelize.sync({ alter: true })` adds missing association columns).
4. Only then seed, or seeding fails with `column "userId" of relation "Articles" does not exist`.

## Known defects
Tracked as GitHub issues. Don't rediscover them.

## Rules
- Branch `dev/<issue#>-<name>`, PR links its issue. No edits to tests.
- Update README / docs/user-guide.md / docs/api-notes.md in the same PR.

## Don't read
node_modules, dist, build output, lock files (package-lock.json), test reports.
