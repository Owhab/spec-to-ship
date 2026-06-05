## Why

After adding chapter quote intro slides, a double `---` separator between each chapter's section divider and its quote slide creates an unintended blank slide. This disrupts the presentation flow — the audience sees an empty dark slide between the chapter title and the quote, breaking momentum.

## What Changes

- Remove the extra `---` separator that creates a blank slide between each chapter's section divider closing and the quote slide opening
- Affects all 12 chapters — each has one blank slide to remove

## Capabilities

### Modified Capabilities

- `chapter-quote-intros`: Quote intro slides MUST appear immediately after the chapter section divider slide, not after an intervening blank slide

## Impact

- Affected files: `slides.md` (remove 12 extraneous `---` separators)
- No API or dependency changes
