# Amelio's fork of cdk-rds-sql

This is a modified copy of [berenddeboer/cdk-rds-sql](https://github.com/berenddeboer/cdk-rds-sql),
licensed under the Apache License 2.0 like the original (see `LICENSE`).
It exists so amelio-tech/monorepo can use a change before it is released
upstream. It is not published to npm, PyPI or NuGet.

## What differs from upstream

- `ifNotExists` on `Role` and `Database` adopts a role or database that
  already exists instead of failing to create it (offered upstream). Files
  changed: `lambda/engine.abstract.ts`, `lambda/engine.postgresql.ts`,
  `lambda/handler.ts`, `lambda/types.ts`, `src/database.ts`, `src/role.ts`,
  `src/role.custom-resource.ts`, `README.md`, and their tests.
- `.github/workflows/amelio-release.yml` and this file, which only exist here.

## Branches and releases

- `main` stays at the fork point and is never pushed to. Upstream's
  `release.yml` runs on every push to `main` and has no guard on the
  repository, so syncing `main` here (the "Sync fork" button included)
  would try to release this fork to npm, PyPI and NuGet. Upstream is
  tracked through an `upstream` remote in local clones instead. The
  repository ruleset "main is never pushed" blocks updates and deletion
  of `main` for everyone, with no bypass.
- `feat/*` branches carry changes offered upstream, based on upstream
  `main` from that remote.
- `amelio` is an upstream release tag plus the changes above. Each release
  is a tag `v<upstream version>-amelio.<n>` on it, for example
  `v9.1.6-amelio.1`.
- Pushing such a tag runs `amelio-release.yml`, which builds, tests and
  packages the library and attaches `cdk-rds-sql-<version>.tgz` (and its
  sha256) to a GitHub release.

## Upgrading to a new upstream release

1. `git fetch upstream --tags`, then rebase `amelio` onto the new upstream tag.
2. Push a tag `v<new version>-amelio.1`.
3. Point `cdk/package.json` in amelio-tech/monorepo at the new release's
   tarball URL and run `pnpm install`.

When upstream releases these changes, the monorepo goes back to the
published package and this fork is archived.
