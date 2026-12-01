# CLAUDE.md

Guidance for this repository.

Express 4 API (CommonJS, Node 22 in CI) 
App code under `routes/`, `db/`, `server.js`

## Conventions

- Use `require`/`module.exports`, not `import`/`export` (ESLint `sourceType: script`).
- Write tests with `node:test` + `node:assert` + `supertest` in `tests/`, not Jest/Mocha.
- Access data through `db/store.js`, not by touching data structures from route files.
- Return errors as `res.status(<code>).json({ error: "<message>" })`, not plain text or `res.send`.
- Convert `req.params.id` with `Number(...)` before lookup; store ids are numbers, not strings.

## Commands

- `npm run dev` — start with `node --watch` on http://localhost:3000 (`PORT` env overrides)
- `npm test` — Node's built-in runner (`node --test`), not Jest/Mocha; tests use `supertest`
- Test files: `node --test tests/users.test.js`; single test: `node --test --test-name-pattern="<name>"`
- `npm run lint` — ESLint 8 (`eslint:recommended`, `sourceType: script`, so use `require`, not `import`)
- CI (`.github/workflows/ci.yml`) runs `npm install`, `npm run lint`, `npm test` — keep both green.

## Architecture

- `server.js` builds the Express `app`, mounts `routes/users.js` at `/users` and `routes/health.js` at `/health`, and exports `app`. It only calls `listen` when run directly (`require.main === module`), so tests import `app` without opening a port.
- One router file per resource in `routes/`; routes get data only through `db/store.js`.
- `db/store.js` is an in-memory store (module-level array + `nextId` counter), reset on restart. State is shared across tests in the same process, so tests must not assume exact user counts/ids.
- `.env` is git-ignored (see `.env.example`); `.claude/settings.local.json` is git-ignored too.


