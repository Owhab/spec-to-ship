## Why

The workshop covers context files (AGENTS.md, CLAUDE.md, MCP) and subagents but provides no dedicated coverage of **skills/subagents as reusable, domain-specific instruction bundles**. Skills are a core mechanism in both OpenCode and Claude Code for giving AI agents specialized knowledge, workflows, and constraints — yet attendees leave without understanding how to author, load, and chain skills for better output. This gap represents a missing lever for improving agent reliability and output quality.

## What Changes

- Add a new standalone **Chapter 7: Skill Usage for AI Agents** to the slide deck
- Introduce what skills are (reusable agent instruction packs with domain-specific tools, workflows, and constraints)
- Explain the benefits: consistency, reusability, reduced token waste from repeated instructions, better output quality via specialized context
- Demonstrate how to use skills properly: when to load them, how to author them, skill chaining patterns, and anti-patterns
- Renumber all subsequent chapters (current Ch 7–14 become Ch 8–15)
- Update the agenda slide and PRD.md to reflect the new 15-chapter structure

## Capabilities

### New Capabilities
- `skill-usage-chapter`: A new slide sub-section covering skills as reusable AI agent instruction packages — their definition, benefits, usage patterns, authoring guidance, and anti-patterns. Inserted after Chapter 6 (Agent Context Files) as Chapter 7.

### Modified Capabilities
- `chapter-quote-intros`: Chapter 7–14 slides require renumbering to 8–15. The chapter quote intro convention applies to the new Chapter 7 as well.
- `prompt-engineering-chapter`: Agenda slide reference to chapter count (14→15) and THINKING category list must be updated.

## Impact

- `slides.md`: New Chapter 7 slides inserted between Ch 6 and Ch 7 (current). All subsequent chapter heading numbers incremented.
- `PRD.md`: Chapter count updated from 14 to 15, new chapter entry added to the list.
- `openspec/specs/`: New `skill-usage-chapter/spec.md` created.
- `openspec/specs/chapter-quote-intros/`: Delta spec for renumbering.
- `openspec/specs/prompt-engineering-chapter/`: Agenda slide affected (minor).
