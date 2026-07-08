# CLAUDE.md — Anthropic Claude Code

This file provides comprehensive context for AI assistants working with the Claude Code codebase.

## Project Overview

**Claude Code** is Anthropic's official agentic coding tool — a CLI that lives in your terminal, understands your codebase, and executes tasks through natural language commands.

- **Repository**: `anthropics/claude-code`
- **Latest Version**: v2.1.90 (April 2026)
- **License**: See `LICENSE.md`

### Core Capabilities

- Codebase understanding and analysis
- Task execution via natural language
- Git workflow automation
- GitHub integration (via `claude-code-action` and `@claude` mentions)
- Plugin system for extensibility
- Multi-model support (Sonnet, Opus, Haiku)

## Tech Stack

| Layer | Technology |
|-------|------------|
| **Runtime** | Bun (NOT Node.js — Anthropic acquired Bun) |
| **Language** | TypeScript (strict mode) |
| **Terminal UI** | React + Ink |
| **Module System** | ESM with TSX and `react-jsx` transform |
| **Build** | Bun build (compiles to ~20MB bundle) |
| **Monorepo** | Bun workspaces |
| **Formatting** | Prettier |
| **Linting** | ESLint with `@typescript-eslint/strict` |
| **Git Hooks** | Husky (pre-commit) |

## Code Conventions

### TypeScript Rules

- **Strict mode** is enabled
- **Never use `any`** — use `unknown` for truly unknown types
- **Functions**: max 10 lines
- **Module system**: ESM only
- **React JSX transform**: Use `react-jsx`