# System Design Architecture Patterns

## Purpose

Define the requirements for the application architecture patterns slide, covering common architectural choices and decision frameworks for agent-first projects.

## Requirements

### Requirement: Application Architecture Patterns Slide
The presentation SHALL include a slide covering common application architecture patterns and the decision-making framework for choosing among them in agent-first projects.

#### Scenario: Architecture patterns are presented
- **WHEN** the audience views the application architecture slide
- **THEN** the slide SHALL present at least these patterns: Monolithic, Microservices, Modular Monolith, and Event-Driven, each with a concise use-case description

#### Scenario: Decision criteria are included
- **WHEN** the audience views the application architecture slide
- **THEN** the slide SHALL include decision criteria such as team size, deployment complexity, and service boundary ownership

#### Scenario: Progressive reveal is used
- **WHEN** the audience views the application architecture slide
- **THEN** the slide SHALL use Slidev `v-click` directives for progressive content reveal
