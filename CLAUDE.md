# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

A starter Express API (`claude-course-starter`) used as the sample project for the Claude Code course — a minimal REST API with a `/health` check and an in-memory `/users` resource.

## Commands

```
npm install
npm run dev      # starts the API on http://localhost:3000, restarts on file changes
npm start        # starts the API without watch mode
npm test         # runs the test suite (Node's built-in test runner)
npm run lint     # checks code style with ESLint
```

To run a single test file: `node --test tests/users.test.js`.

## Conventions

- Use CommonJS (`require`/`module.exports`), not `import`/`export` — the project isn't configured for ES modules.
- Route handlers read/write data through `db/store.js`'s exported functions, never by mutating `users` or `nextId` directly from a route file.

## Architecture

- `server.js` — entry point. Builds the Express `app`, mounts one router per resource, and only calls `app.listen` when run directly (`require.main === module`), so `tests/*.test.js` can `require("../server")` and drive it with `supertest` against an unbound app instance.
- `routes/` — one file per resource (`health.js`, `users.js`), each exporting an `express.Router()`. Route handlers call into `db/store.js` rather than touching data directly.
- `db/store.js` — a tiny in-memory data store standing in for a real database. State is plain module-level variables (`users`, `nextId`) and resets on every server restart — there is no persistence layer.
- `tests/` — uses Node's built-in `node:test` + `node:assert`, with `supertest` for HTTP assertions against the exported `app`.

## Dependencies

Real dependency: `express`. Dev dependencies: `eslint`, `supertest`. No database, no build step, no TypeScript — plain CommonJS (`require`/`module.exports`).
