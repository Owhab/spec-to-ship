# Spec: Presenter Notes

## Purpose

Provide the presenter with discussion points, audience questions, and transition cues for every slide via Slidev presenter notes (HTML comments visible only in presenter view).

## Requirements

### Requirement: Every slide has presenter notes with discussion points
The presentation SHALL include presenter notes on every slide. Each note MUST contain at least one discussion point relevant to the slide's content and SHALL be written as an HTML comment block invisible to the audience.

#### Scenario: Notes appear in presenter view
- **WHEN** the presenter opens presenter mode (press G or use `/presenter`)
- **THEN** the presenter notes for the current slide are displayed

#### Scenario: All slides have notes
- **WHEN** the presentation is fully built
- **THEN** every slide has a `<!-- ... -->` comment block containing discussion points

### Requirement: Notes are slide-specific and actionable
Presenter notes SHALL be specific to each slide's content and SHALL NOT be generic placeholder text. Notes SHALL include at least one of: a key emphasis point, an audience question, or a transition cue.

#### Scenario: Notes reference slide content
- **WHEN** reviewing presenter notes for any slide
- **THEN** the notes reference specific topics, diagrams, or examples visible on that slide

### Requirement: Per-slide frontmatter uses closing separator
All per-slide frontmatter blocks in the presentation SHALL use compact formatting (`---\nlayout: X\n---`) with no blank lines between the separator and the layout directive, to ensure Slidev parses layout directives correctly and does not render them as visible text content.

#### Scenario: Layout directive is applied not displayed
- **WHEN** any slide has a `layout:` key in its frontmatter
- **THEN** the compact format ensures the layout is applied to the slide and the raw `layout:` text is not visible on screen

#### Scenario: No frontmatter text leaks into content
- **WHEN** the presentation is built
- **THEN** no `<p>layout: center</p>`, `<p>layout: section</p>`, or `<p>layout: quote</p>` appears in the rendered HTML output
