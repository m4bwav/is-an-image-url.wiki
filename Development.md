# Development

The source is TypeScript in `src/`, built by tsdown into an ES module build, a CommonJS build, a declaration file for each and the command line tool. The repository's `AGENTS.md` holds the rules and every command; this page is the overview.

## Build and test

```sh
npm ci
npm test
```

`npm test` builds `dist/` and runs every suite against both builds: the golden suite, unit tests, functional tests, the command line tests and the package shape. It never touches the network: every request goes to the local test server in `test/golden/fixture-server.cjs`. On a clean export of `master` on 2026-09-28 (Node 24.18.0, Windows 11), it ran 377 tests in 8 suites, and all 377 passed.

Other scripts:

| Script | What it does |
|---|---|
| `npm run test:consumers` | packs the package, installs the tarball into scratch projects and runs the ES module, CommonJS, TypeScript and bin fixtures in `test/consumers/` |
| `npm run test:live` | a smoke test against real sites; never part of `npm test` |
| `npm run coverage` | c8 over the suites, mapped back to `src/`; fails under 95 percent of lines or 90 percent of branches |
| `npm run lint` | xo |
| `npm run typecheck` | `tsc --noEmit` |
| `npm run check` | publint, `attw --pack .` and `npm pack --dry-run` |

Building needs Node 22.18 or later (tsdown's requirement); the built package runs on Node 20 and later.

## The golden suite

`test/golden/1.0.4.json` holds 82 calls and 11 command line runs of the published 1.0.4, recorded against the fixture server by `test/golden/capture-1.0.4.cjs` in a scratch project. `golden.test.js` replays every call against both builds. Each case must give 1.0.4's answer, as a boolean, after the same requests, unless it is one of the named exceptions, each tied to a CHANGELOG line. The file is never regenerated from this repository. [Versions and upgrading](Versions-and-Upgrading#checked-against-a-recording-of-104) shows the capture replayed against 1.0.4 and 2.0.0.

## Continuous integration

`.github/workflows/ci.yml` runs on pushes to `master` and on pull requests:

- lint, typecheck, the package checks and coverage;
- the suites and the consumer fixtures on Node 20, 22, 24 and 26 on Ubuntu, and Node 24 on Windows and macOS. Each job installs and builds on Node 24, then switches to its own Node line to run the tests;
- the consumer fixtures under Bun and under Deno.

The ruleset on `master` requires the final `ci` job, which passes when every other job has passed. `live.yml` runs the smoke test against real sites every Monday. Dependabot opens weekly pull requests for npm and GitHub Actions; actions are pinned to commit SHAs.

## Releasing

Nothing is published from a developer's machine. The ritual, from `AGENTS.md`:

1. Update `CHANGELOG.md`; a release's heading carries its date.
2. `npm version <major|minor|patch>`, then `git push --follow-tags`.
3. `release.yml` builds and tests, stages the npm publish through trusted publishing, and creates the GitHub Release.
4. The maintainer approves the staged version on npmjs.com.
5. The `verify-published` workflow installs the version from npm and tests it.

The npm trusted publisher names `release.yml`, so renaming that file breaks publishing. 2.0.0 carries a provenance attestation.

## Layout

| Path | What it is |
|---|---|
| `src/is-an-image-url.ts` | the function, both call forms |
| `src/image-extensions.ts` | is-image 3.1.0's extension list and lookup, inlined |
| `src/url-pattern.ts` | is-url 1.2.4's URL test, inlined |
| `src/index.ts`, `src/require.ts` | the ES module and CommonJS entries |
| `src/cli.ts` | the command line tool, the only file that uses Node APIs |
| `test/` | golden, unit, functional, cli, package, consumers and live suites |
| `ai-docs/` | notes, decisions, plans and the log for anyone continuing the work |
