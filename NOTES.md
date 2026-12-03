# Notes: wiring Claude Code into the stack

## 1) Server
We added the `filesystem` MCP server in `.mcp.json` (project scope, so it travels with the repo). It is started with `npx @modelcontextprotocol/server-filesystem ./docs`, so it can only see `docs/`. That is useful for reading the API reference (`docs/api.md`) through a tool instead of pasting it into the prompt. The permission rule in `.claude/settings.json` allows only its read-only tools (`read_text_file`, `read_multiple_files`, `read_media_file`, `list_directory`, `list_directory_with_sizes`, `directory_tree`, `search_files`, `get_file_info`, `list_allowed_directories`). Write tools such as `write_file`, `edit_file` and `move_file` are not allowed, so they still ask first.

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

## 3) Command
`/review-route <path>` (`.claude/commands/review-route.md`) runs a read-only review of a route file against our conventions. It checks error format, validation, 404 handling, access through the store, mounting, tests and docs. It reports findings as Must fix, Should fix and Nits, with a verdict line. It is worth a shortcut because we run the same review after every route change and want the same checklist and output format each time. It is also restricted by `allowed-tools` to `Read`, `Grep`, `Glob` and read-only git, so it cannot edit anything. The skill is for doing the work and the command is for checking it.

## 4) Hook
A `PostToolUse` hook in `.claude/settings.json` matches `Edit|Write` and runs `eslint --fix` on `server.js routes db tests`. It reacts rather than prevents. The edit has already happened when it runs, and it tidies the result (the trailing `|| true` means it never blocks). Because it is a hook, the harness runs it every time, not Claude, so formatting does not depend on Claude remembering. A `PreToolUse` hook would be the tool for blocking an action.

## 5) Headless
```
claude -p "run the tests and summarize failures" \
  --allowedTools "Bash(npm test:*)" "Read"
```
`-p` runs Claude non-interactively, which suits scripts and CI. `--allowedTools` pre-approves only `npm test` (and variants with arguments) and file reads, so a run with no one to answer prompts can run tests and read files, and nothing else. It cannot edit files or run other shell commands.
