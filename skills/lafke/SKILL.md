---
name: lafke
description: Use the Lafke CLI for basic operations and a combined security check of a project. Use when the user asks to install or set up lafke, check the setup with `lafke doctor`, run an all-in-one security audit with `lafke security`, read its exit codes, or produce SARIF, JSON, JUnit or Markdown reports.
---

# Lafke

Lafke is a CLI that records the trust decision for each dependency in `lafke.lock`, fails
CI when that state drifts, and analyzes source code for vulnerabilities, secrets and unsafe
infrastructure settings. Analysis runs locally; source code is not uploaded.

For dependency checks only, use the `lafke-dependency-security` skill. For source code
analysis only, use the `lafke-sast` skill.

## Check that Lafke is ready

```sh
lafke --version
lafke doctor .
```

- If `lafke` is not found, install it: `curl -fsSL https://lafke.sh/install | sh`. The
  installer checks the SHA-256 and the GitHub attestation, so it needs `gh` signed in.
  Do not pass `--skip-attestation` unless the user asks.
- `lafke doctor` reports a missing or incompatible analysis engine. Fix it with
  `lafke engine install`. `lafke engine status` shows which engine is in use.
- Commands that do not analyze source code (`scan`, `lock`, `verify`, `audit`) work
  without the engine.

## Commands

| Command                   | Use                                                                          |
| ------------------------- | ---------------------------------------------------------------------------- |
| `lafke doctor [path]`     | Check the project setup for security problems                                |
| `lafke security [path]`   | Audit dependencies, source code, secrets and infrastructure in one report    |
| `lafke engine status`     | Show which analysis engine is in use                                         |
| `lafke engine install`    | Download the newest engine that fits this CLI                                |
| `lafke --help`            | List all commands                                                            |

## Run a combined check

```sh
lafke security .                       # text report
lafke security . --format sarif --output lafke.sarif
lafke security . --fail-on medium      # fail on medium and above (default: high)
lafke security . --offline             # skip remote lookups
```

Output formats (`--format`): `text`, `json`, `sarif`, `junit`, `markdown`.

## Exit codes

| Code | Meaning                           |
| ---- | --------------------------------- |
| 0    | Success                           |
| 1    | Trust violation or finding        |
| 2    | Operational error                 |

## Rules for the agent

- Run commands on the path the user names; default to `.`.
- Report findings with their severity and file. Do not hide or downgrade them.
- Do not accept findings (`.lafke/exceptions.yaml`) or edit `lafke.lock` to make a check
  pass unless the user asks for it.
- Use `--offline` only when the user wants no network access, and say so in the report,
  because vulnerability data is then missing.
- `--no-fail` hides a failing exit code; use it only when the user asks.
