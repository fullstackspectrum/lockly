---
title: Fail a build on findings
description: Use --fail-on to turn finding types into a CI gate, and choose a set that people won't learn to ignore.
---

# Fail a build on findings

By default Lockly reports and never fails. `--fail-on` (or the Action's `fail-on` input) takes a comma-separated list of [finding types](../reference/findings.md); if any of them occur, Lockly exits with code `1`.

```console
$ lockly diff --base main --fail-on install-script,publisher,hash
lockly: failing because of hash (1), install-script (1)
```

The full review is still printed and written to every report first, so the failure comes with its explanation.

## Pick a set you'll keep

A gate that fails on every pull request trains people to re-run it or switch it off. Start small:

| Start with | Why |
| --- | --- |
| `hash` | the same version with different contents should never happen in normal use |
| `install-script` | new install-time code is the most common route for npm malware |
| `publisher` | an account new to the package published this release |

Then consider:

| Type | Gate it when |
| --- | --- |
| `provenance` | your npm dependencies mostly publish with provenance |
| `source` | dependencies should only come from your registry |
| `vulnerable` | you'd rather block than track known vulnerabilities in new versions |
| `copyleft`, `license` | licence review is a merge requirement |
| `young`, `new-package` | you want a cooling-off period; tune with `--min-age` and `--new-package-days` |

`any` gates on every type.

## Exit codes

| Code | Meaning |
| --- | --- |
| `0` | passed, or nothing in `--fail-on` occurred |
| `1` | a `--fail-on` type occurred |
| `2` | bad usage, or a lockfile or git ref that can't be read |

## Offline gates

With `--offline`, types that need lookups (`publisher`, `provenance`, `young`, `new-package`, `vulnerable`, `deprecated`) can't occur, so they can't fail the build. A gate on them passes silently offline; the review's notes say which checks didn't run. See [Offline and network use](offline.md).
