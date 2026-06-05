## Context

The quote intro slide insertion script added each quote slide with a leading `---` separator. Since the chapter section divider already ends with a closing `---`, this creates a double separator (`---\n\n---`) which Slidev renders as an empty blank slide between the divider and the quote.

The fix is to remove the extraneous `---` so the quote slide merges directly after the section divider's closing separator.

## Goals / Non-Goals

**Goals:**
- Remove 12 blank slides (one per chapter) between section dividers and quote slides
- Quote slide becomes the immediate next slide after the section divider

**Non-Goals:**
- Not changing quote content or styling
- Not moving quote slides to different positions
- Not modifying any other slide structure

## Decisions

1. **Direct removal** — Each blank slide is a single `---\n` line between the divider's closing `---` and the quote slide's `layout: center`. Simply delete the extra `---` separator.

## Risks / Trade-offs

- **Low risk** — A mechanical find-and-remove of 12 identical patterns. Build verification catches any issues.
