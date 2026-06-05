## ADDED Requirements

### Requirement: Each chapter has a quote intro slide after the section divider
The presentation SHALL include a quote + description slide immediately after every chapter's `layout: section` divider slide. Each quote intro slide MUST contain a memorable one-line quote relevant to the chapter topic and a one-sentence description bridging the quote to the chapter's content.

#### Scenario: Quote slide follows chapter divider
- **WHEN** the presenter advances past a chapter's `layout: section` divider slide
- **THEN** a `layout: center` quote slide appears before the chapter's first content slide

#### Scenario: Quote is visually prominent
- **WHEN** viewing a chapter quote intro slide
- **THEN** the quote text is displayed in large, high-contrast white text and the description appears below in muted gray text

#### Scenario: All 12 chapters have quote intros
- **WHEN** the presentation is fully built
- **THEN** every chapter (1 through 12) has exactly one quote intro slide between the section divider and the first content slide

### Requirement: Quote content is chapter-relevant
Each quote intro slide SHALL contain content specifically crafted for its chapter topic and SHALL NOT be a generic motivational quote unrelated to the chapter material.

#### Scenario: Quote connects to chapter theme
- **WHEN** viewing a chapter's quote intro slide
- **THEN** the quote and description directly relate to the chapter's subject matter and prepare the audience for the content that follows
