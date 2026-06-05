## 1. Renumber Existing Chapters

- [x] 1.1 Increment `slides.md` chapter heading numbers: Ch 7→8 through Ch 14→15 in all `# Chapter N` headings and `layout: section` dividers
- [x] 1.2 Update all internal references and cross-chapter mentions that reference old chapter numbers in presenter notes and body text

## 2. Add Chapter 7 Section Divider and Quote

- [x] 2.1 Insert `layout: section` divider slide for Chapter 7 with title "Skill Usage for AI Agents" and subtitle "Reusable Instruction Packs for Better Output" after current Chapter 6 slides and before the renumbered Chapter 8
- [x] 2.2 Insert `layout: quote` opener slide with an impactful quote about skills turning generalists into specialists on demand
- [x] 2.3 Add presenter notes to both divider and quote slides following existing conventions (`<!--` / `-->` comments)

## 3. Create Core Content Slides

- [x] 3.1 Create "What Are Skills?" slide — define skills as reusable, domain-specific instruction bundles; contrast with AGENTS.md
- [x] 3.2 Create "Benefits of Skills" slide — list at least 4 benefits: consistency, reusability, token efficiency, better output quality
- [x] 3.3 Create "How to Use Skills Properly" slide — cover loading, matching, chaining, and unloading patterns with concrete examples
- [x] 3.4 Create "Authoring Skills" slide — show principles for writing effective skills: focused scope, clear constraints, tool-specific instructions; optionally include simplified template
- [x] 3.5 Create "Skill Anti-Patterns" slide — list at least 3 common mistakes with fixes: overloading, stale skills, context pollution
- [x] 3.6 Create "Skill Usage Key Takeaways" summary slide — 3-4 key points, closing the chapter
- [x] 3.7 Add presenter notes to every content slide with delivery guidance and audience engagement prompts

## 4. Update Agenda and PRD

- [x] 4.1 Update agenda slide ("What We'll Cover Today") to include "Skill Usage for AI Agents" in the appropriate category and reflect 15 chapters
- [x] 4.2 Update PRD.md: increment chapter count to 15, add new chapter entry to the Core Features list in correct position
- [x] 4.3 Verify all 14 original chapters are renumbered correctly and no orphan references remain

## 5. Validation

- [x] 5.1 Run `pnpm run dev` and verify slides render without errors
- [x] 5.2 Navigate through all slides to confirm no content overflow, correct dark theme, and proper transition between chapters
- [x] 5.3 Verify presenter notes are visible in presenter mode for all new slides
- [x] 5.4 Verify `pnpm run build` produces static output successfully
