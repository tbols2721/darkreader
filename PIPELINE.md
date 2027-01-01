# Fork pipeline and maintenance

## Scope and architecture

This is the maintainer runbook for this fork of [Dark Reader](https://github.com/darkreader/darkreader). It describes the inspected default branch `main`, version 4.9.138, not a guarantee of current upstream compatibility. Preserve the upstream MIT license, notices and contribution history.

The project is a browser extension, with shared TypeScript/JavaScript tooling. Core source is under `src/`: background orchestration, page injection, UI, configuration, API, generators, locales and utility functions. Browser-specific manifest and build inputs determine the permissions and execution contexts of the packaged extension. The task entry point is `tasks/cli.js`.

## Build and test

Use Node.js 22, the committed lockfile and an isolated checkout. The following scripts are defined by the inspected package:

```sh
npm ci
npm run lint
npm run lint:bundle
node tests/dependencies.js
npm run test:unit
npm run build
npm run build:firefox
```

The browser suites are `npm run test:chrome`, `npm run test:chrome-mv3`, `npm run test:firefox` and `npm run test:inject`. They require compatible browsers and test fixtures; see the workflow definitions for the supported setup. For an interactive test, use a clean browser profile with synthetic pages, never a maintainer's signed-in browser or customer data. Check popup and page injection against appropriate manifest targets, and review permissions before installing an unpacked build. Do not run publishing commands as part of routine validation.

## GitHub Actions

The inherited definitions are in `.github/workflows/`:

| Workflow | Trigger and responsibility |
| --- | --- |
| `test.yml` | Pull requests to main and pushes to main; unit tests and test artifacts. |
| `test-code.yml` | Pull requests and pushes to main, with configuration-only path exclusions; lint, bundle and dependency checks. |
| `test-browser.yml` | Pull requests and pushes to main, with configuration-only path exclusions; browser and injection tests, browser matrix and result artifacts. |
| `tagged-release.yml` | Version tags matching `v*` or manual dispatch; release build and artifacts. A tag-triggered run can publish a GitHub release. |

The release workflow runs the release script, gathers the generated darkreader artifacts and uses the changelog. A docs-only PR does not require a tag or release dispatch. Treat inherited workflow definitions and mutable Action references (including browser setup) as dependencies that need review. Do not assume the upstream CI environment is reproduced on this fork.

## Security and credentials

The extension's declared permissions are substantial because its core feature modifies page presentation. Manifest V2 requests alarms, font settings, local extension storage, tabs and broad site access; Manifest V3 uses scripting, storage and broad host access; the Firefox variant includes its own browser-specific permissions. Review actual generated manifests rather than assuming identical capability across targets. Review message boundaries, injected code, host matching and storage behavior during code changes.

No explicit repository-defined secret references were found in the inspected workflows. The release job needs GitHub-provided workflow authorization to write releases. This statement describes the source references, not the account's credential inventory. Never commit tokens, browser profiles, credentials or private page fixtures. Keep release publication separate from pull-request evaluation.

## Maintenance and release

Keep changes small and distinguish a fork-specific patch from an upstream synchronization. Review exact upstream source and license, lockfile changes, extension permissions, target manifests and packaged content. Open a fork-local PR, test the exact candidate, inspect the hosted job results when available and do not treat absent checks as a pass. Keep main non-destructive (no force pushes or deletion) and preserve immutable version tags. Only an explicitly authorized release should create a new version tag; never replace an old version's bytes.

The inspected fork did not have a recorded recent workflow run. The commands and jobs above are configuration evidence, not a claim that the fork's build or browser suites have been executed successfully.
