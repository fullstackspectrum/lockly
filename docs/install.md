---
title: Install
description: Install Lockly with pipx, pip, uvx, Homebrew or Docker.
---

# Install

Lockly is one Python package with no runtime dependencies. It needs Python 3.11 or later.

## pipx or pip

```bash
pipx install lockly
# or
pip install lockly
```

## uvx

Run it without installing:

```bash
uvx lockly diff --base origin/main
```

## Homebrew

```bash
brew install fullstackspectrum/lockly/lockly
```

## Docker

The container image compares two lockfile files. It has no git, so for `--base` use one of the other installs or the [GitHub Action](guides/github-action.md).

```bash
docker run --rm -t -v "$PWD:/data" fullstackspectrum/lockly diff old/package-lock.json package-lock.json
```

Tags follow the release: `:0`, `:0.1` and `:latest`.

## GitHub Action

No install needed: the Action installs Lockly from PyPI on the runner. See [GitHub Action](guides/github-action.md).

## Check it works

```console
$ lockly --version
lockly 0.1.0
```
