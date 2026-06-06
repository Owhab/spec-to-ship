# Spec to Ship — Agentic Software Engineering

Workshop slide deck on building production-ready software using agentic coding — from idea to deployment with Claude Code, OpenCode, and OpenSpec.

Built with [Slidev](https://sli.dev/).

## Quick Start

```bash
pnpm install
pnpm run dev
```

Visit <http://localhost:3030> — use arrow keys to navigate, or open presenter mode for speaker notes.

## Commands

| Command          | Description                  |
| ---------------- | ---------------------------- |
| `pnpm run dev`   | Start dev server             |
| `pnpm run build` | Build static `dist/`         |
| `pnpm run export`| Export to PDF                |

## Project Structure

```
/
├── slides.md          # Main presentation (single file)
├── components/        # Vue components
├── pages/             # Imported slides
├── snippets/          # Code snippets
├── AGENTS.md          # Agent context file
├── PRD.md             # Product requirements doc
└── package.json
```

## Tech Stack

Slidev v52 · Vue 3 · UnoCSS · Shiki · pnpm
