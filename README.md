# Lafke skills

Agent skills that teach AI coding agents (Claude Code, Codex, Cursor and others) how to use
[Lafke](https://github.com/lafke/lafke): dependency trust, vulnerability audits and source
code analysis. Install them once, then ask your agent in plain language, for example
"check the dependencies of this project".

## Skills

| Skill                                                           | Use                                               | Main commands                  |
| --------------------------------------------------------------- | ------------------------------------------------- | ------------------------------ |
| [`lafke`](skills/lafke)                                         | Basic CLI operation and a combined security check | `doctor` `security`            |
| [`lafke-dependency-security`](skills/lafke-dependency-security) | Dependency trust and vulnerability checks         | `scan` `lock` `verify` `audit` |
| [`lafke-sast`](skills/lafke-sast)                               | Static analysis of your source code               | `sast`                         |

## Install

Requires Node.js 18 or later.

```sh
# all skills
npx skills add lafke/skills

# one skill
npx skills add lafke/skills --skill lafke-sast

# list what is available first
npx skills add lafke/skills --list
```

The command asks which agents to install for. Add `-g` to install for your user instead
of the current project, and `-a claude-code` to pick an agent without the prompt.

Update or remove them later:

```sh
npx skills update
npx skills remove lafke-sast
```

Without `npx`, copy a folder from [`skills/`](skills) into your agent's skills directory,
for example `~/.claude/skills/` for Claude Code.

## Install the Lafke CLI

The skills drive the `lafke` command, so it must be installed:

```sh
curl -fsSL https://lafke.sh/install | sh
lafke doctor .
```

The installer also fetches the analysis engine that `lafke-sast` and `lafke security` need.
If `lafke doctor` reports it missing, run `lafke engine install`. Details are in the
[Lafke README](https://github.com/lafke/lafke#install).

## Usage

Ask your agent, or name a skill directly.

| You say                                                | Skill                       |
| ------------------------------------------------------ | --------------------------- |
| "Check that Lafke works in this project"               | `lafke`                     |
| "Run a full security check and give me a SARIF report" | `lafke`                     |
| "Are any of our dependencies vulnerable?"              | `lafke-dependency-security` |
| "Write the lockfile" or "why does verify fail?"        | `lafke-dependency-security` |
| "Scan our code for vulnerabilities and secrets"        | `lafke-sast`                |

## What the skills will not do

- They do not accept findings, edit `lafke.lock` or re-lock to make a check pass unless you ask.
- They do not use `--skip-attestation` or `--no-fail` unless you ask.
- Your source code is analyzed locally and is not uploaded. See Lafke's
  [privacy notes](https://github.com/lafke/lafke/blob/main/docs/privacy.md).

## Contributing

Read [AGENTS.md](AGENTS.md) for the layout and rules.

## License

Apache-2.0, like Lafke.
