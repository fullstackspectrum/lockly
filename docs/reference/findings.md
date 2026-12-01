---
title: Finding types
description: Every finding Lockly can raise, what it means, and whether it needs network lookups.
---

# Finding types

Findings are listed most serious first. Each type name also works with `--fail-on`.

| Type | Flags | Needs lookups |
| --- | --- | --- |
| `hash` | same version, different contents | no |
| `install-script` | a package that runs a script at install time, new or newly | npm lockfiles record it; other npm formats look it up |
| `publisher` | a release by an account new to the package, or that left trusted publishing | npm, crates.io |
| `provenance` | the previous release had a provenance attestation; this one doesn't | npm |
| `source` | a package from git, a URL, a path or another registry, or a changed source | no |
| `new-package` | an added package first published less than `--new-package-days` (30) ago | yes |
| `young` | a version published less than `--min-age` (3) days ago | yes, except uv |
| `vulnerable` | the new version has known vulnerabilities | OSV |
| `deprecated` | deprecated (npm) or yanked (PyPI, crates.io) | yes |
| `copyleft` | a licence that brings in copyleft terms | npm lockfiles have licences; others look them up |
| `license` | a licence changed between copyleft and permissive terms | as above |

## hash

The same name and version, with a different integrity hash (shown as "integrity" in the terminal and reports). Either the package was rebuilt and republished, the registry served something else, or someone tampered with it. Hashes are only compared within one algorithm, so a lockfile moving from `sha1` to `sha512` isn't a finding.

## install-script

The package runs code when it's installed: new to the lockfile with an install script, or an existing package whose new version added one. Install scripts are the most common way npm malware runs.

## publisher

The release was published by an account that didn't publish **the release just before it in the registry**, which is not necessarily the version you had. A maintainer of the previous release taking a turn isn't flagged. A release that moved away from trusted publishing is flagged; moving to it is shown as information.

## provenance

The previous release in the registry had a provenance attestation linking it to a build, and this one doesn't.

## source

The package comes from somewhere other than its registry (git, a URL, a local path or another registry), or its source changed.

## new-package, young

`new-package`: an added package that has only existed for a few weeks. `young`: a version published in the last few days. Most malicious releases are found and pulled within days, so a short wait is a cheap defence.

## vulnerable

OSV knows of vulnerabilities in the new version. Vulnerabilities that an upgrade fixes are listed separately, as good news, and never fail a gate.

## deprecated

The new version is deprecated on npm, or yanked on PyPI or crates.io.

## copyleft, license

`copyleft`: a new or changed package brings in copyleft terms. `license`: a package's licence moved between copyleft and permissive. Formatting changes, such as `Apache 2.0` to `Apache-2.0`, aren't findings; other licence changes are shown as information.

## Information

Some findings are shown as `(info)` and never fail a gate, such as a release moving to trusted publishing, or a licence change that stays permissive. In JSON they have `gating: false`.
