# CLAUDE.md

This file provides context for AI assistants (Claude Code and others) working in this repository.

## Repository Overview

**Name:** first-pr-demo  
**Purpose:** Demo repository for creating a first pull request  
**GitHub:** `saikalydany-maker/first-pr-demo`  
**Default branch:** `main`

This is a minimal demonstration repository. As of its initial state it contains only a `README.md`. Future development should follow the conventions below.

## Repository Structure

```
first-pr-demo/
└── README.md       # Project description
```

As the project grows, add new files to this section to keep it current.

## Development Workflow

### Branching

- Work on feature branches named descriptively (e.g., `feature/add-login`, `fix/typo-in-readme`)
- Claude Code branches follow the pattern `claude/<short-description>-<id>`
- Never commit directly to `main`

### Making Changes

1. Check out or create a feature branch from `main`
2. Make changes, keeping commits small and focused
3. Write a clear commit message (imperative mood, ≤72 chars on the first line)
4. Push to `origin/<branch-name>` with `git push -u origin <branch-name>`
5. Open a pull request targeting `main`

### Commit Messages

Follow this format:

```
Short summary in imperative mood (≤72 chars)

Optional longer description if the why is non-obvious.
```

Examples of good commit messages:
- `Add contributing guidelines`
- `Fix typo in README`
- `Update project description`

### Pull Requests

- Keep PRs focused on a single concern
- Write a clear description of what changed and why
- Link any related issues in the PR body

## Conventions

- **No generated files committed** unless they are the intended deliverable
- **No secrets or credentials** in any committed file
- **Markdown files** use ATX-style headings (`#`, `##`, etc.) and fenced code blocks
- **Line endings:** LF (Unix-style)

## Git Hygiene

- `main` is the protected default branch — all changes go through PRs
- Keep the commit history clean; squash fixup commits before merging when appropriate
- Tag releases if versioning is introduced

## Notes for AI Assistants

- This repository is intentionally minimal — do not add boilerplate, scaffolding, or tooling unless the user explicitly requests it
- When adding new files, update the "Repository Structure" section above
- Prefer editing existing files over creating new ones
- Do not add comments that explain what code does — only add them when the *why* is non-obvious
- Always push changes to the designated feature branch and confirm with the user before opening a PR
