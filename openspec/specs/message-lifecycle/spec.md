# Spec: Message Lifecycle

## Purpose

Trace the full end-to-end flow of what happens when a user types a message and presses enter — from UI capture through prompt assembly, model inference, tool execution, response parsing, and rendering.

## Requirements

### Requirement: Message lifecycle slide traces the full end-to-end flow
The presentation SHALL include slides that trace exactly what happens from the moment a user types a message and presses enter to the moment the response appears on screen.

#### Scenario: Message lifecycle section is introduced with a divider
- **WHEN** the presenter reaches the message lifecycle section
- **THEN** a `layout: section` slide displays the section title "What Happens When You Press Enter"

#### Scenario: Step-by-step trace is visualized
- **WHEN** viewing the message lifecycle slide
- **THEN** a Mermaid sequence diagram shows each step: user types message → UI captures input → harness receives message → harness assembles prompt (system + history + tools + message) → prompt sent to model API → model processes tokens → model generates response (text or tool call) → if tool call: harness executes tool, appends result, loops back to model → harness parses final response → UI renders output → user sees response

#### Scenario: Each step has a brief explanation
- **WHEN** viewing the lifecycle slide
- **THEN** each step in the diagram is accompanied by a short (one-line) explanation of what happens at that stage

### Requirement: Concrete example anchors the abstract flow
The presentation SHALL include a concrete example message ("Refactor the auth module to use JWT") to make the abstract lifecycle tangible.

#### Scenario: Concrete example is traced through the flow
- **WHEN** viewing the concrete example slide
- **THEN** the slide shows the same lifecycle diagram but annotated with concrete values: the prompt text shows the system prompt preamble, the tool calls show file read/edit tools, and the final response shows the refactored code

### Requirement: Latency breakdown slide explains where time is spent
The presentation SHALL include a slide breaking down where latency occurs in the message lifecycle.

#### Scenario: Latency breakdown is displayed
- **WHEN** viewing the latency breakdown slide
- **THEN** a horizontal bar chart or list shows approximate time distribution: model inference (dominant), network round-trip, tool execution, prompt assembly, and rendering
