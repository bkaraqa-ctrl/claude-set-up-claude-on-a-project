# NOTES.md

## CLAUDE.md

Kept it to a one-line description, the commands I actually run, two conventions, and an architecture note tying `server.js`, `routes/`, `db/store.js`, and `tests/` together. Left out file-by-file route descriptions (obvious from the code) and generic advice like "write tests" or "don't commit secrets" (Claude already does this by default).

## Permissions (`.claude/settings.json`)

- **allow**: `npm test`, `npm run lint` — safe, run constantly, no reason to confirm each time.
- **ask**: `git push` — affects shared history, worth a pause.
- **deny**: `Read(./.env)` and `git push --force` — an accidental approval here is costly: a leaked secret or lost commits on a shared branch. Blocking outright removes the risk of a wrong yes.

## Verification

`/memory` showed `CLAUDE.md` loaded; `/permissions` showed the rules active.
