## ADDED Requirements

### Requirement: Context deduplication strategies
The presentation SHALL include slides that teach strategies for identifying and eliminating duplicate context across multiple files (AGENTS.md, CLAUDE.md, ARCHITECTURE.md) to reduce token consumption.

#### Scenario: Duplicate sources are identified
- **WHEN** the audience views the deduplication slides
- **THEN** the slides SHALL list common sources of context duplication such as overlapping AGENTS.md and CLAUDE.md sections, redundant architecture descriptions, and repeated coding conventions

#### Scenario: Deduplication technique is presented
- **WHEN** the audience views the deduplication slides
- **THEN** the slides SHALL present a hierarchical context model where base rules live in one authoritative file and domain-specific overrides live in separate files, with agents instructed to read the hierarchy in order

### Requirement: Context prioritization rules
The presentation SHALL define rules for prioritizing which context to include when token budgets are constrained.

#### Scenario: Prioritization tiers are defined
- **WHEN** the audience views the deduplication slides
- **THEN** the slides SHALL present context prioritization tiers: critical (must include), important (include if space), and optional (droppable for small tasks)

#### Scenario: Progressive reveal is used
- **WHEN** the presenter advances through the deduplication slides
- **THEN** each concept SHALL appear progressively using `v-click` directives
