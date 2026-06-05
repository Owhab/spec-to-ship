## Context

The presentation has 12 chapters, each starting with a `layout: section` divider slide showing the chapter number and title. While functional, these dividers are purely informational — they lack any emotional hook or conceptual bridge to help the audience connect with the material.

The audience is technical (developers, PMs, designers) attending a workshop on agentic software engineering. They benefit from memorable framing that makes abstract concepts concrete and relatable.

## Goals / Non-Goals

**Goals:**
- Add one quote + description slide immediately after each chapter section divider
- Each slide must contain: a bold one-line quote and a one-sentence description
- Quotes should be memorable, relevant to the chapter topic, and varied in origin (engineering wisdom, domain-specific, provocative)
- Maintain the dark theme and `layout: center` convention
- Total addition: 12 slides (one per chapter)

**Non-Goals:**
- Not changing existing chapter content or chapter numbering
- Not adding new Vue components or external dependencies
- Not modifying the slide transition or theme settings
- Not adding attribution/sources for quotes (keeps slides clean)

## Decisions

1. **Slide format** — Each quote slide uses `layout: center` with the quote rendered as a large `<div class="text-2xl">` block and the description as a smaller supporting line. This creates a visual "pause" between the section divider and the first content slide.

2. **Positioning** — Quote slides are inserted immediately after each chapter's `layout: section` divider (after the `---` separator that closes the divider slide). This ensures: divider → quote (hook) → first content slide.

3. **Quote selection** — Quotes are crafted to be original, domain-relevant, and not generic motivational clichés. Each bridges the chapter title to its actual content. No attribution lines are included to keep slides visually clean.

4. **Visual style** — Quote text in `text-white text-2xl font-semibold`, description in `text-gray-400 text-sm mt-4`. A subtle top border or colored accent line may differentiate the quote from description.

5. **Slide count impact** — Adding 12 slides brings the total from ~67 to ~79 slides. Well within Slidev performance limits and reasonable for a workshop.

## Risks / Trade-offs

- **Presentation length** — 12 additional slides add ~3-5 minutes. Mitigation: Quote slides are "glance slides" — the presenter reads them aloud while advancing quickly. No dwell time needed.
- **Quote quality** — Poorly chosen quotes feel forced or cliché. Mitigation: Each quote is purpose-written for its chapter, tying directly to the content that follows.
