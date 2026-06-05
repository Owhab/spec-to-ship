## MODIFIED Requirements

### Requirement: Each chapter has a quote intro slide after the section divider
The presentation SHALL include a quote + description slide immediately after every chapter's `layout: section` divider slide. The quote slide SHALL be the very next slide with no intervening blank slide. Each quote intro slide MUST contain a memorable one-line quote relevant to the chapter topic and a one-sentence description bridging the quote to the chapter's content.

#### Scenario: Quote slide follows chapter divider
- **WHEN** the presenter advances past a chapter's `layout: section` divider slide
- **THEN** a `layout: center` quote slide appears immediately as the next slide with no blank slide in between

#### Scenario: No blank slide between divider and quote
- **WHEN** the presentation slides are rendered
- **THEN** no empty slide appears between any chapter's `layout: section` divider and its corresponding quote intro slide

#### Scenario: Quote is visually prominent
- **WHEN** viewing a chapter quote intro slide
- **THEN** the quote is displayed inside a visually distinct card container with bordered frame, accent left border, subtle background, and decorative quotation mark, clearly separated in style from regular content slides

#### Scenario: All 12 chapters have quote intros
- **WHEN** the presentation is fully built
- **THEN** every chapter (1 through 12) has exactly one quote intro slide between the section divider and the first content slide
