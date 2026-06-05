## ADDED Requirements

### Requirement: Per-slide frontmatter uses closing separator
All per-slide frontmatter blocks in the presentation SHALL include a closing `---` separator to ensure Slidev v52 parses layout directives correctly and does not render them as visible text content.

#### Scenario: Layout directive is applied not displayed
- **WHEN** any slide has a `layout:` key in its frontmatter
- **THEN** the closing `---` ensures the layout is applied to the slide and the raw `layout:` text is not visible on screen

#### Scenario: No frontmatter text leaks into content
- **WHEN** the presentation is built
- **THEN** no `<p>layout: center</p>`, `<p>layout: section</p>`, or `<p>layout: quote</p>` appears in the rendered HTML output
