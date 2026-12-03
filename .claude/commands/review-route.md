---
description: Review a route file against this project's conventions (read-only, reports findings only)
argument-hint: <path to route file, e.g. routes/users.js>
allowed-tools: Read, Grep, Glob, Bash(git diff:*), Bash(git log:*)
---

Review the route file `$ARGUMENTS` against this project's conventions. This is a **read-only review: do not edit, create, or delete any file, and do not run commands that change anything.** Report findings only.

If `$ARGUMENTS` is empty, or the file does not exist, say so and stop. Ask for a path such as `routes/users.js`.

## Read first
1. The route file at `$ARGUMENTS`.
2. `db/store.js` — the helpers the route is allowed to use.
3. `server.js` — to check the router is mounted.
4. The matching test file in `tests/` (e.g. `routes/users.js` → `tests/users.test.js`).
5. `docs/api.md` — to compare documented behaviour with the code.
6. `CLAUDE.md` — conventions are authoritative there if anything below disagrees.

## Check each of these

**Error-response format**
- Every error response is JSON shaped exactly `{ "error": "message" }`. Flag plain-text bodies, `res.send(...)` for errors, extra or renamed keys, and thrown errors that would fall through to Express's HTML error page.
- Messages follow existing wording: `'<Resource> not found'` for 404, and 400 messages that name the missing field(s).

**Validation**
- Input is validated in the route, before the store is called, and bad input returns `400`.
- Required fields are checked on POST. PUT/PATCH reject a body with none of the updatable fields.
- Optional fields use `=== undefined` checks, not truthiness, where an empty string is a legitimate value.
- `req.params.id` is converted with `Number(...)` before it reaches the store. Flag a missing `NaN` check only if the store would misbehave on it.

**404 handling**
- Every handler that looks up a record by id returns `404` when the store returns `undefined`, and does so before using the result.
- Status codes are correct otherwise: `201` for create, `200` for other successes.

**Data access through `db/store.js`**
- The route holds no state: no module-level arrays or objects, counters, or caches.
- No direct `require` of anything that bypasses the store (files, other data sources).
- Each store function the route calls exists and is exported from `db/store.js`, and is called with the arguments its signature expects.

**Structure and mounting**
- One resource per file, exporting an Express router with `module.exports = router`.
- Paths are relative to the mount point; the router is mounted in `server.js` under its base path.
- Each handler has a `// METHOD /path — description` comment and every `res.*` call is `return`ed.

**Tests**
- A test file exists in `tests/` for this route, and it uses `store.reset()` in `test.beforeEach`.
- Each endpoint has a success test, plus a `400` test if it validates input and a `404` test if it looks up by id.
- Name any endpoint or branch that has no test.

**Docs**
- Every endpoint in the route file has an entry in `docs/api.md` whose status codes and body fields match the code. Note anything undocumented or out of date.

## Output format
Group findings under these headings, in this order, omitting any heading that has none:

- **Must fix** — breaks a stated convention or would misbehave (wrong status code, non-JSON error, state held in the route, missing 404 path).
- **Should fix** — missing tests, missing docs, weak validation.
- **Nits** — style, comments, naming.

Format each finding as `path:line — what is wrong → what the convention expects`. Keep it short and cite exact lines.

End with one line: `Verdict: conforms` or `Verdict: N must-fix, N should-fix, N nits`. If everything conforms, say so plainly instead of inventing findings. Do not offer a patch or apply one.
