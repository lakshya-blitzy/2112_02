`server.js` carries one JSDoc line above each of its request handlers and `README.md` states how to install and run the service, so that a reader who has just cloned the repository knows what it serves and how to start it.

## Scope

Two files change and nothing else. `server.js` gains two comment lines and keeps every existing line as it is. `README.md` is rewritten. No other file is created — no `CONTRIBUTING.md`, `CHANGELOG.md`, `LICENSE`, `docs/` folder, architecture diagram or badge. No dependency and no lockfile is added, no test file or suite is added, and no 404 handler, error handler, environment-variable configuration or other hardening is added. `index.js`, `package.json` and the files under `blitzy/documentation/` stay untouched.

## Changes

1. **`server.js` — one-line JSDoc above each request handler.** A single `/** ... */` summary line goes immediately above the `app.get('/')` line and another immediately above the `app.get('/good-evening')` line, following the one-line JSDoc that already sits above the first line of `index.js`. Each summary says what its handler does: the root handler answers `GET /` with status 200, `Content-Type: text/plain` and the body `Hello, World!` followed by a newline; the evening handler answers `GET /good-evening` with the same status and media type and the body `Good evening` followed by a newline. No `@param`, no `@returns`, no usage example, no second line in either comment. Done when `server.js` differs from today by exactly those two added lines, with its five existing lines byte-identical.
2. **`README.md` — install and run instructions.** The file is rewritten from its two placeholder lines (`# np_1512_01-9828a191` and `Created by Blitzy`) and stays under 15 lines in total. It keeps the existing project-name heading and states: that the repository is a Node.js Express service; the prerequisite of Node.js with npm; `npm install` to install the declared `express: ^5.0.0` dependency from `package.json`; `node server.js` to start the server (there is no `scripts` block in `package.json`, so the documented start command is `node server.js`); that it listens on port 3000; and the two routes it serves — `GET /` returning `Hello, World!` and `GET /good-evening` returning `Good evening`, both as `text/plain`. No sections for contributing, license, testing, deployment or architecture, no table of contents, no badges. Done when the file is under 15 lines and every command and route in it matches the repository as it is today.

## Rules

- MUST keep the diff to a rewritten `README.md` and two added comment lines in `server.js`. Check: `git status --porcelain` lists those two paths and no other.
- MUST NOT change the logic, formatting or names already in `server.js`. Check: its five existing lines are unchanged.
- MUST NOT add a file of any kind, a dependency, or a lockfile. Check: no new or untracked path appears in the diff.
- MUST NOT read beyond `server.js`, `README.md` and the `package.json` fields the instructions depend on, and MUST NOT run repository-wide existence probes or scans.
- MUST state each file's placement and content decision once, in the form above, and MUST NOT enumerate alternatives that were considered and rejected.
- MUST NOT include a verification, coverage or quality-criteria section, a digest check, a command table or test-style acceptance criteria in the plan; the content decisions in Changes are the acceptance criterion.
- MUST NOT restate the file list or the scope boundary in any section other than Scope.

## Assumptions

- The code changed since the plan was drafted: `server.js` now registers two handlers, `app.get('/')` and `app.get('/good-evening')`, so each receives its own single-line JSDoc. The run SHOULD verify the line count and handler order before placing them.
- The rewrite replaces the `Created by Blitzy` line; the project-name heading is kept because no rename was asked for.
- The tech spec's "Out-of-Scope Elements" section lists documentation updates as excluded, and its artefact ledger records `README.md` as a 40-byte, two-line file unmodified since its introducing commit. Both stop holding once this change lands; the user's request takes precedence.
