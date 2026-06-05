# Spec: Harness Architecture

## Purpose

Explain what a harness is — the orchestration layer that manages conversation state, assembles prompts, parses model outputs, executes tools, and drives the tool calling loop.

## Requirements

### Requirement: Harness definition slide explains the orchestration layer
The presentation SHALL include slides that define what a harness is and how it orchestrates the interaction between user, model, and tools.

#### Scenario: Harness section is introduced with a divider
- **WHEN** the presenter reaches the harness section
- **THEN** a `layout: section` slide displays the section title "How the Harness Works"

#### Scenario: Harness definition slide explains its role
- **WHEN** viewing the harness definition slide
- **THEN** the slide defines the harness as the orchestration layer that manages conversation state, assembles prompts, parses model outputs, executes tools, and feeds results back to the model

#### Scenario: Harness architecture diagram is displayed
- **WHEN** viewing the harness architecture slide
- **THEN** a Mermaid diagram shows the harness as the central coordinator connecting user input, system prompt, conversation history, model API, tool registry, and output rendering

### Requirement: Tool calling loop slide explains the agentic cycle
The presentation SHALL include a slide explaining the tool calling loop — how the harness handles model requests to execute tools and feeds results back.

#### Scenario: Tool calling loop is visualized
- **WHEN** viewing the tool calling loop slide
- **THEN** a Mermaid sequence diagram shows: model requests tool → harness validates and executes → harness appends result to conversation → model continues generating → repeat until model produces final text response

#### Scenario: Tool execution safety is covered
- **WHEN** viewing the tool calling slide
- **THEN** the slide mentions that the harness applies permission checks, sandboxing, and timeout limits before executing requested tools

### Requirement: Prompt assembly slide explains how the harness constructs prompts
The presentation SHALL include a slide explaining how the harness assembles the full prompt from system prompt, conversation history, tool definitions, and user message.

#### Scenario: Prompt structure is visualized
- **WHEN** viewing the prompt assembly slide
- **THEN** a diagram shows the layered prompt structure: system prompt → tool definitions → conversation history → latest user message, with approximate token allocation for each layer
