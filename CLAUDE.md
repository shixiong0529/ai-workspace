# CLAUDE.md

This file provides guidance to Claude Code when working in this repository.

## Project Overview

This is an AI workspace repository intended for building and experimenting with AI-powered applications and tooling.

## Development Workflow

### Branching
- Feature branches: `feature/<description>`
- Bug fixes: `fix/<description>`
- Experiments: `experiment/<description>`
- Claude-generated branches follow the pattern: `claude/<task-id>`

### Commits
- Write clear, descriptive commit messages in the imperative mood (e.g., "Add user authentication")
- Keep commits focused on a single logical change

### Code Style
- Prefer explicit, readable code over clever one-liners
- Avoid over-engineering; build only what is needed now
- Add comments only where logic is non-obvious

## File Conventions

- Keep the project root clean; place source code in `src/`
- Configuration files belong at the project root
- Tests should mirror the source structure under `tests/`

## Security

- Never commit secrets, API keys, or credentials
- Use environment variables for sensitive configuration
- Validate all external inputs at system boundaries

## Claude-Specific Instructions

- Always read existing files before modifying them
- Prefer editing existing files over creating new ones
- Do not add unrequested features, comments, or refactors
- Ask before taking irreversible or destructive actions (e.g., deleting files, force-pushing)
