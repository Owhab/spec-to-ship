## Context

The workshop presentation (`slides.md`) currently has 13 chapters flowing from mindset (Vibe vs Agentic) through internals (AI Agent Internals), system design, PRDs, context files, OpenSpec, legacy projects, task management, token management, PM workflows, anti-patterns, live build, and summary. Chapter 2 explains how AI agents work internally — the model, harness, and message lifecycle. However, the workshop jumps directly from "how agents work" to "designing systems for them" without teaching attendees how to communicate effectively with the agent. Prompt engineering is the bridge skill.

Slidev enforces no slide count limits, but slides must not overflow viewport bounds. The codebase follows conventions: `layout: section` for chapter dividers, `layout: center` for content, `layout: quote` for opening quotes, HTML comments for presenter notes, and UnoCSS utilities for styling.

## Goals / Non-Goals

**Goals:**
- Insert a complete Chapter 3 after Chapter 2 that teaches practical prompt engineering
- Cover structured prompts, context grounding, iteration workflows, and anti-patterns
- Maintain existing chapter conventions (quote slide, section divider, presenter notes)
- Renumber all subsequent chapters automatically
- Update the agenda slide and PRD.md to reflect the new chapter

**Non-Goals:**
- No custom Vue components
- No new dependencies or packages
- No changes to other chapters' content (only renumbering)
- No multi-file slide imports
- No interactive or runnable code blocks

## Decisions

### Decision 1: Insert as Chapter 3 (after AI Agent Internals)

**Rationale**: The current flow is Chapter 1 (Vibe vs Agentic) → Chapter 2 (AI Agent Internals) → Chapter 3 (System Design). After understanding what agents ARE, the natural next step is learning how to TALK to them — before designing systems around them. This mirrors a learn-to-use-before-you-build philosophy.

**Alternatives considered**:
- After Chapter 5 (Context Files): Rejected because prompt engineering is more foundational than context files; context files ARE a form of prompt engineering
- Before Chapter 1: Rejected because attendees need the mindset shift first
- As an appendix: Rejected because this is core material, not supplementary

### Decision 2: 5 content slides (6 total with section + quote)

**Rationale**: This covers the essential topics without bloating the workshop. Each slide maps to one key technique: structured prompts, context grounding, iteration, anti-patterns, and a summary/takeaway.

**Alternatives considered**:
- 3 slides: Too compressed; can't do examples properly
- 8+ slides: Takes time away from later chapters; prompt engineering is important but shouldn't dominate

### Decision 3: Model-agnostic framing

**Rationale**: The workshop audience uses diverse AI tools (Claude Code, OpenCode, Cursor, ChatGPT, Gemini). Techniques must apply universally. Avoid vendor-specific syntax or features.

**Alternatives considered**:
- Claude-specific only: Rejected; limits relevance for multi-tool audiences
- Full comparison table across models: Rejected; too detailed for a fundamentals chapter

### Decision 4: Quote slide border color — use a distinct accent

**Rationale**: Each chapter uses a consistent left-border accent on its quote slide. For the new chapter, use a `teal` or `cyan` accent to distinguish it from existing chapters (blue for Ch1, green for Ch2, etc.). This maintains visual variety.

## Risks / Trade-offs

- **Risk**: Adding a chapter pushes total workshop time up by ~5 minutes → **Mitigation**: Keep slides concise with clear takeaway-per-slide; presenter can pace faster if needed
- **Risk**: Renumbering could break internal slide references or presenter notes → **Mitigation**: Search for all `Chapter N` references in slides.md and update them all; no other files reference specific chapter numbers
- **Risk**: Content overlap with Chapter 5 (Agent Context Files) → **Mitigation**: Chapter 3 focuses on one-shot prompt techniques; Chapter 5 focuses on persistent project context (AGENTS.md). Cross-reference where appropriate without duplicating
