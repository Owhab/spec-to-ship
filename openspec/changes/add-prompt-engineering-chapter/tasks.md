## 1. Insert Chapter Divider and Header

- [x] 1.1 Add `---` separator, `layout: section`, and chapter header slide (`# Chapter 3`, `## Basic Prompt Engineering`, `### Tips & Tricks for Any AI Model`) with presenter notes after Chapter 2 (after line ~287 in slides.md)
- [x] 1.2 Add `---` separator and `layout: quote` slide with quote, supporting sentence, and presenter notes using a `teal-400` left-border accent

## 2. Add Content Slides

- [x] 2.1 Add `layout: center` slide on structured prompting patterns (role assignment, output format constraints, chain-of-thought) with before/after examples
- [x] 2.2 Add `layout: center` slide on context grounding (rich vs poor context examples, connection to AGENTS.md)
- [x] 2.3 Add `layout: center` slide on iterative prompt refinement (Write → Evaluate → Refine → Repeat loop with concrete example showing 2–3 iterations)
- [x] 2.4 Add `layout: center` slide on common prompt anti-patterns (vague instructions, conflicting constraints, overloaded prompts) with fixes
- [x] 2.5 Add `layout: center` closing slide with key takeaways (3–5 bullet-point summary)

## 3. Renumber Subsequent Chapters

- [x] 3.1 Renumber all `# Chapter 3` through `# Chapter 13` headings to `# Chapter 4` through `# Chapter 14` in slides.md

## 4. Update Cross-References

- [x] 4.1 Update the agenda slide ("What We'll Cover Today") — add "Basic Prompt Engineering" as a bullet under the THINKING section
- [x] 4.2 Update PRD.md's Core Features chapter list from 13 to 14 chapters with the new entry in correct position
- [x] 4.3 Update PRD.md acceptance criteria to reference 14 chapters

## 5. Verify

- [x] 5.1 Run `pnpm run dev` and confirm slides load without errors
- [x] 5.2 Visually verify all new slides render correctly in dark mode
- [x] 5.3 Confirm all chapter numbers are sequential (1 through 14) with no gaps or duplicates
- [x] 5.4 Confirm agenda slide displays updated chapter list correctly
- [x] 5.5 Run `pnpm run build` and confirm successful static build
