## 1. AI Agent Overview Slides

- [x] 1.1 Add "AI Agent Internals" top-level section divider slide (`layout: section`)
- [x] 1.2 Add architecture overview slide with Mermaid diagram showing model, harness, tools, system prompt, user and their relationships
- [x] 1.3 Add component definitions slide with one-line explanations for each component

## 2. Model Internals Slides

- [x] 2.1 Add "How Models Work" section divider slide (`layout: section`)
- [x] 2.2 Add model definition slide explaining tokenization, context windows, and autoregressive generation
- [x] 2.3 Add tokenization example slide with concrete sentence-to-tokens visual breakdown
- [x] 2.4 Add context window slide explaining capacity limits and trade-offs with cost/latency
- [x] 2.5 Add inference flow slide with Mermaid sequence diagram (prompt in → transformer → probability → sample → repeat)

## 3. Harness Architecture Slides

- [x] 3.1 Add "How the Harness Works" section divider slide (`layout: section`)
- [x] 3.2 Add harness definition slide explaining orchestration, prompt assembly, output parsing, tool execution
- [x] 3.3 Add harness architecture slide with Mermaid diagram showing harness as central coordinator
- [x] 3.4 Add tool calling loop slide with Mermaid sequence diagram and safety notes (permissions, sandboxing, timeouts)
- [x] 3.5 Add prompt assembly slide showing layered prompt structure with approximate token allocation

## 4. Message Lifecycle Slides

- [x] 4.1 Add "What Happens When You Press Enter" section divider slide (`layout: section`)
- [x] 4.2 Add end-to-end lifecycle trace slide with Mermaid sequence diagram (user input → prompt assembly → model → tool loop → render)
- [x] 4.3 Add concrete example slide tracing "Refactor the auth module to use JWT" through the lifecycle
- [x] 4.4 Add latency breakdown slide showing where time is spent (model inference, network, tool execution, rendering)

## 5. Verification

- [x] 5.1 Run `pnpm dev` and verify all new slides render correctly on dark theme
- [x] 5.2 Verify all Mermaid diagrams render without errors
- [x] 5.3 Verify no slides overflow the viewport and dense topics are properly split

## 6. Reorder: AI Agent Internals as Chapter 2

- [x] 6.1 Move the AI Agent Internals slide block from after Chapter 11 to right after Chapter 1 (Vibe Coding vs Agentic Coding)
- [x] 6.2 Renumber chapters: Ch 2 → 3, Ch 3 → 4, Ch 4 → 5, Ch 5 → 6, Ch 6 → 7, Ch 7 → 8, Ch 8 → 9, Ch 9 → 10, Ch 10 → 11, Ch 11 → 12
- [x] 6.3 Update "What We'll Cover Today" agenda slide to include AI Agent Internals as first item
- [x] 6.4 Run `pnpm run build` to verify no errors after reordering
