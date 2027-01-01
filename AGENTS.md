# Agent instructions: Dark Reader

## Scope
- This repository is a fork of [darkreader/darkreader](https://github.com/darkreader/darkreader); the fork default branch is main.
- Keep upstream code and fork-specific commits intact. Compare upstream before changes; do not force-push, rewrite history, change release tags, or open upstream PRs without approval.
- Work in a separate branch or checkout. Keep changes narrowly scoped, review the diff, and record exact checks and limitations before merging.

## Development and validation
- Read CONTRIBUTING.md and SECURITY.md. Keep changes consistent with the TypeScript and extension build conventions.
- Use Node 22 and npm ci. Run npm run lint, npm run lint:bundle, node tests/dependencies.js, and npm run test:unit.
- For extension behavior, run npm run test:chrome-mv3 or npm run test:firefox in an isolated browser. Build with npm run build (or npm run build:firefox).
- Never install development builds into a personal browser profile or access personal browsing history, accounts or cookies. Use local browser fixtures.

## Security
- Keep secrets, local settings, logs and personal data out of Git. Do not expose credentials in logs or fixtures.
- Do not run live provider calls, install globally, or change system or account settings as part of automated tests.
