## Why

Chapter 4 (Designing Systems for Agent-First Projects) currently has only 4 slides. It introduces the concept of system design but lacks concrete, actionable tech-stack checklists the audience can apply immediately. Attendees need practical guidance on making backend and frontend technology choices, designing application architecture, and planning for scale — all in the context of agent-first development.

## What Changes

- Add backend tech-stack checklist slides (database, auth/ORM, rate limiting, API patterns, caching, logging)
- Add frontend tech-stack checklist slides (framework, state management, UI library, styling, auth client, bundler)
- Add application architecture pattern slides (monolith vs microservices, layered architecture, event-driven)
- Add scaling strategy slides (horizontal scaling, database scaling, caching layers, CDN, async processing)
- Each slide follows existing conventions: `v-click` progressive reveals, grid layouts, color-coded sections

## Capabilities

### New Capabilities
- `system-design-backend-checklist`: Backend technology stack selection checklist for agent-first projects
- `system-design-frontend-checklist`: Frontend technology stack selection checklist for agent-first projects
- `system-design-architecture-patterns`: Application architecture patterns and decision frameworks
- `system-design-scaling-strategies`: Scaling strategies and infrastructure considerations

### Modified Capabilities
<!-- No existing capabilities are having their requirements changed -->

## Impact

- `slides.md`: New slides inserted into Chapter 4 (before the Chapter 5 section break around line 1260)
- Colored section styling in UnoCSS consistent with existing system design slides
