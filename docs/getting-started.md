---
title: Getting started
description: Install Lockly, review the lockfile changes on a branch, and read the result.
---

# Review your first lockfile diff

Lockly reads the lockfile changes on your branch and tells you which ones deserve a second look. This takes about five minutes.

## Install

```bash
pipx install lockly
```

Needs Python 3.11 or newer, and nothing else. Homebrew, pip and Docker work too: see [Install](install.md).

## Run it on a branch

From inside a git repository, on a branch that changes a lockfile:

```console
$ lockly diff --base origin/main
```

Lockly finds every lockfile that changed since the branch left `origin/main`, compares each one, and looks up the changed packages in their registries and in OSV. It compares against the merge base, as a pull request does, so changes that landed on `main` after you branched don't show up. Uncommitted lockfile changes are included.

You can also compare two files directly, with no git involved:

```console
$ lockly diff old/package-lock.json package-lock.json
```

> [!NOTE]
> Registry and OSV lookups are on by default and only cover the packages that changed. Add `--offline` to make no requests at all. See [Offline and network use](guides/offline.md).

## Read the output

```console
$ lockly diff old/package-lock.json new/package-lock.json --offline
// lockly  1 lockfile

1 added, 1 upgraded, 1 changed. 4 findings to review.

// new/package-lock.json  npm · 1 added, 1 upgraded, 1 changed
  integrity       jest-lite 1.0.0  same version, different contents: rebuilt, republished or tampered with
  install script  left-pad 1.3.1  runs a script when installed (new in this version)
  source          is-odd 3.0.1  comes from a git repository, not the registry
  copyleft        is-odd 3.0.1  strong copyleft: GPL-3.0-only
  added           is-odd 3.0.1  direct
  changed         jest-lite 1.0.0 → 1.0.0  direct
  upgraded        left-pad 1.3.0 → 1.3.1  direct

note: Registry and OSV lookups were off (--offline): publisher, age, deprecation and vulnerability checks didn't run.
```

Read it from the top:

1. **The summary line** counts the changes and the findings worth a review.
2. **Findings come first** for each lockfile, most serious first. Here a version's contents changed without a version bump, a package started running an install script, and a new dependency comes from git under a GPL licence.
3. **Then the changes themselves**: added, removed, upgraded, downgraded, and `changed` for the same version with different contents.
4. **Notes** say what Lockly couldn't check, so a quiet review never hides a skipped lookup.

What each finding means, and what to do about it, is in [Finding types](reference/findings.md).

## Get a report to share

```console
$ lockly diff --base origin/main --html lockly.html
```

The HTML report is a single file that works offline. Open it in a browser or attach it to a CI run.

## Next: put it on every pull request

The [GitHub Action](guides/github-action.md) runs the same review on each pull request and posts it as one comment that updates on every push. To fail the check on certain findings, see [Fail a build on findings](guides/ci-gating.md).
