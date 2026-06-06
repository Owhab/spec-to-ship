# Slide Interactions

## Purpose

Define requirements for click-based progressive reveal interactions (v-click/v-clicks) throughout the Slidev presentation, ensuring consistent pacing, animation behavior, and compatibility with existing transitions and layouts.

## Requirements

### Requirement: Global click progression is enabled
The Slidev presentation SHALL have `clicks: true` in its YAML frontmatter so that `<v-clicks>` and `v-click` directives are active throughout every slide.

#### Scenario: clicks config is present
- **WHEN** the slides.md frontmatter is parsed
- **THEN** the `clicks` key SHALL be set to `true` alongside the existing `transition`, `colorSchema`, and `theme` frontmatter fields

#### Scenario: v-clicks wrapper works
- **WHEN** a slide contains a `<v-clicks>` wrapper around an unordered list
- **THEN** each list item SHALL appear one at a time on each presenter click

### Requirement: Lists reveal incrementally
All unordered lists (`<ul>`) and ordered lists (`<ol>`) in the presentation SHALL be wrapped in `<v-clicks>` so that bullet points and numbered items appear one per click.

#### Scenario: Bullet list reveals item by item
- **WHEN** the presenter advances slides and reaches a slide with a `<v-clicks>`-wrapped `<ul>`
- **THEN** each `<li>` SHALL appear individually with each click
- **AND** the final list state SHALL match the original static rendering

#### Scenario: Ordered list reveals step by step
- **WHEN** a slide contains an ordered list inside `<v-clicks>`
- **THEN** each numbered step SHALL appear in sequence with each click

### Requirement: Grid items reveal incrementally
Content slides using grid layouts SHALL use `<v-clicks>` on the grid container or `v-click` on individual grid children so that cards appear progressively.

#### Scenario: Role cards appear one per click
- **WHEN** the presenter navigates to the "Who Is This Workshop For?" slide
- **THEN** each of the three role cards SHALL appear one at a time per click

#### Scenario: Component cards appear in sequence
- **WHEN** the presenter is on the "Agent Components" slide
- **THEN** each component card SHALL appear one per click

### Requirement: Table rows reveal incrementally
Comparison tables SHALL be wrapped in `<v-clicks>` so that each row appears progressively.

#### Scenario: Comparison table rows reveal one by one
- **WHEN** the presenter navigates to the "Vibe Coding vs Agentic Coding" table slide
- **THEN** each table row SHALL appear one at a time after the header row

### Requirement: Quote slides have animated entry
Quote slides using `layout: quote` SHALL use `v-click` directives for sequential reveal.

#### Scenario: Quote reveals text then attribution
- **WHEN** the presenter navigates to a quote slide
- **THEN** the quote text SHALL appear on the first click
- **AND** the attribution SHALL appear on the second click

### Requirement: Diagram and code block slides reveal with preamble
Slides with Mermaid diagrams or code blocks SHALL show preamble text first, then the diagram/code block on next click.

#### Scenario: Diagram reveals after introductory text
- **WHEN** the presenter navigates to a slide with a Mermaid diagram
- **THEN** the descriptive text SHALL appear first
- **AND** the diagram block SHALL appear on the next click

### Requirement: Section divider slides remain unchanged
Chapter divider slides SHALL NOT receive click-based interactions.

#### Scenario: Section slides display immediately
- **WHEN** the presenter advances to a `layout: section` slide
- **THEN** all content SHALL appear simultaneously without requiring additional clicks

### Requirement: Slide-left transition remains compatible
The existing `transition: slide-left` SHALL continue to work alongside click-based interactions.

#### Scenario: Transition and clicks work together
- **WHEN** the presenter advances between slides
- **THEN** the `slide-left` transition SHALL animate correctly
- **AND** elements within the new slide SHALL respond to clicks independently
