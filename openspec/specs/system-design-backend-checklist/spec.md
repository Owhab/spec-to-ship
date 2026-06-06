# System Design Backend Checklist

## Purpose

Define the requirements for the backend tech stack checklist slide in the presentation, covering key technology decisions for agent-first projects.

## Requirements

### Requirement: Backend Tech Stack Checklist
The presentation SHALL include a slide with a comprehensive backend technology stack checklist covering major decision categories for agent-first projects.

#### Scenario: Backend checklist covers all categories
- **WHEN** the audience views the backend checklist slide
- **THEN** the slide SHALL include checklist items organized under at least these categories: Language & Runtime, Database (SQL/NoSQL), Authentication & Authorization, ORM/Data Access, API Framework, Rate Limiting, Caching, Logging & Observability, and Background Jobs/Queues

#### Scenario: Checklist uses progressive reveal
- **WHEN** the audience views the backend checklist slide
- **THEN** each category and its items SHALL appear progressively using Slidev `v-click` directives

### Requirement: Frontend Tech Stack Checklist
The presentation SHALL include a slide with a comprehensive frontend technology stack checklist covering major decision categories for agent-first projects.

#### Scenario: Frontend checklist covers all categories
- **WHEN** the audience views the frontend checklist slide
- **THEN** the slide SHALL include checklist items organized under at least these categories: Framework, State Management, UI Component Library, Styling Solution, Auth Client, HTTP Client, Build Tool & Bundler, and Testing Framework

#### Scenario: Checklist uses progressive reveal
- **WHEN** the audience views the frontend checklist slide
- **THEN** each category and its items SHALL appear progressively using Slidev `v-click` directives
