# Spec: Model Internals

## Purpose

Explain what an LLM is and how it works — tokenization, context windows, autoregressive generation, and inference — at a level accessible to software engineers without deep ML knowledge.

## Requirements

### Requirement: Model definition slide explains what an LLM is
The presentation SHALL include slides that define what a model (LLM) is, how it processes input, and how it generates output — without requiring prior ML knowledge.

#### Scenario: Model section is introduced with a divider
- **WHEN** the presenter reaches the model internals section
- **THEN** a `layout: section` slide displays the section title "How Models Work"

#### Scenario: Model definition slide explains core concepts
- **WHEN** viewing the model definition slide
- **THEN** the slide explains: tokenization (text → tokens), context window (how much the model can "see"), and autoregressive generation (predicting one token at a time)

#### Scenario: Tokenization example is concrete
- **WHEN** viewing the tokenization explanation
- **THEN** a concrete example shows a short sentence broken into tokens with a visual diagram

#### Scenario: Context window slide explains capacity limits
- **WHEN** viewing the context window slide
- **THEN** the slide explains context window size, how it relates to conversation history, and the trade-off between context length and cost/latency

### Requirement: Inference slide explains how models generate responses
The presentation SHALL include a slide explaining the inference process — how a model takes a prompt and produces a response token by token.

#### Scenario: Inference flow is visualized
- **WHEN** viewing the inference slide
- **THEN** a Mermaid sequence diagram shows: prompt tokens in → transformer layers process → probability distribution over vocabulary → sample token → append to output → repeat until stop token
