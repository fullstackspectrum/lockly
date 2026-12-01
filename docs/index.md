---
title: Overview
description: What Lockly does, which lockfiles it reads, and where to start.
---

# Lockly

A dependency bump can change a few lines of `package.json` and thousands of lines of `package-lock.json`. Nobody reviews the second part. Lockly does: it reads a lockfile before and after a change, lists what moved, and flags the changes a reviewer should stop for.

![The Lockly HTML report](screenshots/report.png)

## What it flags

- **Install scripts:** a package that now runs code when it's installed, the most common route for npm malware.
- **A new publisher:** a release published by an account new to the package, or no longer through trusted publishing.
- **Lost provenance:** the release before had a provenance attestation, this one doesn't.
- **Fresh releases and packages:** a version published in the last few days, or a package that's only weeks old.
- **Changed contents or sources:** the same version with a different hash, or a package suddenly coming from git, a URL or another registry.
- **Known vulnerabilities** in the new versions, from [OSV](https://osv.dev), and the ones an upgrade fixes.
- **Deprecations, yanks and licence changes**, including new copyleft terms.

Every finding type is described in [Finding types](reference/findings.md).

## What it reads

npm, Yarn (classic and Berry), pnpm, uv, Poetry, Pipenv, Go modules and Cargo. See [Supported lockfiles](reference/lockfiles.md) for versions and what each one records.

## Where to start

- New to Lockly: [Getting started](getting-started.md) takes about five minutes.
- Want it on every pull request: [GitHub Action](guides/github-action.md).
- Running in CI without network access: [Offline and network use](guides/offline.md).

Lockly has no runtime dependencies and needs Python 3.11 or later.
