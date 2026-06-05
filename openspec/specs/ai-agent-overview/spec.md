# Spec: AI Agent Overview

## Purpose

Introduce the core architecture of an AI coding agent — model, harness, tools, and system prompt — and how these components fit together.

## Requirements

### Requirement: Agent overview slide introduces core architecture
The presentation SHALL include a section divider and overview slide that defines an AI coding agent, its core components (model, harness, tools, system prompt), and how they relate.

#### Scenario: Section divider introduces the topic
- **WHEN** the presenter reaches the "AI Agent Internals" section divider
- **THEN** the slide displays the section title with the dark section layout

#### Scenario: Architecture overview slide explains component roles
- **WHEN** the presenter advances to the architecture overview slide
- **THEN** the slide displays a Mermaid diagram showing model, harness, tools, system prompt, and user as connected components with labeled relationships

#### Scenario: Component definitions are accessible
- **WHEN** viewing the overview slide
- **THEN** each component has a one-line definition suitable for a technical audience without deep ML background
