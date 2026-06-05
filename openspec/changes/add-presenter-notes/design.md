## Context

The presentation has ~86 slides across 12 chapters plus intro/outro. Slidev supports presenter notes via HTML comments (`<!-- ... -->`) placed at the end of each slide. These notes are rendered in presenter view but never shown on the main screen.

## Goals / Non-Goals

**Goals:**
- Add presenter notes to every slide (~86 slides)
- Each note includes 1-3 concise discussion points relevant to that slide
- Notes follow a consistent format: emphasis, question/analogy, timing cue
- Notes use plain English, easy to scan during live presentation

**Non-Goals:**
- Not adding presenter notes as separate files — inline HTML comments only
- Not modifying slide content or layout
- Not adding Markdown outside the comment blocks

## Decisions

1. **Format** — Each note block: `<!--\nDiscussion points here\n-->` placed at the end of each slide, before the closing `---` separator.

2. **Content structure** — Each note follows a loose pattern:
   - **Emphasis**: What to highlight / the key takeaway
   - **Question**: A question to pose to the audience (if applicable)
   - **Cue**: Brief timing or transition hint

3. **Batch by chapter** — Notes written chapter by chapter to maintain content awareness and consistent tone.

4. **Python script** — Since this touches 86 slides, a script will match slide boundaries and insert notes. Slide boundaries are `\n---\n` patterns.

## Risks / Trade-offs

- **File size increase** — ~86 note blocks add ~8-12KB. Negligible for Slidev.
- **Note quality** — Generic notes are worse than no notes. Mitigation: Each note is slide-specific, referencing the slide's actual content.
