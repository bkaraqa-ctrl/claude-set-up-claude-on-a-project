# NOTES.md

## CLAUDE.md

I kept it to four things: a one-line project description, the commands I actually run (`npm install`, `npm run dev`, `npm test`, `npm run lint`, plus how to run a single test file), an architecture section explaining how `server.js`, `routes/`, `db/store.js`, and `tests/` fit together, and a short dependencies note.

I deliberately left out:
- File-by-file descriptions of `routes/health.js` and `routes/users.js` — their contents are obvious from reading them, and restating them would go stale the moment a route changes.
- Generic advice like "write tests for new code" or "don't commit secrets" — Claude already defaults to this, and it adds noise without adding information.
- Anything about `.env` contents or real config values — none exist yet (only `.env.example`), and this file shouldn't ever carry real secrets even by example.

The one thing I did call out explicitly is the `require.main === module` guard in `server.js`, since it's not obvious from any single file that this is *why* the tests can import `app` directly without opening a real port — a future change to `server.js` could silently break test isolation if someone removed that guard.

## Permissions (`.claude/settings.json`)

- **allow**: `npm test`, `npm run lint` — read-only, side-effect-free commands I run constantly; no reason to approve them every time.
- **ask**: `git push` — pushes affect shared history, so I want a pause before one goes out, even though it's routine enough not to block outright.
- **deny**: `Read(./.env)` and `git push --force` — these are outright blocked rather than "ask," because an accidental yes is costly in either case. `.env` would hold real secrets if one existed, and letting Claude read it risks that content leaking into a later response, commit message, or log even unintentionally. A force-push can silently discard other people's commits on a shared branch — without a deny rule here, a single wrong confirmation (mine or Claude's) could lose work that's hard or impossible to recover.

## Verification

- `/memory` opened `CLAUDE.md` and confirmed it loads for the project.
- `/permissions` showed the configured rules active — a stray local `ask` rule for `Bash(ls *)` from `settings.local.json` was removed during review, leaving the shared `allow`/`ask`/`deny` rules from `settings.json` as the active set.
