## Context

Ch 2 (AI Agent Internals) explains tokens and context windows. Ch 8 (Task Management) touches on context preservation. But no chapter directly addresses the practical reality: tokens cost money and managing them is a skill. A dedicated chapter bridges the gap between understanding tokens (Ch 2) and optimizing their usage in practice.

**Position**: Inserted as Ch 9, between Ch 8 (Task Management & Context Preservation) and Ch 9 (GitHub Projects). Renumber old Ch 9-12 → 10-13.

## Goals / Non-Goals

**Goals:**
- Add ~5-6 slides covering token economics and practical strategies
- Include: section divider, quote intro, token cost breakdown, optimization strategies, context discipline, and a summary slide
- Match existing chapter conventions (quote slide, `layout: center` content slides, Mermaid diagrams where applicable)

**Non-Goals:**
- Not covering specific API pricing (that changes too fast)
- Not evaluating specific models against each other

## Decisions

1. **Insertion point** — After Ch 8 (Task Management). Token management is the natural follow-up to context preservation — you preserve context to avoid re-spending tokens.

2. **Slide count** — 5-6 slides: section divider, quote, token economics, reduction strategies, context discipline, key takeaway.

3. **Style** — Follows existing conventions: `layout: section` divider, `layout: quote` for quote slide, `layout: center` for content slides. Compact frontmatter format.

## Risks / Trade-offs

- **Chapter count** — Now 13 chapters (was 12). Mitigation: Token management is concise (~5 slides), not bloated.
