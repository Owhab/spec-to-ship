# Project: Spec to Ship — Agentic Software Engineering

## Stack

- Slides: Slidev v52 (Vite + Vue 3 + UnoCSS)
- Package manager: pnpm
- Entry point: slides.md
- Theme: @slidev/theme-seriph (dark mode)

## Architecture Decisions

- Single-file presentation in `slides.md`
- Slidev per-slide frontmatter for layout directives (`layout: center`, `layout: section`)
- `colorSchema: dark` for consistent dark presentation
- Markdown-only slides with inline HTML where needed
- Shiki highlighter for code blocks
- Slide transitions: `slide-left`

## Code Conventions

- Slide separators: `---` with blank lines before and after
- Per-slide frontmatter: `key: value` immediately after `---`, no closing `---` needed
- Multi-key frontmatter: requires closing `---` (e.g., `layout` + `class`)
- Layouts: `center` for content slides, `section` for chapter dividers
- Code blocks: use fenced code blocks with language tag
- No emojis in titles unless intentional
- HTML classes use Tailwind-compatible UnoCSS utilities (text-sm, mt-6, grid, etc.)
- Keep slides from overflowing: split dense slides into sub-slides

## Module Map

```
/
├── slides.md              ← main presentation
├── package.json           ← dependencies & scripts
├── AGENTS.md              ← this file
├── CLAUDE.md              ← Claude Code specific
├── PRD.md                 ← product requirements doc
├── pages/
│   └── imported-slides.md ← example imported slides
├── components/
│   └── Counter.vue        ← example Vue component
└── .agents/skills/slidev/ ← slidev skill references
```

## Do Not Touch

- `node_modules/` — managed by pnpm
- `.pnpm-store/` — pnpm cache
- `.vite/` — build cache (auto-generated)

## Guidelines

- Keep AGENTS.md in the repo root — always committed
- Be explicit about conventions, not vague
- Include "Do Not Touch" zones
- Add context that won't fit in a single prompt
- Update this file as the project evolves
- This file is read before every agent task

Think of AGENTS.md as the onboarding doc for a new engineer who forgets everything overnight.
