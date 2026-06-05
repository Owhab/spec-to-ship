# PRD: Spec to Ship — Agentic Software Engineering

## Status

Approved

## Problem Statement

Engineering teams adopting AI coding assistants (Claude Code, OpenCode, Cursor) struggle with chaos: lost context between sessions, inconsistent output, scope creep, and no repeatable workflow. Most teams fall into "vibe coding" — describing what they want and accepting whatever the AI produces — which works for side projects but breaks at scale.

## Target Users

- **Backend Developers** — Laravel, Golang, NestJS
- **Frontend & Mobile Developers** — React, Next.js, Flutter, React Native
- **Designers & PMs** — Figma, System Design, Delivery

## Core Features

The workshop slide deck covers 15 chapters:

1. **Vibe Coding vs Agentic Coding** — mindset shift from "AI, surprise me" to "AI, execute my plan"
2. **AI Agent Internals** — models, harness, message lifecycle
3. **Basic Prompt Engineering** — structured prompting, context grounding, iteration, anti-patterns
4. **Designing Systems for Agent-First Projects** — architecture decisions, module boundaries, data layer
5. **Building the PRD** — structured product requirements as the agent's anchor
6. **Agent Context Files** — AGENTS.md, CLAUDE.md, hooks, MCP, subagents
7. **Skill Usage for AI Agents** — reusable instruction packs, benefits, proper usage, authoring, anti-patterns
8. **Spec-Driven Development with OpenSpec** — feature specs as single source of truth
9. **Working With Legacy Projects** — audit-first, strangler fig pattern, do-not-touch lists
10. **Task Management & Context Preservation** — atomic tasks, preventing context loss
11. **Efficient Token Management** — where tokens go, reduction strategies
12. **Project Management with GitHub Projects + CLI** — from TASKS.md to issues to board
13. **Anti-Patterns** — what breaks teams using agentic coding
14. **Live Build** — audience-chosen app built live using the full workflow
15. **The Full Workflow** — end-to-end pipeline summary

## User Flows

1. Presenter opens `pnpm run dev` → slides load in browser at localhost:3030
2. Presenter navigates slides with arrow keys or presenter mode
3. Each chapter transitions with `layout: section` dividers
4. Code examples are syntax-highlighted via Shiki
5. Live build chapter is interactive — audience proposes an app, workflow is demonstrated live

## Non-Functional Requirements

- **Performance**: Slides must load in < 2s in dev mode
- **Dark mode**: `colorSchema: dark` enforced; all slides visible in dark theme
- **Export**: Must be exportable to PDF via `slidev export`
- **Responsive**: Presenter mode and overview mode must work

## Out of Scope (v1)

- Custom Vue components beyond what's already in `components/`
- Multi-file slide imports (all content in single `slides.md`)
- Recording or remote control features
- Monaco editor or runnable code blocks

## Tech Stack

- **Framework**: Slidev v52 (Vite + Vue 3)
- **Styling**: UnoCSS (Tailwind-compatible)
- **Theme**: @slidev/theme-seriph (dark)
- **Highlighter**: Shiki
- **Package Manager**: pnpm

## Acceptance Criteria

- [ ] All 15 chapters present and correctly ordered
- [ ] No slide content overflows or gets cut off
- [ ] Dark theme renders correctly (`colorSchema: dark`)
- [ ] Code blocks syntax-highlighted properly
- [ ] All `layout:` directives parsed as frontmatter (not visible text)
- [ ] `pnpm run dev` starts without errors
- [ ] `pnpm run build` produces static output
- [ ] PRD.md, AGENTS.md, and CLAUDE.md committed to repo root
