---
name: lafke-dependency-security
description: Check the trustworthiness and known vulnerabilities of a project's dependencies with Lafke. Use when the user asks to scan dependencies, write or verify `lafke.lock`, find vulnerable or too-new packages, audit npm, PyPI, Cargo, Go or other lockfiles, or fail CI when dependency trust drifts.
---

# Lafke dependency security

Lafke records who and what you trust for each dependency in `lafke.lock`, and fails when
that state drifts. It also checks dependencies against OSV.

If `lafke` is missing or unhealthy, follow the setup steps in the `lafke` skill first.
These commands do not need the analysis engine.

## Workflow

```sh
lafke scan .      # 1. dependency trust report (read only)
lafke lock .      # 2. write lafke.lock after the user accepts the current state
lafke verify .    # 3. fail when the project drifts from lafke.lock
lafke audit .     # 4. known vulnerabilities, ranked by severity
```

| Command             | Use                                                      |
| ------------------- | -------------------------------------------------------- |
| `lafke scan [path]`   | Scan a project and evaluate dependency trust           |
| `lafke lock [path]`   | Write a language-agnostic `lafke.lock`                 |
| `lafke verify [path]` | Verify the current project against `lafke.lock`        |
| `lafke audit [path]`  | Audit dependencies and report findings by severity     |

## Useful options

```sh
lafke verify . --recursive              # every project under the path, each with its own lock
lafke audit . --fail-on medium          # exit 1 at medium or above (default: high)
lafke audit . --min-release-age 7d      # flag releases newer than 7 days (npm, PyPI)
lafke audit . --prioritize              # raise KEV-listed and high-EPSS vulnerabilities
lafke audit . --reachability            # mark vulnerabilities reachable, unreachable or unknown
lafke audit . --format sarif --output audit.sarif
lafke verify . --offline                # no remote lookups
```

`--scorecard` and `--min-scorecard <0-10>` look up OpenSSF Scorecards, and `--prioritize`
queries CISA and FIRST. Both send package names, versions or CVE IDs to public services:
tell the user before using them.

## Exit codes

`0` success, `1` trust violation or finding, `2` operational error.

## Rules for the agent

- Run `scan` first and show the result before writing a lock.
- `lafke lock` records a trust decision. Run it only when the user asks, and show the
  `lafke.lock` diff afterwards.
- When `verify` fails, explain what drifted (added, changed or removed dependency) and ask
  before re-locking. Never re-lock just to turn CI green.
- Do not add entries to `.lafke/exceptions.yaml` without the user's approval.
- For a fix, prefer upgrading the dependency to a patched version, then re-run `audit`.
