# prompt-engineering-chapter Specification

## Purpose

TBD — The prompt engineering chapter introduces foundational prompt engineering skills for agentic software engineering. It covers structured prompting patterns, context grounding, iterative refinement, and common anti-patterns. The chapter is inserted after Chapter 2 ("AI Agent Internals") and before Chapter 4 (formerly Chapter 3, "Designing Systems for Agent-First Projects").

## Requirements

### Requirement: Chapter header slide

The presentation SHALL include a dedicated `layout: section` slide introducing the prompt engineering chapter.

#### Scenario: Chapter 3 section divider appears

- **WHEN** the presenter navigates to the chapter header
- **THEN** a dark section slide displays "# Chapter 3" with "## Basic Prompt Engineering" and optional subtitle "### Tips & Tricks for Any AI Model"
- **THEN** the slide uses `layout: section` with standard chapter divider styling

### Requirement: Quote slide establishing the chapter's premise

The chapter SHALL open with a `layout: quote` slide that frames prompt engineering as a foundational skill.

#### Scenario: Quote slide renders correctly

- **WHEN** the presenter advances past the chapter header
- **THEN** a quote slide displays an impactful statement about the value of good prompts (e.g., "The quality of your output is bounded by the quality of your input")
- **THEN** the quote slide includes a supporting sentence reinforcing the importance of prompt craftsmanship
- **THEN** the quote uses a consistent left-border accent color matching the chapter theme

### Requirement: Structured prompting patterns slide

The chapter SHALL include a slide teaching structured prompting patterns that improve output quality across any AI model.

#### Scenario: Structured prompting techniques are presented

- **WHEN** the presenter reaches this slide
- **THEN** the slide presents at least 3 structured prompting patterns (e.g., role assignment, output format constraints, chain-of-thought, few-shot examples)
- **THEN** each pattern includes a brief code or text example showing the before/after
- **THEN** the slide remains within viewport bounds without content overflow

### Requirement: Context grounding slide

The chapter SHALL include a slide explaining how to ground prompts with relevant context for better results.

#### Scenario: Context grounding techniques are explained

- **WHEN** the presenter reaches this slide
- **THEN** the slide explains how providing relevant files, code snippets, and background information improves output accuracy
- **THEN** the slide includes concrete examples of context-rich vs context-poor prompts
- **THEN** the content connects back to AGENTS.md and project context files introduced in later chapters

### Requirement: Prompt iteration and refinement slide

The chapter SHALL include a slide teaching an iterative refinement workflow for prompts.

#### Scenario: Iterative prompt improvement workflow is shown

- **WHEN** the presenter reaches this slide
- **THEN** the slide presents a repeatable loop: Write → Evaluate → Refine → Repeat
- **THEN** the slide shows a concrete example of a prompt evolving through 2–3 refinement cycles
- **THEN** the content emphasizes that the first prompt is rarely the best prompt

### Requirement: Common prompt anti-patterns slide

The chapter SHALL include a slide covering common prompt engineering mistakes and how to avoid them.

#### Scenario: Anti-patterns are enumerated with fixes

- **WHEN** the presenter reaches this slide
- **THEN** the slide lists at least 3 common anti-patterns (e.g., vague instructions, conflicting constraints, overloaded single prompts)
- **THEN** each anti-pattern includes the problematic prompt and the corrected version
- **THEN** the content applies to all model types (LLMs, coding agents, multi-modal)

### Requirement: Chapter numbering is renumbered

The presentation SHALL renumber all subsequent chapters when the new chapter is inserted.

#### Scenario: Chapters 3–13 become 4–14

- **WHEN** the prompt engineering chapter is inserted after Chapter 2
- **THEN** all `# Chapter N` headings from Chapter 3 through Chapter 13 are incremented by one
- **THEN** the agenda slide ("What We'll Cover Today") reflects the updated chapter count

### Requirement: Agenda slide is updated

The agenda slide SHALL include the new chapter in the THINKING category.

#### Scenario: Prompt engineering appears in the agenda

- **WHEN** the agenda slide is rendered
- **THEN** "Basic Prompt Engineering" appears as a bullet under the THINKING section
- **THEN** the agenda slide's 2-column grid layout remains balanced and visually correct

### Requirement: Presenter notes for each slide

Each content slide in the chapter SHALL include presenter notes with delivery guidance.

#### Scenario: Presenter notes are present

- **WHEN** the presenter views the slide in presenter mode
- **THEN** speaker notes are visible with tips on how to deliver the content, pacing suggestions, and audience engagement prompts
- **THEN** notes are wrapped in `<!--` and `-->` HTML comments

### Requirement: PRD chapter list is updated

The PRD.md SHALL reflect the new chapter in its chapter list.

#### Scenario: PRD shows 14 chapters with new entry

- **WHEN** PRD.md is read
- **THEN** the Core Features section lists 14 chapters
- **THEN** "Basic Prompt Engineering" appears as a new entry between "AI Agent Internals" and "Designing Systems for Agent-First Projects"
- **THEN** subsequent chapter numbers in the list are incremented
