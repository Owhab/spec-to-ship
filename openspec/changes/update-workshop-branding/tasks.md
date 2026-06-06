## 1. Rename Workshop Title

- [x] 1.1 Change YAML frontmatter `title` from "Spec to Ship" to "Idea to Shop" in `slides.md`
- [x] 1.2 Change first slide heading from "Spec to Ship" to "Idea to Shop"
- [x] 1.3 Update "What We'll Cover" list item references if needed
- [x] 1.4 Update closing slide footer text from "Spec to Ship" to "Idea to Shop"

## 2. Redesign First Slide

- [x] 2.1 Update frontmatter `background` to remove cover image dependency for cleaner look
- [x] 2.2 Redesign slide content with creative layout: large title "Idea to Shop", subtitle "Agentic Software Engineering"
- [x] 2.3 Add tagline: "From Concept → Architecture → Production — Without the Chaos"
- [x] 2.4 Add "Speaker: Abdul Owhab" with prominent attribution styling
- [x] 2.5 Add "Organized By: Coder71 Limited" below speaker
- [x] 2.6 Update speaker notes to reflect new branding

## 3. Add Global Slide Footer

- [x] 3.1 Add `<style>` block at the end of `slides.md` with CSS for a persistent footer
- [x] 3.2 Style footer with translucent dark background, small text, positioned at page bottom
- [x] 3.3 Footer content: "Abdul Owhab · Coder71 Limited"
- [x] 3.4 Ensure footer uses `.slidev-layout::after` or similar universal selector to apply to all layouts

## 4. Clean Up Q&A Slide

- [x] 4.1 Remove or simplify the duplicated speaker/organizer info from Q&A slide
- [x] 4.2 Keep the contact/resources section on Q&A slide

## 5. Verification

- [x] 5.1 Run `pnpm build` to verify no build errors
- [x] 5.2 Verify "Idea to Shop" appears in frontmatter title, first slide, and closing slide
- [x] 5.3 Verify speaker/organizer appears on first slide
- [x] 5.4 Verify global footer CSS is included in built output
