# Continuous integration

GitHub Actions workflow: `.github/workflows/ci.yml`. It runs on pushes to `main` and on pull requests.

## `ci` job (PHP 8.5, Node 24, Postgres 18, Redis)

Steps, in order:

1. `composer install`, `npm ci`
2. `.env` from `.env.example`, `key:generate`, `migrate`
3. **Typefinder drift check**: `php artisan typefinder:generate --check --strict`. The generated types in `resources/js/typefinder/` are committed. The job fails if they're out of date (a model, enum, request, resource, Inertia page or broadcast event changed without regenerating) or if the generator printed any warning.
4. `composer lint:check` (Rector dry run, Pint test)
5. `composer types:check` (Larastan at max level)
6. `npm run build:ssr` (client and SSR bundles; also generates the Wayfinder routes the type check needs)
7. `npm run check` (lint and format), `npm run types:check` (vue-tsc)
8. `php artisan test --parallel` (Pest, Unit and Feature)

## `browser` job (3 shards)

The browser suite runs in 3 parallel shards (`php artisan test --testsuite=Browser --shard=i/3`), balanced by the per-class timings in `tests/.pest/shards.json`. Each shard installs the app, builds the client and SSR bundles, installs Chromium (`npx playwright install --with-deps chromium`) and starts the SSR server (`php artisan inertia:start-ssr`). The suite covers:

- the layout gate (`LayoutGateTest`): every page on a phone and a desktop, light and dark, with no JavaScript errors, no sideways overflow, the dark theme applied and every control named
- page tests in light and dark mode, with screenshots
- the hydration check: server-rendered pages hydrated in a browser with another locale and timezone must not mismatch

A failed shard uploads its screenshots as the `browser-screenshots-<shard>` artifact. Refresh the timings after adding or renaming a browser test class: `php artisan test --testsuite=Browser --update-shards`.

Run the same checks locally before pushing:

```bash
vendor/bin/sail artisan typefinder:generate --check --strict
vendor/bin/sail composer test
vendor/bin/sail npm run check
vendor/bin/sail npm run types:check
```

## Releases (`release.yml`)

After `ci` passes on a push to `main`, the `release` workflow runs semantic-release (`.releaserc.json`). It reads the conventional commit subjects since the last tag and picks the next version:

| Commits since the last tag                 | Release |
| ------------------------------------------ | ------- |
| a `BREAKING CHANGE:` footer or `feat!:`    | major   |
| `feat:`                                    | minor   |
| `fix:`, `perf:`, `chore(deps):`            | patch   |
| only `docs:`, `test:`, `ci:`, other chores | none    |

It writes `CHANGELOG.md`, commits it as `chore(release): X.Y.Z` on `main`, tags `vX.Y.Z` and publishes a GitHub release. The `image` job in the same workflow then builds that tag and pushes `ghcr.io/pentacore/friendly-friend` as `X.Y.Z`, `X.Y` and `latest`. (A tag pushed with `GITHUB_TOKEN` never triggers another workflow, so both jobs share one.)

The image is the same for every deploy: browsers read where Reverb is from the page at runtime, so nothing site-specific is compiled in and no build settings are needed. A package that Actions creates for a public repository is linked to it; if the server can't pull it, make the package public under the repository's Packages, or `docker login ghcr.io` on the server.

`CHANGELOG.md` is written by semantic-release: don't edit it by hand, and the formatter skips it (`vite.config.ts`). In `.releaserc.json`, a commit type is left out of the notes with `"effect": "hidden"`; `conventional-changelog-conventionalcommits` 10 ignores the older `"hidden": true` and lists those commits under no heading.

semantic-release 26 needs Node 26.13 or newer, newer than the app's Node, so the job runs it pinned through `npx` rather than from `package.json`.

## `dependency-audit` job

Fails the build on a known advisory in a **runtime** package, which ships in the image or the browser bundle: `composer audit --locked --no-dev` and `npm audit --omit=dev --audit-level=high`. The same audits over every package, dev tooling included, run report-only (`continue-on-error`), so an advisory in Pest or Vite doesn't block every pull request until upstream ships a fix; Dependabot opens those. Abandoned packages are reported, not failed (`--abandoned=report`).

## `image` job

Builds the production `Dockerfile` (target `app`) and runs `php -v` in it, so a broken image fails CI before a deploy.

## `docs-updated` job

`scripts/check-docs-updated.sh` posts a **warning** (it never fails the build) when `app/`, `database/`, `routes/` or `config/` changed but nothing under `docs/` or `.ai/` did. Pull requests compare with their base branch; pushes compare with the commit before the push (a branch's first push is skipped). Rules and docs ship in the same change as the code.

## Dependabot

`.github/dependabot.yml` opens weekly pull requests for Composer, npm and GitHub Actions. Each waits 5 days after a release (security updates don't wait). Minor and patch updates are grouped per ecosystem and dependency type; majors arrive one by one. Held updates are `ignore` entries with the reason in a comment, listed under "Held dependency updates" in `ROADMAP.md`. A new production package needs the owner's approval first (`.ai/rules/dependencies.md`).

## Repository rules

Two GitHub rulesets, both bypassable by repository admins (to recover from a mistake):

| Ruleset                  | Target         | Blocks                          |
| ------------------------ | -------------- | ------------------------------- |
| `main protection`        | `main`         | deleting it, force-pushing      |
| `release tag protection` | `refs/tags/v*` | deleting, moving, force-pushing |

So a release tag always points at the commit semantic-release stamped, and the image for that version always matches it.

**Pull requests and green CI are not required on `main`, on purpose (owner's decision, 2026-11-28).** The release workflow pushes its `chore(release)` commit straight to `main` with `GITHUB_TOKEN`, and on a personal repository that token can't be allowed to bypass a ruleset, so requiring checks would break releases. Until that changes (a release token from an admin, or release notes only on GitHub Releases), don't merge a pull request before its checks are green.

```bash
gh api repos/pentacore/friendly-friend/rulesets -q '.[] | "\(.id) \(.name) \(.enforcement)"'
gh api repos/pentacore/friendly-friend/rulesets/<id>                       # inspect one
gh api -X PUT repos/pentacore/friendly-friend/rulesets/<id> --input body.json   # replace it (full body)
```
