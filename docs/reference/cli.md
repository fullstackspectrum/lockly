---
title: CLI flags
description: Every lockly diff option, with defaults.
---

# CLI flags

```text
lockly diff OLD NEW [options]
lockly diff --base REF [--head REF] [PATH...] [options]
```

## Arguments

| Flag | Default | |
| --- | --- | --- |
| `PATH...` | | two lockfiles (old, new); with `--base`, paths to limit the search to |
| `-b`, `--base REF` | | compare every lockfile changed since REF (its merge base with `--head`) |
| `--head REF` | working tree | with `--base`: the other side |
| `-t`, `--type TYPE` | from the file name | lockfile type, for files with other names |

## Checks

| Flag | Default | |
| --- | --- | --- |
| `--offline` | off | no registry or OSV lookups (or set `LOCKLY_OFFLINE=1`) |
| `--min-age DAYS` | `3` | flag versions published less than DAYS ago |
| `--new-package-days DAYS` | `30` | flag added packages first published less than DAYS ago |
| `--no-cache` | off | don't read or write the lookup cache in `~/.cache/lockly` |

## Output

| Flag | Default | |
| --- | --- | --- |
| `-f`, `--format FORMAT` | `text` | what to print: `text`, `markdown` or `json` |
| `--html FILE` | | write a self-contained HTML report that works offline |
| `--markdown FILE` | | write Markdown sized for a pull request comment |
| `--json FILE` | | write everything as [JSON](json.md) |
| `-q`, `--quiet` | off | print nothing to stdout |

## CI gating

| Flag | Default | |
| --- | --- | --- |
| `--fail-on LIST` | | exit `1` if any of these comma-separated [finding types](findings.md) occur, or `any` |

## Display

| Flag | Default | |
| --- | --- | --- |
| `--title TEXT` | | title for the HTML and Markdown reports |
| `--theme THEME` | `dark` | HTML report theme: `dark` or `light` |
| `--limit N` | `100` | rows per section in text and Markdown output |
| `--no-color` | off | plain terminal output; `NO_COLOR` and `FORCE_COLOR` are respected too |

## Environment

| Variable | |
| --- | --- |
| `LOCKLY_OFFLINE` | any non-empty value works like `--offline` |
| `LOCKLY_CACHE_DIR` | where to cache lookups, instead of `~/.cache/lockly` |
| `NO_COLOR`, `FORCE_COLOR` | turn terminal colour off or on |

## Exit codes

| Code | Meaning |
| --- | --- |
| `0` | passed, or nothing in `--fail-on` occurred |
| `1` | a `--fail-on` type occurred |
| `2` | bad usage, or a lockfile or git ref that can't be read |
