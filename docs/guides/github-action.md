---
title: GitHub Action
description: Review lockfile changes on every pull request, as one comment that updates in place.
---

# Run Lockly on every pull request

The Action compares a pull request with its base, posts the review as one comment, and edits that comment on every push instead of adding new ones. It also writes the review to the job summary.

## Add the workflow

Save this as `.github/workflows/lockly.yml`:

```yaml
name: Lockfile review
on: pull_request

permissions:
  contents: read
  pull-requests: write   # to post the comment

jobs:
  lockly:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: fullstackspectrum/lockly@v0
        with:
          fail-on: install-script,publisher,hash
```

`actions/checkout` is shallow by default; the Action fetches the base commit itself, so you don't need `fetch-depth: 0`.

When a pull request changes no lockfiles, the Action posts nothing. If it commented on an earlier push, it updates that comment.

## Inputs

| Input | Default | |
| --- | --- | --- |
| `fail-on` | | comma-separated [finding types](../reference/findings.md) that fail the check |
| `base` | the PR's base commit | git ref to compare against |
| `paths` | whole repository | space-separated paths to look for lockfiles in |
| `offline` | `false` | `true` skips registry and OSV lookups |
| `min-age` | `3` | flag versions published less than this many days ago |
| `comment` | `true` | post the PR comment |
| `title` | | title for the comment and reports |
| `html` | `lockly-report.html` | where to write the HTML report |
| `markdown` | `lockly-review.md` | where to write the Markdown summary |
| `json` | `lockly-review.json` | where to write the JSON results |
| `version` | latest | Lockly version to install from PyPI |
| `token` | `github.token` | token for posting the comment |

## Outputs

| Output | |
| --- | --- |
| `findings` | number of findings worth a review |
| `html`, `markdown`, `json` | paths to the reports |

## Keep the HTML report

Upload it as a workflow artifact, so a reviewer can open the full report from the run:

```yaml
      - uses: fullstackspectrum/lockly@v0
        id: lockly
      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: lockly-report
          path: ${{ steps.lockly.outputs.html }}
```

## Pull requests from forks

Fork pull requests get a read-only token, so the comment can't be posted. The Action skips it with a warning, and the job summary still has the full review.

## Monorepos

Limit the search to some folders with `paths`:

```yaml
        with:
          paths: services/api web
```
