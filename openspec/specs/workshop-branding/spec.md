# Workshop Branding

## Purpose

Define requirements for workshop title, first slide design, speaker attribution, and organizer branding throughout the presentation.

## Requirements

### Requirement: Creative first slide with speaker branding
The presentation's first slide SHALL be redesigned with a creative layout that prominently displays the workshop title "Idea to Shop", the subtitle "Agentic Software Engineering", the speaker name "Abdul Owhab" clearly attributed as Speaker, and "Coder71 Limited" as the organizing entity.

#### Scenario: Speaker attribution is displayed
- **WHEN** the audience views the first slide
- **THEN** the slide SHALL show "Speaker: Abdul Owhab" in a clearly visible format

#### Scenario: Organizer credit is displayed
- **WHEN** the audience views the first slide
- **THEN** the slide SHALL show "Organized By: Coder71 Limited"

#### Scenario: Workshop title uses new branding
- **WHEN** the audience views the first slide
- **THEN** the slide SHALL display "Idea to Shop" as the primary title instead of "Spec to Ship"

### Requirement: Workshop title renamed globally
All references to "Spec to Ship" throughout the presentation SHALL be replaced with "Idea to Shop", including the YAML frontmatter title, the first slide heading, and the closing slide footer.

#### Scenario: Frontmatter title is updated
- **WHEN** the slides.md YAML frontmatter is parsed
- **THEN** the `title` field SHALL read "Idea to Shop: Agentic Software Engineering"

#### Scenario: All text references are updated
- **WHEN** any slide text or footer contains "Spec to Ship"
- **THEN** it SHALL be replaced with "Idea to Shop"
