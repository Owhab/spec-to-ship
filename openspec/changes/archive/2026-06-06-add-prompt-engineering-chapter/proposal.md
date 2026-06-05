## Why

Attendees learn how AI agents work internally (Chapter 2) but have no dedicated guidance on how to communicate effectively with them. Prompt engineering is the single most impactful skill for getting quality output from any AI model — yet it's currently missing from the workshop. This chapter bridges the gap between "understanding agents" and "designing systems for them."

## What Changes

- Add a new **Chapter 3: Basic Prompt Engineering** covering core techniques, common pitfalls, and model-agnostic tips and tricks
- Renumber existing Chapters 3–13 to Chapters 4–14
- Update the agenda slide ("What We'll Cover Today") to include the new chapter under the THINKING section
- Add a `layout: section` divider and chapter slides at the insertion point

## Capabilities

### New Capabilities

- `prompt-engineering-chapter`: A standalone workshop chapter teaching foundational prompt engineering — structured prompting patterns, context grounding, iterative refinement, common anti-patterns, and tips for getting the best output from any AI model (LLMs, coding agents, multi-modal). Includes 4–5 slides with examples and presenter notes.

### Modified Capabilities

<!-- No existing capabilities modified -->

## Impact

- **slides.md**: New content inserted after Chapter 2 (line ~281), existing chapters renumbered, agenda slide updated
- **PRD.md**: Chapter list updated from 13 to 14 chapters with new entry
- **No dependencies, no new packages, no API changes**
