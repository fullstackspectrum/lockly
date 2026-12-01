---
title: JSON output
description: The shape of lockly diff --json, for scripts and dashboards.
---

# JSON output

`--json FILE` writes, and `--format json` prints, one object:

```json
{
  "tool": {"name": "lockly", "version": "0.1.0"},
  "summary": {
    "added": 1, "removed": 0, "upgraded": 1, "downgraded": 0, "changed": 1,
    "findings": 4,
    "fixedVulnerabilities": 0
  },
  "lockfiles": [
    {
      "path": "package-lock.json",
      "type": "package-lock",
      "ecosystem": "npm",
      "unchanged": 2,
      "changes": [
        {"kind": "upgraded", "ecosystem": "npm", "name": "left-pad",
         "from": "1.3.0", "to": "1.3.1", "direct": true, "dev": false}
      ],
      "findings": [
        {"kind": "install-script", "lockfile": "package-lock.json", "ecosystem": "npm",
         "name": "left-pad", "version": "1.3.1",
         "message": "runs a script when installed (new in this version)", "gating": true}
      ],
      "fixed": {}
    }
  ],
  "notes": [],
  "failOn": {"categories": ["install-script"], "triggered": {"install-script": 1}}
}
```

## Fields

| Field | |
| --- | --- |
| `summary.findings` | findings worth a review (those with `gating: true`) |
| `summary.fixedVulnerabilities` | vulnerabilities that upgrades in this change fix |
| `lockfiles[].type` | the lockfile format, as `--type` takes it |
| `lockfiles[].unchanged` | packages present on both sides with no change |
| `changes[].kind` | `added`, `removed`, `upgraded`, `downgraded` or `changed` (same version, different contents) |
| `changes[].from`, `to` | versions; `null` on the missing side |
| `changes[].fromMeta`, `toMeta` | what the lockfile and lookups said about each side, where known (hash, source, licence, publisher…) |
| `findings[].kind` | a [finding type](findings.md) |
| `findings[].gating` | `false` for information lines, which never fail a gate |
| `fixed` | `"name version"` → the advisory IDs that upgrade fixed |
| `notes` | what couldn't be checked, such as failed lookups or `--offline` |
| `failOn` | only with `--fail-on`: what was asked for and what was triggered |

The Action reads `summary.findings` for its `findings` output.
