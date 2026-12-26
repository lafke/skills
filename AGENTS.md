# AGENTS.md

Instructions for AI coding agents working in this repository. If a user's request
disagrees with this file, the user wins.

## Project

Public agent skills for the Lafke CLI (https://github.com/lafke/lafke). Each skill is a
`SKILL.md` that tells an AI coding agent when and how to run `lafke` commands. The repository
holds no code, only Markdown. Users install the skills with `npx skills add lafke/skills`.

## Layout

- `skills/<name>/SKILL.md`: one directory per skill, named like the skill in lowercase with
  hyphens. Current skills: `lafke` (doctor, security), `lafke-dependency-security` (scan,
  lock, verify, audit) and `lafke-sast` (sast).
- `README.md`: for users. How to install and use the skills. Keep the skill table in sync.
- `AGENTS.md`: this file.

## Rules

- Every `SKILL.md` starts with YAML frontmatter: `name` (equal to the directory name) and
  `description`. The description says what the skill does and when to use it, because the
  agent chooses a skill from it.
- Check every command and flag against the CLI before writing it: run `lafke <command> --help`
  or read `internal/cli` in `lafke/lafke`. Do not document a flag that does not exist.
- The skills describe the CLI as released, not private source. Do not mention the contents
  of the private `lafke/engine` repository.
- A skill must not tell the agent to bypass a safeguard: no `--skip-attestation`, `--no-fail`,
  accepting findings or re-locking to pass a check unless the user asks.
- Never put a secret, token or real finding in a skill or example. Never print a secret value.
- Keep each skill short and scannable: tables, one command per line, no marketing language.
- The name is `Lafke` in prose and `lafke` in code, commands, package names and URLs.
- The first heading of `README.md` is `Lafke skills`, following the brand rule in
  `lafke/brand`.
- Code, comments, commit messages, and everything published to GitHub are in English.
- Every commit message follows Conventional Commits, is all lowercase, and is 30 to 55
  characters long, counting the whole subject line (e.g. `docs(sast): add the assume-params caveat`). A commit has a
  subject line only: no body. Check the length before committing: `printf '%s' "<subject>" | wc -c`
  must print 30 to 55.

## Before you commit

Check the frontmatter of each `SKILL.md` and that the table in `README.md` matches the
directories under `skills/`. If a check cannot run, say so in your final message instead of
committing as if it passed.

## Development scripts

Use Go and prefer its standard library for new development, build, test, evaluation,
audit and release tools. Keep complex logic in Go. Run gofmt, go vet and go test.
Use POSIX sh for public installers and bootstrap steps before Go is available.
Limit Bash to host-specific operations or features POSIX sh cannot provide.
Keep shell launchers thin. Do not add Python scripts, or Python inside shell scripts and workflows.
Avoid other languages for development tools.
Reserve Rust for the engine, reasoning and Rust-specific verification. Product code,
its tests and runtime-specific probes keep their native language. Document the
reason and scope of any exception. Keep existing release and security checks intact.
