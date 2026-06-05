# Spec: Token Management

## Purpose

Educate the audience on token economics and practical strategies for minimizing token usage when working with AI coding agents, including cost breakdowns, reduction techniques, and context window discipline.

## Requirements

### Requirement: Token economics slide explains cost drivers
The presentation SHALL include a slide explaining what tokens cost — how input tokens, output tokens, and tool call results contribute to total cost, and how session length compounds token usage.

#### Scenario: Token cost breakdown is displayed
- **WHEN** viewing the token economics slide
- **THEN** a table or diagram shows the relative cost of system prompt tokens, conversation history tokens, tool results, and user messages

### Requirement: Token reduction strategies slide gives actionable techniques
The presentation SHALL include a slide with concrete strategies for minimizing token usage: concise AGENTS.md, selective file reading, conversation summarization, and scoped task definitions.

#### Scenario: Strategies are actionable
- **WHEN** viewing the token reduction slide
- **THEN** at least 4 concrete, immediately applicable techniques are listed with brief explanations

### Requirement: Context discipline slide explains when to reset
The presentation SHALL include a slide explaining context window discipline — when to start fresh sessions, when to summarize, and the trade-off between context completeness and token cost.

#### Scenario: Context discipline is visualized
- **WHEN** viewing the context discipline slide
- **THEN** a visual or table compares: full context (expensive, complete) vs summarized context (cheaper, partial) vs fresh session (cheapest, no history)
