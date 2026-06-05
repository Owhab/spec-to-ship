## Why

The presentation currently lacks slides explaining the core internal mechanics of AI coding agents. Adding these slides will help the audience understand what actually happens under the hood when they interact with tools like OpenCode or Claude Code — covering the model, the harness, and the full message lifecycle from keystroke to response.

## What Changes

- Add new slides covering: AI agent architecture overview, what a model is and how it works, what a harness is and how it works, and the end-to-end message flow when a user sends a prompt
- Slides use diagrams, flow charts, and concise explanations appropriate for a technical audience
- Integrate new slides into `slides.md` as **Chapter 2**, right after the "Vibe Coding vs Agentic Coding" hook chapter, so the audience learns what agents ARE before learning how to design for them
- Renumber existing chapters 2-11 → 3-12 to accommodate the new chapter
- Update the "What We'll Cover Today" agenda slide to include AI Agent Internals

## Capabilities

### New Capabilities

- `ai-agent-overview`: High-level overview of what an AI coding agent is — models, harness, tools, system prompt, and how they fit together
- `model-internals`: What a model (LLM) is, how it processes prompts, tokenization, context windows, and how it generates responses
- `harness-architecture`: What a harness is (the orchestration layer), how it manages conversation state, tool calling loop, prompt assembly, and multi-turn interactions
- `message-lifecycle`: End-to-end trace of what happens when a user types a message and presses enter — from UI capture through prompt assembly, model inference, response parsing, and rendering

### Modified Capabilities

<!-- No existing capabilities are being modified. -->

## Impact

- Affected files: `slides.md` (new slides inserted as Ch 2, chapters 2-11 renumbered to 3-12, agenda slide updated)
- No API or dependency changes
- No API or dependency changes
