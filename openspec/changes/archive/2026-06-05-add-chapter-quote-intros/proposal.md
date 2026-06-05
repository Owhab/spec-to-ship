## Why

The current chapter section dividers only show a title — they lack an emotional or conceptual hook. Adding a memorable quote and concise description before each chapter gives the audience a "mental anchor" that makes the concepts relatable and sticky, improving retention and engagement throughout the workshop.

## What Changes

- Add a quote + description slide immediately after each chapter's `layout: section` divider slide (12 chapters, 12 new slides)
- Each slide contains: a bold one-line quote, a one-sentence description connecting the quote to the chapter's content
- Slides use `layout: center` with large quote text and supporting description
- Uses existing Slidev conventions: dark schema, seriph theme, consistent styling

## Capabilities

### New Capabilities

- `chapter-quote-intros`: A quote + description slide at the start of each chapter that provides an emotional/conceptual hook and a one-sentence bridge to the chapter's technical content

### Modified Capabilities

<!-- No existing capabilities are being modified. -->

## Impact

- Affected files: `slides.md` (12 new slides inserted after each chapter section divider)
- No API, dependency, or structural changes
