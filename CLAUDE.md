# CLAUDE.md — SilverGuardWeb

## Repository Overview

**SilverGuardWeb** is the web application repository for the SilverGuard project, hosted at `macquarter/silverguardweb`.

> This file provides context and conventions for AI assistants (Claude Code, Copilot, etc.) working in this repository. Update it as the project evolves.

## Project Status

This repository is newly initialized. The sections below serve as a living guide — fill them in as architecture decisions are made and code is added.

## Tech Stack

<!-- Update as dependencies are added -->
- **Framework**: TBD
- **Language**: TBD
- **Styling**: TBD
- **Database**: TBD
- **Auth**: TBD
- **Deployment**: TBD

## Directory Structure

```
silverguardweb/
├── CLAUDE.md          # This file — AI assistant guide
└── (project files)    # To be added
```

## Development Workflow

### Getting Started

```bash
# Clone the repository
git clone https://github.com/macquarter/silverguardweb.git
cd silverguardweb

# Install dependencies (update command when package manager is chosen)
# npm install / yarn / pnpm install
```

### Common Commands

<!-- Fill in as scripts are added to package.json -->
| Command | Description |
|---------|-------------|
| `TBD`   | Start dev server |
| `TBD`   | Run tests |
| `TBD`   | Lint code |
| `TBD`   | Build for production |

## Coding Conventions

- Follow the linter/formatter configuration in the repo (ESLint, Prettier, etc.) once established.
- Write clear, descriptive commit messages.
- Keep PRs focused on a single concern.

## AI Assistant Guidelines

- **Read before editing**: Always read a file before modifying it.
- **Minimize scope**: Only change what is asked. Do not add unsolicited refactors, comments, or features.
- **Respect existing patterns**: Match the style and conventions already present in the codebase.
- **Test your changes**: Run the test suite after making changes when tests exist.
- **No secrets**: Never commit `.env` files, API keys, or credentials.
- **Branch discipline**: Develop on feature branches, not `main`.
