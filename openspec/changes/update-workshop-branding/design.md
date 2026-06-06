## Context

The presentation currently has basic branding: title "Spec to Ship" in YAML frontmatter and on the first slide, a small "Workshop · Coder71 Limited" line on slide 1, and speaker/organizer info only on the Q&A slide. No persistent footer exists.

Slidev conventions in this project:
- YAML frontmatter with `title`, `theme`, `colorSchema`, `transition`
- `class: text-center` on first slide for centering
- UnoCSS for styling
- Vue components supported in `components/` directory

## Goals / Non-Goals

**Goals:**
- Redesign first slide with creative layout, speaker name, and organizer credit
- Rename "Spec to Ship" → "Idea to Shop" everywhere
- Add persistent footer on all slides with speaker + organizer
- Simplify Q&A slide to avoid duplication

**Non-Goals:**
- Changing the seriph theme or dark color scheme
- Adding company logos (beyond text credit)
- Modifying slide content beyond title/name changes and footer addition
- Adding animations or transitions beyond existing conventions

## Decisions

### Global footer approach
Use a `<style>` block at the end of `slides.md` with a CSS `::after` pseudo-element on `.slidev-layout` to inject a footer bar, OR use Slidev's built-in drawing/layout extension. **Decision**: Use a CSS approach with a fixed-position footer via a custom style block — simplest, no new files needed, works with all layouts.

### Title rename scope
"Spec to Ship" appears in:
- YAML frontmatter title (line 5)
- First slide heading (line 18)
- Closing slide footer (line 3784)
Plus any speaker notes and "What We'll Cover" list items.

### First slide layout
Creative but consistent with dark theme. Structure:
- Large title: "Idea to Shop" 
- Subtitle: "Agentic Software Engineering"
- Tagline: "From Concept → Architecture → Production"
- Speaker attribution card: "Speaker: Abdul Owhab"
- Organizer credit: "Organized By: Coder71 Limited"

### Color scheme for branding elements
Keep existing pink/rose tones consistent with the designers chapter, or use a clean white/gray for the footer.

## Risks / Trade-offs

- **CSS footer may overlap content on dense slides** → Use translucent background, small text, position at very bottom with padding
- **Global CSS may not apply to all layouts** → Test with section, center, quote layouts; use `.slidev-layout` class which is universal
- **First slide redesign too busy** → Keep it clean, use hierarchy: title → subtitle → speaker → organizer (top to bottom)
