## Context

Quote slides currently use a plain `layout: center` slide with bare `<div>` text. They look identical to content slides, missing the visual cue that says "this is a deliberate pause — a conceptual anchor, not content." Making them visually distinct as "quote cards" reinforces their role.

## Goals / Non-Goals

**Goals:**
- Make quote slides visually distinct from regular content slides
- Use a framed card with accent border, subtle background, and decorative quotation mark
- Apply consistently across all 12 chapters

**Non-Goals:**
- Not changing quote text or descriptions
- Not adding new Vue components or CSS files
- Not modifying Slidev theme or build config

## Decisions

1. **Card layout with accent border** — A bordered card container (`border border-gray-700 rounded-lg`) with a colored left accent border (`border-l-4 border-blue-400`) frames the quote. A subtle background (`bg-white/5`) differentiates from the dark slide background.

2. **Decorative quotation mark** — A large `"` character placed as a decorative element in the top-left of the card, styled with low opacity (`text-6xl text-blue-400/20`) for a watermark effect.

3. **Slide layout** — Keep `layout: center` but center the card itself within the slide. Card uses `max-w-2xl mx-auto` to constrain width.

4. **Inline UnoCSS** — All styling uses UnoCSS utility classes directly in HTML. No external CSS or components needed.

## Risks / Trade-offs

- **Consistency with rest of presentation** — The card style differs from other slides. Mitigation: The visual difference is intentional — quote slides ARE different by design. The dark border and muted background keep it within the dark theme.
