## Context

The Slidev presentation (`slides.md`) currently has 14 chapters covering the agentic software engineering workflow. Chapter 6 covers agent context files (AGENTS.md, CLAUDE.md, hooks, MCP, subagents) but does not cover **skills** — reusable, domain-specific instruction bundles that give AI agents specialized knowledge, workflows, and constraints. Skills are a core mechanism in both OpenCode and Claude Code for improving output consistency and quality.

The new chapter must follow existing conventions: `layout: section` dividers, `layout: quote` openers, `layout: center` content slides, speaker notes wrapped in HTML comments, dark mode compatibility.

## Goals / Non-Goals

**Goals:**
- Add a standalone Chapter 7 covering skill usage for AI agents
- Teach what skills are (reusable agent instruction packs)
- Explain benefits: consistency, reusability, token efficiency, specialized knowledge injection
- Demonstrate proper usage: when to load skills, authoring patterns, skill chaining, anti-patterns
- Renumber all subsequent chapters (Ch 7→8 through Ch 14→15)
- Update agenda slide and PRD.md to reflect 15-chapter structure

**Non-Goals:**
- Creating or publishing actual skill files
- Deep-dive into OpenCode-specific skill API or Claude Code-specific skill API
- Adding new Vue components or custom themes
- Modifying presenter notes conventions

## Decisions

**Placement: After Ch 6 (Agent Context Files), before Ch 7 (OpenSpec)**
- Rationale: Skills are a natural extension of agent context files — they are contextual instruction bundles. Placing them after Ch 6 lets us frame skills as "the next step beyond AGENTS.md" — reusable, shareable context packages.
- Alternative considered: Extend Ch 6 with 2-3 new slides. Rejected because skills deserve dedicated coverage with their own chapter structure, quote slide, and multiple content slides.

**Chapter length: ~6 slides including divider and quote**
- Rationale: Consistent with other chapters (Ch 3 has ~6 slides, Ch 2 has ~8). Enough to cover definition, benefits, usage patterns, and anti-patterns without overwhelming.
- Slide structure: section divider → quote → what are skills → benefits → proper usage → how to author → takeaways

**No model-specific API details**
- Rationale: This workshop is about universal agentic coding principles. OpenCode's skill system and Claude Code's skill system differ in implementation. The chapter focuses on the concept and transferable patterns.
- Alternative considered: Show OpenCode-specific skill YAML format. Rejected to keep the workshop tool-agnostic.

**Speaker notes: Audience engagement prompts**
- Rationale: Skills are a practical tool the audience can use immediately. Speaker notes will include prompts for asking who has used skills, inviting personal experience sharing.

## Risks / Trade-offs

- **Chapter inflation (15 chapters)**: Workshop may feel long. Mitigation: Keep chapter to ~5-6 slides, keep it tight. Presenter can skip or fast-forward if behind schedule.
- **Content overlap with Ch 6 (subagents section)**: Ch 6 already shows subagents as a parallelization concept. Mitigation: Frame Ch 7 as orthogonal — skills are about *specialized instruction*, not parallelization. Focus on authoring and loading skills vs spawning subagents.
- **Abstract without live demo**: The audience sees the concept but doesn't see a skill loaded live. Mitigation: Speaker notes suggest briefly showing a skill file from the repo's `.agents/skills/` directory as a concrete example.
