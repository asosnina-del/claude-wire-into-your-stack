---
name: add-route
description: Use only when the user asks to plan, design, add, create, or change an API route or endpoint in this Express project, including planning requests that say not to write code yet (e.g. "add a DELETE /users/:id endpoint", "add a /posts route", "change what PUT /users returns", "plan how to add GET /users/:id/summary", "design a /posts endpoint"). Do not use for other work such as fixing unrelated bugs, refactoring, docs-only edits, tooling, or questions about the code.
---

# Add or change an API route

Every route in this project follows the same pattern. Match it exactly.

## 1. Data access goes through `db/store.js`
- Routes never hold state. Add or extend a helper in `db/store.js` (e.g. `listX`, `getX`, `createX`, `updateX`) and export it.
- Helpers return `undefined` when a record is missing; the route turns that into a 404.
- If you add a new resource's data, make sure `seed()`/`reset()` cover it so tests start clean.

## 2. Route file: `routes/<resource>.js`
One file per resource, exporting an Express router:

```js
const express = require('express');
const store = require('../db/store');

const router = express.Router();

// GET /things/:id — fetch one thing, or 404 if it doesn't exist.
router.get('/:id', (req, res) => {
  const thing = store.getThing(Number(req.params.id));
  if (!thing) {
    return res.status(404).json({ error: 'Thing not found' });
  }
  return res.json(thing);
});

module.exports = router;
```

Conventions:
- CommonJS (`require` / `module.exports`), no `async` unless the store becomes async.
- Paths inside the router are relative to the mount point (`'/'`, `'/:id'`).
- A one-line comment above each handler: `// METHOD /path — what it does.`
- Convert `req.params.id` with `Number(...)` before calling the store.
- `return` every `res.*` call.

## 3. Status codes and errors
- Validate input in the route, before touching the store. Bad input → `400`.
- Missing record → `404`.
- Successful create → `201` with the created record; other success → `200` (default).
- All errors are JSON in exactly this shape: `{ "error": "message" }`.
- Messages: `'<Resource> not found'` for 404; for 400, name the missing field(s), e.g. `'name and email are required'`, `'name or email is required'`.
- Use `=== undefined` checks for optional update fields so empty strings are not silently ignored.

## 4. Mount it in `server.js`
For a new resource, require the router and mount it under its base path, next to the existing ones:

```js
const thingsRouter = require('./routes/things');
app.use('/things', thingsRouter);
```

Do not change the `require.main === module` listen guard or the `module.exports = app` line (the tests import the app).

## 5. Add tests in `tests/<resource>.test.js`
Node's built-in runner + `supertest`, with a clean store per test:

```js
const test = require('node:test');
const assert = require('node:assert');
const request = require('supertest');
const app = require('../server');
const store = require('../db/store');

test.beforeEach(() => store.reset());

test('GET /things/:id returns 404 for a missing thing', async () => {
  const res = await request(app).get('/things/999');
  assert.equal(res.status, 404);
});
```

Cover, per endpoint: the success case, the `400` case (if it validates input), and the `404` case (if it looks up by id). Test names read `METHOD /path <does what>`.

## 6. Update the docs
Edit `docs/api.md` in the same style: a `### METHOD /path` heading under the resource, one or two sentences covering the body fields, success status, and each error status (`400`, `404`). Add an example JSON block for new resource shapes.

## 7. Verify
Run `npm test` and `npm run lint`; both must pass before reporting done.
