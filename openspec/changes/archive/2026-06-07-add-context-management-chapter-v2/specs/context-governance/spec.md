## ADDED Requirements

### Requirement: Context review process
The presentation SHALL describe a lightweight context review process that teams can use to maintain context quality as the project evolves.

#### Scenario: Review cadence is defined
- **WHEN** the audience views the governance slides
- **THEN** the slides SHALL recommend periodic context reviews (e.g., weekly or per-sprint) to remove stale information and update conventions

#### Scenario: Review checklist is presented
- **WHEN** the audience views the governance slides
- **THEN** the slides SHALL provide a review checklist: check for outdated stack references, verify module map accuracy, remove unused conventions, and update do-not-touch zones

### Requirement: Context versioning and changelog
The presentation SHALL recommend versioning context files so teams can track what changed and why.

#### Scenario: Versioning approach is explained
- **WHEN** the audience views the governance slides
- **THEN** the slides SHALL suggest using git history for context versioning and maintaining a brief changelog section in AGENTS.md for significant updates

### Requirement: Team ownership model
The presentation SHALL propose a lightweight ownership model where context files have designated maintainers to prevent drift.

#### Scenario: Ownership model is described
- **WHEN** the audience views the governance slides
- **THEN** the slides SHALL recommend that each context file has an owner responsible for its accuracy and that PRs affecting context require owner review

#### Scenario: Progressive reveal is used
- **WHEN** the presenter advances through the governance slides
- **THEN** each concept SHALL appear progressively using `v-click` directives
