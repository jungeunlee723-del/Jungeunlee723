# CLAUDE.md

This file provides guidance to Claude Code when working in this project.

## Project Overview

<!-- Describe what this project does and its primary goals -->

## Tech Stack

<!-- List languages, frameworks, and key dependencies -->

## Directory Structure

```
.
├── src/          # Source code
├── tests/        # Test files
├── docs/         # Documentation
└── scripts/      # Utility scripts
```

## Development Workflow

### Setup

```bash
# Install dependencies
npm install   # or: pip install -r requirements.txt / cargo build / etc.
```

### Running the App

```bash
npm start     # or project-specific command
```

### Running Tests

```bash
npm test      # or: pytest / cargo test / go test ./...
```

### Linting & Formatting

```bash
npm run lint
npm run format
```

## Key Conventions

- **Branching**: `feature/<name>`, `fix/<name>`, `chore/<name>`
- **Commits**: Conventional commits — `feat:`, `fix:`, `chore:`, `docs:`
- **PRs**: Require passing CI and one approval before merge

## Important Files

| File | Purpose |
|------|---------|
| `PROJECT_TRACKER.md` | Current sprint tasks and progress |

## Known Gotchas

<!-- Document non-obvious constraints, workarounds, or environment quirks -->

## Out of Scope

<!-- Anything Claude should NOT touch or modify without explicit instruction -->
