## ADDED Requirements

### Requirement: Standardized context file structure
The presentation SHALL include slides that define a standardized structure for agent context files (AGENTS.md, CLAUDE.md, etc.) to ensure consistency across team members and projects.

#### Scenario: AGENTS.md structure is defined
- **WHEN** the audience views the context consistency slides
- **THEN** the slides SHALL present a recommended AGENTS.md structure with sections for stack, architecture decisions, code conventions, module map, do-not-touch zones, and guidelines

#### Scenario: Consistency benefits are explained
- **WHEN** the audience views the context consistency slides
- **THEN** the slides SHALL explain how consistent structure reduces agent ambiguity and token waste

### Requirement: Consistent naming and formatting conventions
The presentation SHALL advocate for consistent naming conventions and formatting across all context files to reduce cognitive load for agents.

#### Scenario: Naming conventions are covered
- **WHEN** the audience views the context consistency slides
- **THEN** the slides SHALL present guidelines for consistent file naming, section header conventions, and code example formatting across context files

#### Scenario: Formatting impact is shown
- **WHEN** the audience views the context consistency slides
- **THEN** the slides SHALL demonstrate a before/after comparison of inconsistent vs consistent context files and the token savings achieved

### Requirement: Progressive reveal is used
All content in the new chapter SHALL use `v-click` directives for progressive reveal.

#### Scenario: Progressive reveal works
- **WHEN** the presenter advances through the context consistency slides
- **THEN** each bullet point and visual SHALL appear progressively using `v-click` directives
