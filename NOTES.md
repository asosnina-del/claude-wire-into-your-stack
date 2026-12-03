# Notes: wiring Claude Code into the stack

## 1) Server
We added the `filesystem` MCP server in `.mcp.json` (project scope, so it travels with the repo). It is started with `npx @modelcontextprotocol/server-filesystem ./docs`, so it can only see `docs/`. That is useful for reading the API reference (`docs/api.md`) through a tool instead of pasting it into the prompt. The permission rule in `.claude/settings.json` allows only its read-only tools (`read_text_file`, `read_multiple_files`, `read_media_file`, `list_directory`, `list_directory_with_sizes`, `directory_tree`, `search_files`, `get_file_info`, `list_allowed_directories`). Write tools such as `write_file`, `edit_file` and `move_file` are not allowed, so they still ask first.

**Result:** asked to read `docs/api.md` through the filesystem server, Claude called `read_text_file` and got the full file back with no permission prompt. It listed the four documented users endpoints: `GET /users`, `GET /users/:id`, `POST /users`, `PUT /users/:id` (no `DELETE`).

## 2) Skill
`add-route` (`.claude/skills/add-route/SKILL.md`) captures the steps we repeat for every endpoint:
1. Add a helper to `db/store.js`.
2. Write the route file in the standard shape.
3. Use the right status codes and the `{ "error": "message" }` format.
4. Mount the router in `server.js`.
5. Add tests.
6. Update `docs/api.md`.
7. Run `npm test` and `npm run lint`.

The description is worded so it fires on the right requests. It starts with "Use only when the user asks to add, create, or change an API route or endpoint", gives concrete trigger phrases ("add a DELETE /users/:id endpoint"), and ends with an explicit "Do not use for" list (unrelated bug fixes, refactors, docs-only edits, tooling, questions). Claude matches on that text, so the specific examples make it load for route work and stay out of the way otherwise.

**Description change:** the first version of the description only covered add/create/change requests, and a planning request ("plan how to add `GET /users/:id/summary`, don't write code yet") did not trigger it. Claude read the code and wrote a plan without loading the skill. I tightened the description to say "plan, design, add, create, or change" and to cover planning requests that say not to write code yet, and added planning examples.

**Result:** I then asked "Add a GET /users/:id/summary endpoint." without naming the skill, and `add-route` did trigger: Claude invoked it through the Skill tool before touching any code, then followed its steps (store helper, route, tests, docs, `npm test` and `npm run lint`). Caveat: that prompt is a plain "add an endpoint" request, which the old description would very likely have matched too, so this run does not show that the tightened wording fixed the planning case. I have not re-run the planning-style prompt against the new description.

## 3) Command
`/review-route <path>` (`.claude/commands/review-route.md`) runs a read-only review of a route file against our conventions. It checks error format, validation, 404 handling, access through the store, mounting, tests and docs. It reports findings as Must fix, Should fix and Nits, with a verdict line. It is worth a shortcut because we run the same review after every route change and want the same checklist and output format each time. It is also restricted by `allowed-tools` to `Read`, `Grep`, `Glob` and read-only git, so it cannot edit anything. The skill is for doing the work and the command is for checking it.

**Result:** I ran `/review-route routes/users.js`. It made no edits and reported: 0 must-fix, 3 should-fix, 2 nits. Should-fix: no success test for `GET /users/:id`, and no `400` tests for `POST /users` or `PUT /users/:id`. Nits: `res.json` at `routes/users.js:8` is not `return`ed, and the `(added in Project 2)` comment at line 30 is history. Error format, store access, mounting and docs all conformed.

## 4) Hook
A `PostToolUse` hook in `.claude/settings.json` matches `Edit|Write` and runs `eslint --fix` on `server.js routes db tests`. It reacts rather than prevents. The edit has already happened when it runs, and it tidies the result. Because it is a hook, the harness runs it every time, not Claude, so formatting does not depend on Claude remembering. A `PreToolUse` hook would be the tool for blocking an action.

**Failure handling:** the old command ended in `|| true` and sent all output to `/dev/null`, so a missing ESLint or a lint error it could not fix passed silently. The new command checks that `node_modules/.bin/eslint` exists and, if not, prints `ESLint not found, run npm install` to stderr and exits `2`. It also sends ESLint's output to stderr and exits `2` when ESLint fails. Exit code `2` on a `PostToolUse` hook feeds stderr back to Claude, so a problem is visible instead of swallowed. It still cannot undo the edit.

**Result:** two attempts.
- A harmless edit to `routes/health.js` (add a comment, remove it) produced no hook output. That fits a clean run but does not prove the hook fired.
- A lint warning (an unused variable, `no-unused-vars`) also showed nothing: ESLint exits `0` on warnings, so the hook exits `0` and stays quiet.
- A lint error did fire it. I added `undefinedForHookTest();` to `routes/health.js`, and the edit came back with `PostToolUse:Edit hook blocking error` and ESLint's output: `routes/health.js 4:1 error 'undefinedForHookTest' is not defined no-undef`, `1 problem (1 error, 0 warnings)`. `--fix` cannot repair an undefined name, so the line stayed until I removed it by hand. I reverted the edit, and `npm run lint` is clean again.

So the hook runs after `Edit`, reports real errors back to Claude, and stays silent on clean runs and on warnings. It does not undo the edit. I did not test the missing-ESLint branch (`exit 2` with `ESLint not found, run npm install`).

## 5) Headless
```
claude -p "run the tests and summarize failures" \
  --allowedTools "Bash(npm test:*)" "Read"
```
`-p` runs Claude non-interactively, which suits scripts and CI. `--allowedTools` pre-approves only `npm test` (and variants with arguments) and file reads, so a run with no one to answer prompts can run tests and read files, and nothing else. It cannot edit files or run other shell commands.
