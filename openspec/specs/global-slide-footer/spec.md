# Global Slide Footer

## Purpose

Define requirements for a persistent speaker/organizer footer displayed on all presentation slides.

## Requirements

### Requirement: Persistent speaker/organizer footer on all slides
Every slide in the presentation SHALL display a persistent footer or bottom bar containing the speaker name "Abdul Owhab" and the organizer "Coder71 Limited".

#### Scenario: Footer is visible on content slides
- **WHEN** the presenter navigates to any content slide (layouts: center, default, quote)
- **THEN** a footer SHALL be visible at the bottom showing the speaker and organizer information

#### Scenario: Footer is visible on section dividers
- **WHEN** the presenter navigates to a section divider slide (layout: section)
- **THEN** the footer SHALL still be visible

#### Scenario: Footer does not obstruct slide content
- **WHEN** the footer is displayed on any slide
- **THEN** it SHALL be positioned at the very bottom of the slide without overlapping the main content area

### Requirement: Q&A slide removes duplicate speaker info
Since the global footer provides speaker/organizer info on all slides, the Q&A slide SHALL remove its duplicated speaker and organizer information.

#### Scenario: Q&A slide is simplified
- **WHEN** the audience views the Q&A slide
- **THEN** the slide SHALL not duplicate the speaker or organizer information already present in the global footer
