---
name: lafke-sast
description: Run static analysis (SAST) on source code with Lafke. Use when the user asks to find vulnerabilities, committed secrets or unsafe infrastructure settings in their own code, run `lafke sast`, import SARIF from another scanner, or produce a SARIF report for code scanning.
---

# Lafke SAST

`lafke sast` finds vulnerabilities, secrets and unsafe infrastructure settings in your own
source code. Analysis runs locally and the code is never uploaded.

## Requirements

`sast` needs the analysis engine, `lafke-engine`, which is released separately.

```sh
lafke doctor .          # reports a missing or incompatible engine
lafke engine install    # download the newest engine that fits this CLI
lafke engine status     # show which engine is in use
```

If `lafke` itself is missing, follow the setup steps in the `lafke` skill.

## Run

```sh
lafke sast .                                   # text report
lafke sast . --fail-on medium                  # exit 1 at medium or above (default: high)
lafke sast . --format sarif --output sast.sarif
lafke sast . --format json
lafke sast . --import other-scanner.sarif      # rank findings from another scanner too
lafke sast . --assume-params                   # Go: treat uncalled function parameters as untrusted
```

`--assume-params` finds more issues, with more false positives. Use it only when handlers
are reached through a registry, and say so in the report.

## Exit codes

`0` success, `1` finding, `2` operational error (for example, no engine).

## Rules for the agent

- Run on the path the user names; default to `.`.
- For each finding, give the rule, severity, file and line, and a concrete fix. Read the
  code before proposing it; do not guess.
- A committed secret must be rotated. Removing it from the file is not enough. Tell the
  user, and never print the secret value.
- Do not accept findings or add exceptions to make the run pass unless the user asks.
- For a combined check that also covers dependencies, use `lafke security`.
