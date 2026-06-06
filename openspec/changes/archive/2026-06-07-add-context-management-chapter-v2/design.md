## Context

The presentation currently has 15 chapters. Chapter 11 ("Efficient Token Management") covers practical token-saving techniques. This new chapter complements it by addressing the structural layer beneath token efficiency: how consistency and standards in context files prevent token waste at the source.

Existing conventions:
- `layout: section` for chapter dividers, `layout: center` for content, `layout: quote` for quotes
- Progressive reveals using `v-click` on individual elements (no `v-clicks` nesting)
- Grid layouts with color-coded cards
- Speaker notes in HTML comments
- Slide transitions: `slide-left`
- Chapter numbering: `# Chapter N`

## Goals / Non-Goals

**Goals:**
- Add a new chapter (approximately 4-5 slides) on efficient context management through consistency and standards
- Insert after Chapter 11 (line ~3127) and before Chapter 12 (line ~3128)
- Renumber existing chapters 12-15 to 13-16
- Follow all existing conventions (layouts, reveals, colors, speaker notes)

**Non-Goals:**
- Modifying existing Chapter 11 content
- Changing the overall presentation style or theme
- Adding interactive Vue components
- Modifying chapter content outside the insertion zone

## Decisions

### Chapter placement
Insert as new Chapter 12 after Chapter 11 (Efficient Token Management). Thematically, this flows naturally: Chapter 11 covers "how to save tokens," Chapter 12 covers "how to organize context so you don't waste tokens in the first place."

### Chapter numbering
Renumber existing Chapters 12-15 to 13-16. This keeps the sequential numbering intact without gaps.

### Slide structure (4-5 slides)
1. **Chapter title** (`layout: section`): "Efficient Context Management" with subtitle "Consistency & Standards"
2. **Quote slide** (`layout: quote`): A quote about consistency being the foundation of efficiency
3. **Context Consistency Standards** (`layout: center`): Standardized file structures, naming conventions, formatting — grid layout with before/after comparison
4. **Deduplication Strategies** (`layout: center`): Hierarchical context model, prioritization tiers — grid layout with tiers
5. **Context Governance** (`layout: center`): Review process, versioning, ownership model — checklist cards

### Color scheme
Yellow/amber tones to differentiate from adjacent chapters and complement the token management theme.

### Reveal strategy
Use `v-click` on individual elements (not `v-clicks`). Each card and item appears progressively.

## Risks / Trade-offs

- **Chapter renumbering error**: Renumbering 4 chapters risks mistakes → Verify each chapter header line carefully after edit
- **Slide overflow**: 5 slides of dense content may feel heavy → Keep each card concise, use grid layouts to maximize space
- **Overlap with Chapter 11 content**: Chapter 11 covers token management, new chapter covers consistency → Draw a clear distinction: Ch11 = "optimize what you send," Ch12 = "don't send redundant things"
