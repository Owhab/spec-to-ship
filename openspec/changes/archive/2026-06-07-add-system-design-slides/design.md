## Context

The existing System Design chapter (Chapter 4) in `slides.md` has 4 slides: a chapter title, a quote, "The Right Questions," and a "Scalable System Design Checklist" (Data Layer, API & Services, Architecture). The chapter introduces system design concepts but lacks concrete, actionable tech-stack decision checklists. This change adds slides that give the audience practical frameworks they can immediately apply.

Existing conventions in the slides:
- Layouts: `center` for content, `section` for chapter dividers, `quote` for quotes
- Progressive reveals using `v-click` on containers and `v-clicks` on lists
- Grid layouts with Tailwind-compatible UnoCSS classes
- Color-coded sections: purple (data), blue (API), green (architecture), teal/blue/red for other cards
- Each slide has speaker notes in HTML comments
- No emojis in titles

## Goals / Non-Goals

**Goals:**
- Add 4 new slides to Chapter 4 covering backend tech stack, frontend tech stack, application architecture patterns, and scaling strategies
- Each slide follows existing conventions (layout, reveal, coloring, speaker notes)
- Slides are checklist-oriented with progressive reveals for audience engagement
- Inserted before the Chapter 5 section break (line 1261)

**Non-Goals:**
- Modifying existing slides in Chapter 4
- Changing the visual theme or overall presentation style
- Adding interactive components beyond v-click/v-clicks
- Adding new chapters or restructuring the presentation outline

## Decisions

### Slide Placement
Insert the 4 new slides between the existing "Scalable System Design Checklist" slide (ends ~line 1260) and the Chapter 5 section break (line 1261). This keeps all system design content together in Chapter 4 before transitioning to Chapter 5 (PRD).

### Slide Ordering
Backend checklist → Frontend checklist → Architecture Patterns → Scaling Strategies. This flow mirrors the existing three-pillar structure (Data, API, Architecture) but expands with more granular checklists.

### Layout Strategy
Use `layout: center` for all new slides. Each slide uses a `grid` layout (grid-cols-2 or grid-cols-3 depending on category count) with color-coded border cards, consistent with the existing design checklist slide.

### Color Scheme
- Backend categories: blue/purple tones
- Frontend categories: teal/green tones
- Architecture patterns: yellow/amber tones
- Scaling strategies: red/rose tones

### Content Format
Each category card contains a header (bold, colored) and a `v-clicks` bullet list with specific checklist items. This matches the existing "Scalable System Design Checklist" slide pattern exactly.

## Risks / Trade-offs

- **Slide overflow**: Too many checklist items could cause overflow on a single slide → Use 2-3 columns with compact text, split into sub-slides if needed
- **Consistency with existing slides**: New slides must match existing style exactly → Reference existing slide markup directly, reuse same CSS class patterns
