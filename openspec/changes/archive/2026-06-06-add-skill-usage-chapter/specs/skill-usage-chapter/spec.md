# skill-usage-chapter Specification

## Purpose

The skill usage chapter introduces AI agent skills as reusable, domain-specific instruction bundles that give agents specialized knowledge, workflows, and constraints. The chapter covers what skills are, their benefits, proper usage patterns, authoring guidance, and anti-patterns. It is inserted as Chapter 7 after Chapter 6 (Agent Context Files) and before Chapter 7 (Spec-Driven Development with OpenSpec, which becomes Chapter 8).

## Requirements

### Requirement: Chapter section divider

The presentation SHALL include a `layout: section` slide introducing the skill usage chapter as Chapter 7.

#### Scenario: Chapter 7 section divider appears

- **WHEN** the presenter navigates to the chapter header
- **THEN** a dark section slide displays "# Chapter 7" with "## Skill Usage for AI Agents" and optional subtitle "### Reusable Instruction Packs for Better Output"
- **THEN** the slide uses `layout: section` with standard chapter divider styling and appropriate accent color

### Requirement: Chapter quote opener

The chapter SHALL open with a `layout: quote` slide establishing the premise of skills as specialized instruction packages.

#### Scenario: Quote slide renders correctly

- **WHEN** the presenter advances past the chapter section divider
- **THEN** a quote slide displays a statement about skills enabling agents to work smarter (e.g., "Skills turn a generalist agent into a specialist — on demand.")
- **THEN** the quote slide includes a supporting sentence explaining that skills are reusable knowledge packs that replace repeated prompts
- **THEN** the quote uses a consistent left-border accent styling matching existing chapter conventions

### Requirement: What are skills slide

The chapter SHALL include a slide defining AI agent skills and explaining the concept.

#### Scenario: Skills are defined with components

- **WHEN** the presenter reaches this slide
- **THEN** the slide defines skills as reusable, domain-specific instruction bundles that give agents specialized knowledge, workflows, tools, and constraints
- **THEN** the slide lists at least 3 key characteristics: Reusable across sessions, Loadable on demand, Contains domain-specific instructions (not generic conventions)
- **THEN** the slide contrasts skills with AGENTS.md: AGENTS.md is project-wide context, skills are task-specific context

### Requirement: Benefits of skills slide

The chapter SHALL include a slide explaining the benefits of using skills with AI agents.

#### Scenario: Benefits are enumerated

- **WHEN** the presenter reaches this slide
- **THEN** the slide lists at least 4 benefits: Consistency (same rules applied every time), Reusability (write once, use across projects/teams), Token efficiency (specialized instructions loaded only when needed, not in every session), Better output quality (domain-specific context produces more accurate results), Reduced prompt repetition (no need to copy-paste long instructions)
- **THEN** each benefit includes a brief explanation

### Requirement: How to use skills properly slide

The chapter SHALL include a slide teaching proper skill usage patterns for better output.

#### Scenario: Proper usage patterns are taught

- **WHEN** the presenter reaches this slide
- **THEN** the slide covers at least 3 usage patterns: Load skills early (before starting complex tasks in that domain), Match skills to tasks (load the right skill, not every skill), Chain skills sequentially (use output of one skill as input context for the next), Unload skills when done (avoid context pollution from irrelevant specializations)
- **THEN** the slide includes concrete before/after examples showing output quality differences with and without proper skill usage

### Requirement: Authoring skills slide

The chapter SHALL include a slide covering how to author effective skills for AI agents.

#### Scenario: Authoring guidance is provided

- **WHEN** the presenter reaches this slide
- **THEN** the slide covers key authoring principles: Focused scope (one domain per skill), Clear constraints and rules, Include tool-specific instructions where relevant, Provide examples of expected output format
- **THEN** the slide optionally shows a simplified skill template/structure as a code block
- **THEN** the slide emphasizes that skills are living documents — update them based on output quality feedback

### Requirement: Skill anti-patterns slide

The chapter SHALL include a slide covering common mistakes when using skills with AI agents.

#### Scenario: Anti-patterns are listed with fixes

- **WHEN** the presenter reaches this slide
- **THEN** the slide lists at least 3 anti-patterns: Overloading a single skill (too many unrelated domains), Never updating skills (stale instructions that drift from project reality), Loading too many skills at once (context window pollution, contradictory instructions)
- **THEN** each anti-pattern includes the problem description and the corrected approach

### Requirement: Chapter takeaways slide

The chapter SHALL include a summary slide with key takeaways.

#### Scenario: Key takeaways are presented

- **WHEN** the presenter reaches the takeaways slide
- **THEN** the slide summarizes 3-4 key points about skills: Skills are reusable instruction packs, Load the right skill for the right task, Author focused, domain-specific skills, Skills compound — a good skill library speeds up every future task
- **THEN** the slide references that skills are available in both OpenCode and Claude Code ecosystems

### Requirement: Subsequent chapters are renumbered

The presentation SHALL renumber all chapters following the new Chapter 7.

#### Scenario: Chapters 7–14 become 8–15

- **WHEN** the skill usage chapter is inserted as Chapter 7
- **THEN** all `# Chapter N` headings from original Chapter 7 through Chapter 14 are incremented by one
- **THEN** the agenda slide reflects 15 chapters and includes "Skill Usage for AI Agents" in the appropriate category
- **THEN** PRD.md chapter list is updated to 15 chapters with the new entry

### Requirement: Presenter notes for each slide

Each content slide in the chapter SHALL include presenter notes with delivery guidance.

#### Scenario: Presenter notes are present

- **WHEN** the presenter views the slide in presenter mode
- **THEN** speaker notes are visible covering pacing, audience engagement prompts (e.g., "Ask: Who has written reusable prompts or scripts for AI agents?"), and explanations
- **THEN** notes are wrapped in `<!--` and `-->` HTML comments
