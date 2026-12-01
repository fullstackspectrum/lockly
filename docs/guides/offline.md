---
title: Offline and network use
description: What Lockly looks up, what it sends, caching and timeouts, and how to turn every lookup off.
---

# Offline and network use

**By default Lockly looks things up**, for the packages that changed and nothing else. Removed packages are never looked up.

## What is contacted

| Service | For |
| --- | --- |
| npm registry | publisher, provenance, release dates, deprecations, install scripts and licences the lockfile doesn't record |
| PyPI | release dates, yanks, licences |
| crates.io | publisher, release dates, yanks, licences (one request per crate, at most one a second) |
| Go module proxy | release dates |
| [OSV](https://osv.dev) | known vulnerabilities in the new versions, and the ones an upgrade fixes |

Each request carries a package name and version. Nothing about your repository is sent.

## Caching and timeouts

- Responses are cached for a day in `~/.cache/lockly`, or `$LOCKLY_CACHE_DIR`. `--no-cache` skips the cache.
- Each request gives up after 5 seconds without a response.
- If a lookup fails, the review still runs and its notes say what couldn't be checked.

## Turn lookups off

```console
$ lockly diff --base main --offline
```

`LOCKLY_OFFLINE=1` does the same, and the Action takes `offline: true`.

Offline, you still get:

- the diff itself: added, removed, upgraded, downgraded and changed packages
- `hash`: same version, different contents
- `install-script`, `copyleft` and `license`, where the lockfile records them (npm's `package-lock.json` does)
- `source`: git, URL, path and other-registry sources
- `young` for `uv.lock`, which records upload times

Offline, you don't get `publisher`, `provenance`, `new-package`, `vulnerable` or `deprecated`, nor `young` for other lockfiles.

> [!NOTE]
> The HTML report never makes network requests, online or off. Fonts and styles are embedded in the file.
