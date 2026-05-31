# CLAUDE.md

This file provides guidance to Claude Code (and other AI assistants) when working in this repository.

## Repository status

**This repository is currently empty.** As of the last update to this file, the repo
contains no source code, build configuration, or application files — only this guidance
document. The sections below describe the project's intended purpose and the conventions
to follow, and should be expanded as real code lands.

> **AI assistants:** When you add the first real code (language, build tooling, entry
> points, test runner), update this file in the same change. Replace the placeholder
> sections below with concrete, verified facts about the codebase — do not leave stale
> or speculative content here.

## Project

- **Name:** HAP Automation (`hap-automation`)
- **Visibility:** Private
- **Purpose:** Automation project ("HAP"). The specific domain has not yet been
  committed to the repository. Confirm the intended scope with the maintainer before
  scaffolding, and record it here once decided.

## Repository structure

There is no structure yet beyond version control metadata and this file:

```
.
├── .git/        # Git metadata
└── CLAUDE.md    # This file
```

Document the directory layout here as it is created (e.g. `src/`, `tests/`, `scripts/`,
config files, CI workflows).

## Development workflow

### Branching

- Do **all** development on the designated feature branch for the task. The current
  working branch is `claude/claude-md-docs-MeEQ8`.
- Create the branch locally if it does not exist; never push to a different branch
  without explicit permission.
- The default/integration branch will be established with the first real commit — record
  its name here once it exists.

### Commits

- Write clear, descriptive commit messages explaining the *why*, not just the *what*.
- Commit related changes together; keep unrelated changes in separate commits.
- Only commit or push when the work for a task is complete (or when explicitly asked).

### Pushing

- Always push with `git push -u origin <branch-name>`.
- On network failures, retry up to 4 times with exponential backoff (2s, 4s, 8s, 16s).

### Pull requests

- After pushing a branch, **always** open a pull request for it if one does not already
  exist. Open it as a **draft**.
- Keep PR descriptions focused on intent and testing notes.

### GitHub access

- This environment uses the GitHub MCP server (tools prefixed `mcp__github__`) for all
  GitHub interactions — PRs, issues, comments, CI status, code browsing. The `gh` CLI,
  `hub`, and direct GitHub API access are **not** available.
- GitHub tool access is scoped to this repository only.

## Build, test, and run

No build system, dependencies, or tests exist yet.

When tooling is introduced, document the exact commands here so they can be run without
guessing, for example:

```
# install dependencies
# build
# run tests
# lint / format
# start the application
```

Also consider adding a SessionStart hook (see Claude Code on the web docs) so that
dependencies, linters, and tests are available automatically in web sessions.

## Conventions

Capture project-specific conventions here as they are established, including:

- Language(s) and runtime/version requirements
- Code style, formatting, and linting rules
- Naming conventions and directory organization
- Secrets/configuration handling (this is a private repo — never commit credentials)
- Testing expectations (frameworks, coverage, where tests live)

## Notes for AI assistants

- Keep this file accurate. If something here no longer matches reality, fix it as part
  of your change rather than leaving it stale.
- Do not invent project details, file paths, or commands. Verify before documenting.
- This is a private repository: be careful never to commit secrets, tokens, or other
  sensitive material.
