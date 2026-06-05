## Why

Per-slide frontmatter lacks closing `---` separators, causing Slidev v52 to render `layout: center`, `layout: section`, and `layout: quote` as visible `<p>` text on slides instead of applying the layout. The built JS confirms: `a('p',null,'layout: center',-1)` appears in the rendered output.

## What Changes

- Add closing `---` after every per-slide frontmatter block (47 slides)
- Pattern: `---\n\nlayout: X\n\n# Content` → `---\n\nlayout: X\n\n---\n\n# Content`

## Capabilities

### Modified Capabilities

- `chapter-quote-intros`: Quote slides MUST use properly closed frontmatter so `layout: quote` is applied correctly
- `ai-agent-overview`: AI agent internals slides MUST use properly closed frontmatter
- `model-internals`: Model internals slides MUST use properly closed frontmatter
- `harness-architecture`: Harness slides MUST use properly closed frontmatter
- `message-lifecycle`: Message lifecycle slides MUST use properly closed frontmatter

## Impact

- Affected files: `slides.md` (insert 47 closing `---` separators after per-slide frontmatter)
- No content or structural changes
