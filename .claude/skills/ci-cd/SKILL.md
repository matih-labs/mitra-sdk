---
name: ci-cd
description: GitHub Actions is OFF for mitra-sdk. Run the checks by hand (commands in this skill); releases are run by the maintainers' own runner, never by a contributor or a coding agent. Read before saying a pull request, test or release is blocked, before waiting for a workflow run, before editing .github/workflows, and when asked how the SDKs are tested or released.
---

# mitra-sdk: how the code is tested and released (CI/CD)

This repository is public, so this skill says only what a contributor needs: how to run the checks, and who releases.

## In short
- GitHub Actions is OFF for `matih-labs/mitra-sdk` (checked 2026-12-17: the repository's Actions permission reads `enabled: false`). It stays off. The files `ci.yml`, `release.yml` and `sync-spec.yml` in `.github/workflows/` stay in the repository as the record of what each job did; nothing runs them.
- No check will appear on a pull request from GitHub Actions. Run the checks below yourself and write the commands and their results in the pull request.
- Releases are run by the maintainers' own runner. A contributor or a coding agent never pushes a version tag and never publishes a package.
- There is no `CLAUDE.md`. `CONTRIBUTING.md` holds the contributor rules.
- Never write "blocked by GitHub Actions" and stop: say which check you ran by hand and which you could not.

## Status (replace only this section when the maintainers' runner takes over)
Written 2026-12-17 (UTC). Today, checks are run by hand by whoever changes the code. No ruleset and no branch protection exist on `main` (read 2026-12-17), so no check is required to merge. The maintainers' own runner is not yet running this repository's checks.

| Old workflow | Today |
|---|---|
| `ci.yml`, jobs `python`, `typescript`, `embed`, `slack-bot`, `embed-example` | run the commands below by hand |
| `release.yml` (pushed tag `v*`: PyPI and npm publishing) | maintainers only |
| `sync-spec.yml` (copies a new API description into the repository and opens a pull request) | maintainers only |

## Never do
- Never re-enable GitHub Actions, never register a self-hosted Actions runner, never run `gh workflow run`, never propose turning Actions back on as the fix, never wait for an Actions run.
- Never type a skip marker in a commit message or pull request title.
- Never edit `openapi/openapi.json` by hand: `CONTRIBUTING.md` and `openapi/README.md` say it is copied from the server.
- Never push a version tag or publish a package.
- Never put a real key, token or customer data in the repository, tests or examples; use fake values such as `mtk_test` (`CONTRIBUTING.md`).
- Never run every package and every version of Node and Python in a loop on a laptop; run the one test you changed.

## How the code is tested
The old `ci.yml` ran on every pull request and every push to `main`, all on Linux. These are its commands; they work by hand today. "Green" means every command exits 0.
- `python` (Python 3.10 and 3.12): `uv venv`, then `uv pip install -e "sdks/python[dev]"`; in `sdks/python`: `ruff check .` and `pytest -q`.
- `typescript` (Node 20 and 22), in `sdks/typescript`: `npm ci` (or `npm install` when there is no lockfile), `npm run generate`, `npm run typecheck`, `npm test`, `npm run build`, `npm run size`.
- `embed` (Node 20 and 22), in `sdks/embed`: the same as `typescript` without `generate`.
- `slack-bot`: install `sdks/python[dev]` and `examples/slack-bot/requirements.txt`; in `examples/slack-bot`: `ruff check .` and `pytest -q`.
- `embed-example`: build `sdks/typescript` (with `generate`) and `sdks/embed`; in `examples/embed/node`: `npm install` and `npm test`; install `sdks/python[dev]`; in `examples/embed/python`: `ruff check .` and `pytest -q`.
The last `ci.yml` runs on GitHub were on 2026-11-02 and passed.

## How the code is released
- One version covers all three packages: the Python package (`sdks/python`), `@matihlabs/mitra` (`sdks/typescript`) and `@matihlabs/embed` (`sdks/embed`).
- `CONTRIBUTING.md`: bump every package version (`sdks/python/pyproject.toml`, `_version.py`, `sdks/typescript/package.json`, `version.ts`, `sdks/embed/package.json`) and the changelog, merge, then a maintainer pushes the tag `vX.Y.Z`. One tag publishes all three, and each package refuses a tag that does not match its version.
- The header of `release.yml` says publishing used PyPI and npm trusted publishing (no stored token) and that npm versions wait for a maintainer's approval with two-factor sign-in. Renaming `release.yml` would break that trust.
- Where the release runs now is the maintainers' own runner; a contributor does nothing beyond the version bump in a pull request.
- One release carries every change that is ready; do not ask for a release for a single change. Keep one list of ready pull request numbers and hand it to a maintainer when a release is wanted.

## What a coding agent does
(a) Before opening a pull request
1. Run the checks for the package you changed (commands above). Keep the Python and TypeScript SDKs aligned: a new method belongs in both clients with the same name and behaviour (`CONTRIBUTING.md`).
2. If the API description changed, do not edit the spec file; a maintainer syncs it and runs `npm run generate` in `sdks/typescript`.

(b) After a push
1. No GitHub Actions check will appear. Write in the pull request body the exact commands you ran, their result, and what you could not run (other Node or Python versions, other packages).
2. Merging is the maintainers' decision. Do not ask for Actions to be re-enabled.

(c) A release
A maintainer pushes the tag and publishes. You only prepare the version bump in a pull request when asked.

## Changing CI/CD
- Edit the workflow file under `.github/workflows/` so it stays a correct record of the commands, and tell a maintainer; they decide what their runner runs.
- A new check or a changed command goes through a maintainer.

## Where things are
- Workflows (record of the jobs): `.github/workflows/`. Packages: `sdks/python`, `sdks/typescript`, `sdks/embed`, `examples/`. Docs: `CONTRIBUTING.md`, `README.md`, `openapi/README.md`.
- Who decides: the maintainers.
