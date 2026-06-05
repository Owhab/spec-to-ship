## Context

The project is a Slidev presentation (`slides.md`) using the seriph dark theme with slide-left transitions. The presentation currently covers project-level topics but lacks slides explaining AI coding agent internals. The audience is technical and familiar with software engineering concepts.

Constraints from AGENTS.md:
- Slidev v52 with Vue 3 + UnoCSS
- Single-file presentation in `slides.md` with per-slide frontmatter
- `colorSchema: dark`, `layout: center` for content slides, `layout: section` for chapter dividers
- Shiki highlighter for code blocks, Mermaid supported for diagrams
- Slide separators: `---` with blank lines before and after

## Goals / Non-Goals

**Goals:**
- Add ~12-15 slides covering the four capability areas
- Use Mermaid diagrams for architecture and flow visualizations
- Maintain consistency with existing slide conventions (layout, styling, transitions)
- Explain concepts at a level accessible to software engineers without deep ML background
- Show the end-to-end message lifecycle as a concrete, traceable flow

**Non-Goals:**
- Not adding interactive demos or live coding
- Not covering model training, fine-tuning, or inference optimization internals
- Not adding new Vue components (inline HTML where needed is acceptable)
- Not modifying the Slidev theme or build configuration

## Decisions

1. **Mermaid for diagrams** — Slidev supports Mermaid natively via ````mermaid` code blocks. This avoids external asset dependencies and renders inline. Used for architecture diagrams, flow charts, and sequence diagrams.

2. **Slide grouping with section dividers** — Each of the four capability areas gets a `layout: section` divider slide, followed by 2-4 `layout: center` content slides. This matches the existing presentation structure.

3. **Insertion point** — New slides form **Chapter 2**, inserted right after the "Vibe Coding vs Agentic Coding" chapter. This gives the audience foundational knowledge about what AI agents are before learning the methodology. Existing chapters 2-11 are renumbered to 3-12.

4. **Visual style** — Mermaid diagrams use a dark-compatible theme. Key concepts are highlighted with UnoCSS utility classes (e.g., `text-green-400` for model, `text-blue-400` for harness).

5. **Progressive depth** — Slides start high-level (agent overview) and drill into specifics (model, harness) before tying it together with the message lifecycle trace. This builds understanding incrementally.

## Risks / Trade-offs

- **Diagram readability on dark theme** — Mermaid's `dark` theme may not render all colors clearly. Mitigation: Test locally with `pnpm dev` and adjust diagram colors if needed.
- **Slide overflow** — Dense topics (especially message lifecycle) risk slides that are too long. Mitigation: Split dense topics into sub-slides following existing conventions.
- **Content accuracy** — AI agent internals evolve rapidly. Mitigation: Keep slides at a conceptual level that remains accurate across model/harness versions.
