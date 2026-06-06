## Why

The slide deck is entirely static — all content on every slide appears simultaneously. For a workshop presentation, progressive reveal of bullet points, diagrams, and code blocks is essential for audience engagement and pacing. Without click-based interaction, the presenter has no control over information flow.

## What Changes

- Enable Slidev's built-in `clicks` system so `<v-clicks>` and `v-click` directives work
- Wrap unordered lists, table rows, grid items, and code examples in `<v-clicks>` for incremental reveal
- Add `v-click` directives to individual elements for step-by-step content progression
- Apply consistent click-based reveals across all 15 chapters of the slide deck
- Ensure transitions (`slide-left`) and animations complement the click interactions

## Capabilities

### New Capabilities

- `slide-interactions`: Progressive content reveal via click-based interaction using Slidev's `<v-clicks>` and `v-click` directives, applied consistently across all slides with lists, steps, diagrams, or structured content blocks.

### Modified Capabilities

<!-- No existing specs are modified — this is purely an additive presentation enhancement. -->

## Impact

- `slides.md`: Most slides will gain `<v-clicks>` wrappers or `v-click` directives on elements
- Slidev frontmatter: `clicks: true` will be added to the global config
- No dependencies, APIs, or backend changes — purely presentation-layer markup
