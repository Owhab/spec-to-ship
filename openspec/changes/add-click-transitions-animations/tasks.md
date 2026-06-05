## 1. Global Configuration

- [x] 1.1 Add `clicks: true` to the global YAML frontmatter in `slides.md` (alongside `transition: slide-left`)

## 2. Lists — Apply `<v-clicks>` to All Unordered and Ordered Lists

- [x] 2.1 Wrap "Who Is This Workshop For?" audience roles `<ul>` in Chapter 1 with `<v-clicks>`
- [x] 2.2 Wrap "What We'll Cover Today" THINKING/BUILDING/SHIPPING/OUTCOME `<ul>` lists with `<v-clicks>`
- [x] 2.3 Wrap "Where It Works" and "Where It Breaks" lists in Vibe Coding chapter with `<v-clicks>`
- [x] 2.4 Wrap "Key insight" bullet lists in Model Internals / Tokenization / Context Window slides with `<v-clicks>`
- [x] 2.5 Wrap "Trade-offs" ordered list in Context Window slide with `<v-clicks>`
- [x] 2.6 Wrap Harness responsibilities and architecture lists with `<v-clicks>`
- [x] 2.7 Wrap "Starting a New Project: The Right Questions" checklist lists with `<v-clicks>`
- [x] 2.8 Wrap "Scalable System Design Checklist" card lists with `<v-clicks>`
- [x] 2.9 Wrap "What Is a PRD" good PRD contents and "Why PRD is the agent's anchor" lists with `<v-clicks>`
- [x] 2.10 Wrap remaining list slides (Prompt Engineering patterns, anti-patterns, takeaways, MCP servers, AGENTS.md guidelines, CLAUDE.md, hooks info) with `<v-clicks>`

## 3. Grid Items — Apply `v-click` to Card Layouts

- [x] 3.1 Add `v-click` directives to the 3 role cards on "Who Is This Workshop For?" slide (Backend, Frontend, Designers)
- [x] 3.2 Add `v-click` directives to the 4 component cards on "Agent Components" slide (Model, Harness, System Prompt, Tools)
- [x] 3.3 Add `v-click` directives to the 3 tokenization/concept cards on "What Is a Model?" slide
- [x] 3.4 Add `v-click` directives to the 3-column grid on "Scalable System Design Checklist" (Data Layer, API, Architecture)
- [x] 3.5 Add `v-click` directives to the 2-column grid on "Before/After" on "The Real Shift" slide
- [x] 3.6 Add `v-click` directives to the 3-column grid on "Structured Prompting Patterns" slide
- [x] 3.7 Add `v-click` directives to the 2-column grid on "Context Grounding" slide (Poor Context, Rich Context)
- [x] 3.8 Add `v-click` directives to the 3-column iteration example on "The Iteration Loop" slide
- [x] 3.9 Add `v-click` directives to the 3-card pipeline on "PRD → Architecture → Tasks" slide
- [x] 3.10 Add `v-click` directives to remaining grid layout slides

## 4. Tables — Apply `<v-clicks>` to Comparison/Data Tables

- [x] 4.1 Wrap the "Vibe Coding vs Agentic Coding" comparison table (9 rows including header) with `<v-clicks>`, header always visible
- [x] 4.2 Wrap the "Context Window" model comparison table with `<v-clicks>`
- [x] 4.3 Wrap the "Where Does the Time Go?" latency table with `<v-clicks>`
- [x] 4.4 Wrap the "AGENTS.md vs CLAUDE.md" comparison table with `<v-clicks>`

## 5. Quote Slides — Add `v-click` for Sequential Reveal

- [x] 5.1 Add `v-click` to quote slides: quote block on click 1, attribution/commentary on click 2 (Chapter 1: "The tool does not replace the craftsman")
- [x] 5.2 Apply to Chapter 2 quote: "The LLM is the brain. The agent is the body."
- [x] 5.3 Apply to Chapter 4 quote: "A blueprint is cheaper than a rebuild."
- [x] 5.4 Apply to Chapter 5 quote: "Clarity is the cheapest form of speed."
- [x] 5.5 Apply to Chapter 6 quote: "Context is not a nice-to-have. It is infrastructure."
- [x] 5.6 Apply to remaining quote slides (hint: find all `layout: quote` slides)

## 6. Diagram and Code Block Slides — Add `v-click` for Preamble

- [x] 6.1 Add `v-click` separator between descriptive text and Mermaid diagrams on all diagram slides (Anatomy of AI agent, Harness architecture, Tool calling loop, Message lifecycle, Inference flow, Concrete example, Iteration loop)
- [x] 6.2 Add `v-click` separator between explanatory text and code blocks on prompt assembly, code comparison, and syntax-highlighted slides
- [x] 6.3 Ensure Mermaid diagrams render correctly outside of `<v-clicks>` wrappers (per design decision 4 risk mitigation)

## 7. Section Dividers — Verify Untouched

- [x] 7.1 Verify all `layout: section` slides have no `<v-clicks>` or `v-click` directives
- [x] 7.2 Verify section dividers render all content simultaneously in dev mode

## 8. Verification and Testing

- [x] 8.1 Run `pnpm run dev` and verify slides load without errors
- [x] 8.2 Click through 5+ slides in dev mode to verify progressive reveal works
- [x] 8.3 Verify `slide-left` transition still animates correctly between slides
- [x] 8.4 Verify all grid layouts render correctly (no broken columns, no overflow)
- [x] 8.5 Verify all `<v-clicks>`-wrapped content has correct final state (all items visible after last click)
- [x] 8.6 Run `pnpm run build` to verify static export still works
