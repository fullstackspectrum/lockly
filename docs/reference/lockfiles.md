---
title: Supported lockfiles
description: The lockfile formats Lockly reads, the versions supported, and what each records.
---

# Supported lockfiles

| File | Ecosystem | Notes |
| --- | --- | --- |
| `package-lock.json`, `npm-shrinkwrap.json` | npm | lockfile v1 to v3; records licences and install scripts |
| `yarn.lock` | npm | Yarn classic and Berry; reads `package.json` to tell direct dependencies |
| `pnpm-lock.yaml` | npm | pnpm 5.4 to 9, and pnpm 10's two-document files |
| `uv.lock` | PyPI | records upload times, so release age needs no lookup |
| `poetry.lock` | PyPI | reads `pyproject.toml` to tell direct dependencies |
| `Pipfile.lock` | PyPI | reads `Pipfile` to tell direct dependencies |
| `go.mod` | Go | reads `go.sum` for hashes and follows `replace` directives; a `go.sum` change alone also works |
| `Cargo.lock` | crates.io | |

## Files with other names

Lockly picks the format from the file name. For a renamed file, pass `--type`:

```console
$ lockly diff --type package-lock old.json new.json
```

`lockly diff --help` lists the type names.

## Direct and transitive dependencies

Where the lockfile or its manifest says which dependencies are direct, Lockly marks them, and the terminal output lists direct changes in full with a count of the rest. Dev dependencies are marked too where the format records them.
