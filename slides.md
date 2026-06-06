---
theme: seriph
colorSchema: dark
background: https://cover.sli.dev
title: "Spec to Ship: Agentic Software Engineering"
info: |
  Workshop on building production-ready software using Agentic Coding —
  from idea to deployment with Claude Code, OpenCode, and OpenSpec.
class: text-center
highlighter: shiki
drawings:
  persist: false
transition: slide-left
mdc: true
clicks: true
---

# Spec to Ship

## Agentic Software Engineering

**From Idea → Architecture → Production — Without the Chaos**

<div class="pt-12 text-gray-400">
  Workshop · Coder71 Limited
</div>

<!--
Welcome everyone! Introduce yourself. Set expectations: this is a workshop, not a lecture. Audience will participate in a live build later.
-->

<!--
Welcome everyone! Introduce yourself. Set expectations: this is a workshop, not a lecture.
-->

---
layout: center
---

# Who Is This Workshop For?

<div class="grid grid-cols-3 gap-6 mt-8 text-center text-sm">
  <div v-click class="border border-gray-700 rounded-lg p-4">
    <div class="text-2xl mb-2">🧱</div>
    <div class="font-semibold">Backend Developers</div>
    <div class="text-gray-400 mt-1">Laravel · Golang · NestJS</div>
  </div>
  <div v-click class="border border-gray-700 rounded-lg p-4">
    <div class="text-2xl mb-2">🎨</div>
    <div class="font-semibold">Frontend & Mobile</div>
    <div class="text-gray-400 mt-1">React · Next.js · Flutter · React Native</div>
  </div>
  <div v-click class="border border-gray-700 rounded-lg p-4">
    <div class="text-2xl mb-2">📐</div>
    <div class="font-semibold">Designers & PMs</div>
    <div class="text-gray-400 mt-1">Figma · System Design · Delivery</div>
  </div>
</div>

<div class="mt-8 text-gray-400">
  Whether you write every line or orchestrate AI to write them — this workflow changes how you ship.
</div>

<!--
Emphasize: this workflow works regardless of stack. The key is the PROCESS, not the specific tools. Ask the room: 'Raise your hand if you're backend, frontend, mobile, or PM/design.'
-->

<!--
Emphasize: this workflow works regardless of stack. Ask the room to raise hands by role.
-->

---
layout: center
---

# What We'll Cover Today

<div class="grid grid-cols-2 gap-4 mt-6 text-sm">
  <div>
    <div class="text-green-400 font-semibold mb-2">🧠 THINKING</div>
    <v-clicks>
    <ul class="space-y-1 text-gray-300">
      <li>How AI Agents Work (Model · Harness · Lifecycle)</li>
      <li>Vibe Coding vs Agentic Coding</li>
      <li>Basic Prompt Engineering</li>
      <li>System Design for Agent-First Projects</li>
      <li>PRD → Architecture → Tasks pipeline</li>
      <li>Spec-Driven Development with OpenSpec</li>
    </ul>
    </v-clicks>
  </div>
  <div>
    <div class="text-blue-400 font-semibold mb-2">🛠️ BUILDING</div>
    <v-clicks>
    <ul class="space-y-1 text-gray-300">
      <li>AGENTS.md · CLAUDE.md · Hooks · MCP</li>
      <li>Skill Usage for AI Agents</li>
      <li>Working with Legacy Projects</li>
      <li>Task generation & Context Management</li>
      <li>Efficient Token Management</li>
      <li>GitHub Projects + CLI for PM</li>
    </ul>
    </v-clicks>
  </div>
  <div>
    <div class="text-yellow-400 font-semibold mb-2">🚀 SHIPPING</div>
    <v-clicks>
    <ul class="space-y-1 text-gray-300">
      <li>Live Build — Audience Chosen App</li>
      <li>Anti-Patterns to Avoid</li>
      <li>Production Checklist</li>
    </ul>
    </v-clicks>
  </div>
  <div>
    <div class="text-red-400 font-semibold mb-2">🎯 OUTCOME</div>
    <v-clicks>
    <ul class="space-y-1 text-gray-300">
      <li>A repeatable workflow for every project</li>
      <li>Faster delivery without cutting corners</li>
      <li>Your team aligned on one process</li>
    </ul>
    </v-clicks>
  </div>
</div>

<!--
Walk through the agenda quickly. Point out the live build at the end — that's the payoff. Mention: 'We've added new sections on AI agent internals and skill usage for better agent output.'
-->

<!--
Walk through the agenda. Mention the live build at the end and new sections on Agent Internals and Skill Usage.
-->

---
layout: section
---

# Chapter 1

## Vibe Coding vs Agentic Coding

<!--
Transition to next section. Give the audience a moment to absorb the chapter title before moving to content.
-->

<!--
Transition. Give audience a moment to absorb the chapter title.
-->

---
layout: quote
---

<div v-click class="border border-gray-700 rounded-lg border-l-4 border-l-blue-400 bg-white/5 max-w-2xl mx-auto p-8">

<div class="text-6xl text-blue-400/20 mb-2">"</div>

<div class="text-2xl text-white font-semibold">
"The tool does not replace the craftsman. It multiplies him."
</div>

<div class="text-gray-400 text-lg mt-4">
Vibe coding hands the hammer to a toddler. Agentic coding hands it to a trained carpenter.
</div>

</div>

<!--
Let this quote land. The tool doesn't replace you — it multiplies your output. This is the core thesis of the entire workshop.
-->

<!--
Let this quote land. The tool doesn't replace you — it multiplies your output.
-->

---
layout: center
---

# What Is Vibe Coding?

<div class="mt-6 text-center">
  <div class="text-xl text-gray-300 italic">"Just describe what you want and accept whatever the AI produces."</div>
  <div class="text-sm text-gray-500 mt-1">— Andrej Karpathy, 2025</div>
</div>

<div class="grid grid-cols-2 gap-8 mt-10 text-sm">
  <div>
    <div class="text-green-400 font-semibold mb-3">✅ Where It Works</div>
    <v-clicks>
    <ul class="space-y-2 text-gray-300">
      <li>Personal side projects</li>
      <li>Prototypes and quick demos</li>
      <li>Solo weekend builds</li>
      <li>Exploring an unfamiliar domain</li>
      <li>CEO / non-developer use cases</li>
    </ul>
    </v-clicks>
  </div>
  <div>
    <div class="text-red-400 font-semibold mb-3">❌ Where It Breaks</div>
    <v-clicks>
    <ul class="space-y-2 text-gray-300">
      <li>Client projects with real requirements</li>
      <li>Team codebases (multiple contributors)</li>
      <li>Long-running products with iterations</li>
      <li>Systems that need to scale</li>
      <li>Legacy projects with existing logic</li>
    </ul>
    </v-clicks>
  </div>
</div>

<!--
Read the Karpathy quote. Ask: 'Who has done this? Just described what you want and accepted whatever the AI produced?' Most hands will go up.
-->

<!--
Read the Karpathy quote. Ask who's done this — most hands go up.
-->

---

# Vibe Coding vs Agentic Coding

<div class="mt-6 text-sm">

<v-clicks>

|                      | Vibe Coding           | Agentic Coding                |
| -------------------- | --------------------- | ----------------------------- |
| **Mindset**          | "AI, surprise me"     | "AI, execute my plan"         |
| **Input**            | Freeform prompt       | Spec, PRD, structured context |
| **Architecture**     | Emergent / accidental | Designed upfront              |
| **Context**          | Lost between sessions | Persistent via AGENTS.md      |
| **Task tracking**    | None                  | Broken into atomic tasks      |
| **Quality**          | Unpredictable         | Consistent and reviewable     |
| **Team use**         | Solo only             | Full team workflow            |
| **Legacy project**   | Dangerous             | Controlled and safe           |
| **Output ownership** | "It just works"       | You own every decision        |

</v-clicks>

</div>

<div class="mt-6 text-center text-yellow-400 font-semibold">
  Agentic Coding = You are the architect. The AI is the engineering team.
</div>

<!--
This chapter sets the stage. Most people in the room have tried vibe coding — it's relatable. The goal is to show them there's a better way.
-->

<!--
This chapter sets the stage. Most people have tried vibe coding — it's relatable.
-->

---
layout: center
---

# The Real Shift

<div class="grid grid-cols-3 gap-6 mt-8 text-center">
  <div v-click class="border border-red-800 rounded-lg p-6 bg-red-950/20">
    <div class="text-red-400 font-bold text-lg mb-3">Before</div>
    <div class="text-sm text-gray-300 space-y-2">
      <div>Write code line by line</div>
      <div>Context lives in your head</div>
      <div>AI as autocomplete</div>
      <div>Prompt → hope for the best</div>
    </div>
  </div>
  <div class="flex items-center justify-center text-3xl text-gray-500">→</div>
  <div v-click class="border border-green-800 rounded-lg p-6 bg-green-950/20">
    <div class="text-green-400 font-bold text-lg mb-3">After</div>
    <div class="text-sm text-gray-300 space-y-2">
      <div>Design systems and specs</div>
      <div>Context lives in files</div>
      <div>AI as execution engine</div>
      <div>Spec → predictable output</div>
    </div>
  </div>
</div>

<div class="mt-10 text-center text-gray-400 text-sm">
  Your value as an engineer moves from <span class="text-white font-semibold">typing code</span> to <span class="text-white font-semibold">designing systems that AI can execute reliably.</span>
</div>

<!--
The before/after graphic. Your value moves from typing code to designing systems. This is the career-level insight.
-->

<!--
Before/after. Your value moves from typing code to designing systems.
-->

---
layout: section
---

# Chapter 2

## AI Agent Internals

### Models · Harness · Message Lifecycle

<!--
Transition to next section. Give the audience a moment to absorb the chapter title before moving to content.
-->

<!--
Transition. Give audience a moment to absorb the chapter title.
-->

---
layout: quote
---

<div v-click class="border border-gray-700 rounded-lg border-l-4 border-l-blue-400 bg-white/5 max-w-2xl mx-auto p-8">

<div class="text-6xl text-blue-400/20 mb-2">"</div>

<div class="text-2xl text-white font-semibold">
"The LLM is the brain. The agent is the body."
</div>

<div class="text-gray-400 text-lg mt-4">
You state what you want in natural language. The LLM parses words into a structured goal.
</div>

</div>

<!--
This is the simplest model of an AI agent. The LLM thinks, the harness acts. Everything else is detail.
-->

<!--
The simplest model: LLM thinks, harness acts. Everything else is detail.
-->

---
layout: center
---

# Anatomy of an AI Coding Agent

```mermaid
graph TD
    User[User / Developer]
    Harness[Harness / Orchestrator]
    SP[System Prompt]
    Model[LLM Model]
    Tools[Tools / Functions]

    User -->|types prompts| Harness
    Harness -->|assembles prompt with| SP
    Harness -->|calls| Model
    Model -->|returns response| Harness
    Harness -->|executes| Tools
    Tools -->|results| Harness
    Harness -->|renders output| User
```

<!--
Walk through the Mermaid diagram: User → Harness → Model → Tools → back to User. Point out: the harness is the central coordinator, not the model.
-->

<!--
Walk the diagram: User → Harness → Model → Tools.
-->

---
layout: center
---

# Agent Components

<div class="grid grid-cols-2 gap-6 mt-6 text-sm">
  <div v-click class="border border-gray-700 rounded-lg p-4">
    <div class="text-green-400 font-semibold mb-1">Model</div>
    <div class="text-gray-400">The LLM brain — processes prompts, generates text and tool calls <strong>token by token</strong></div>
  </div>
  <div v-click class="border border-gray-700 rounded-lg p-4">
    <div class="text-blue-400 font-semibold mb-1">Harness</div>
    <div class="text-gray-400">The orchestration layer — manages state, assembles prompts, routes tool calls</div>
  </div>
  <div v-click class="border border-gray-700 rounded-lg p-4">
    <div class="text-yellow-400 font-semibold mb-1">System Prompt</div>
    <div class="text-gray-400">The agent's "constitution" — defines role, behavior rules, tool capabilities, output format</div>
  </div>
  <div v-click class="border border-gray-700 rounded-lg p-4">
    <div class="text-purple-400 font-semibold mb-1">Tools</div>
    <div class="text-gray-400">The agent's hands — file I/O, bash execution, web search, git operations</div>
  </div>
</div>

<div class="mt-6 text-center text-gray-400 text-sm">
  OpenCode and Claude Code are <strong class="text-white">harnesses</strong>. The model is the engine. The tools are the hands.
</div>

<!--
Four components, four colors. Model (green, brain), Harness (blue, coordinator), System Prompt (yellow, constitution), Tools (purple, hands). OpenCode and Claude Code are harnesses.
-->

<!--
Four components, four colors. OpenCode and Claude Code are harnesses.
-->

---
layout: section
---

# How Models Work

<!--
This section demystifies the LLM. Keep it accessible — no ML background needed. The key concept: the model is a prediction engine, one token at a time.
-->

<!--
Demystify the LLM. Model = prediction engine, one token at a time.
-->

---
layout: center
---

# What Is a Model?

<div class="text-sm mt-4 text-gray-300 mb-4">
  A Large Language Model (LLM) is a <span class="text-green-400 font-semibold">prediction engine</span>:<br/>
  <em>"Given everything I've seen so far, what token comes next?"</em>
</div>

<div class="grid grid-cols-3 gap-4 mt-6 text-sm">
  <div v-click class="border border-gray-700 rounded-lg p-4">
    <div class="text-green-400 font-semibold mb-2">Tokenization</div>
    <div class="text-gray-400">Text is split into tokens — word pieces or subwords. The model only sees numbers, not text.</div>
  </div>
  <div v-click class="border border-gray-700 rounded-lg p-4">
    <div class="text-blue-400 font-semibold mb-2">Context Window</div>
    <div class="text-gray-400">The model's "working memory" — how many tokens it can process at once. Typically 128K-1M tokens.</div>
  </div>
  <div v-click class="border border-gray-700 rounded-lg p-4">
    <div class="text-yellow-400 font-semibold mb-2">Autoregressive</div>
    <div class="text-gray-400">Predicts one token at a time. Each new token is fed back as input for the next prediction.</div>
  </div>
</div>

<!--
The model in one sentence: a prediction engine. 'Given everything I've seen, what token comes next?' Tokenization, context window, autoregressive — three pillars.
-->

<!--
Prediction engine: 'what token comes next?' Three pillars.
-->

---
layout: center
---

# Tokenization: Text → Tokens

<div class="mt-6">

```text
Input:  "What is the capital of France?"
Tokens: ["What", " is", " the", " capital", " of", " France", "?"]
       → 7 tokens

Input:  "Refactor the auth module to use JWT"
Tokens: ["Ref", "actor", " the", " auth", " module", " to", " use", " J", "WT"]
       → 9 tokens
```

</div>

<div v-click class="mt-6 text-sm text-gray-400">
  <span class="text-yellow-400 font-semibold">Why this matters:</span> Every word you type costs tokens. Long conversations = more tokens = higher cost and slower responses.<br/>
  System prompts, tool definitions, and conversation history all consume the context window.
</div>

<!--
Show the concrete example. 'What is the capital of France?' = 7 tokens. 'Refactor the auth module to use JWT' = 9 tokens. Tokens ≠ words. This matters for cost and context.
-->

<!--
7 tokens vs 9 tokens. Tokens ≠ words. Matters for cost.
-->

---
layout: center
---

# Context Window: The Model's Memory

<div class="mt-6">

<v-clicks>

| Model           | Context Window | Approx. Pages |
| --------------- | -------------- | ------------- |
| GPT-4o          | 128K tokens    | ~260 pages    |
| Claude 4 Sonnet | 200K tokens    | ~400 pages    |
| Gemini 2.5 Pro  | 1M tokens      | ~2,000 pages  |

</v-clicks>

</div>

<div class="mt-6 text-sm text-gray-400">
  <div class="text-yellow-400 font-semibold mb-2">Trade-offs</div>
  <v-clicks>
  <ul class="space-y-1">
    <li>More context = slower response + higher cost</li>
    <li>The model's attention dilutes across very long contexts</li>
    <li>The harness manages this: AGENTS.md files, conversation summarization, smart truncation</li>
  </ul>
  </v-clicks>
</div>

<!--
Compare model context windows. GPT-4o 128K, Claude 200K, Gemini 1M. Trade-off: more context = slower + more expensive. The harness manages this via AGENTS.md and summarization.
-->

<!--
Compare windows. Trade-off: more = slower + expensive.
-->

---
layout: center
---

# Inference: How a Model Generates

```mermaid
sequenceDiagram
    participant Input as Input Tokens
    participant TF as Transformer Layers
    participant Vocab as Probability Distribution
    participant Output as Output Stream

    Input->>TF: Token sequence + all prior context
    TF->>TF: Layer 1 → Layer 2 → ... → Layer N
    TF->>Vocab: Logits (scores) over entire vocabulary
    Vocab->>Output: Sample next token (temperature-controlled)
    Output->>Input: Append token to sequence
    Note over Input,Output: Repeat until <stop> token or max tokens reached
```

<div v-click class="mt-4 text-center text-sm text-gray-400">
  This loop runs <strong>hundreds to thousands of times</strong> per response — that's why inference dominates latency.
</div>

<!--
The inference loop: tokens in → transformer layers → probability distribution → sample next token → repeat. This runs hundreds/thousands of times per response. That's why inference dominates latency.
-->

<!--
Loop runs 100s-1000s of times. That's why inference dominates.
-->

---
layout: section
---

# How the Harness Works

<!--
The harness is the secret sauce. It's what turns a raw LLM into an AI coding agent. State management, prompt assembly, tool execution — this is where the magic happens.
-->

<!--
The secret sauce. Turns raw LLM into AI coding agent.
-->

---
layout: center
---

# What Is a Harness?

<div class="text-sm mt-4 text-gray-300">
  The harness is the <span class="text-blue-400 font-semibold">orchestration layer</span> between you and the model:
</div>

<div class="grid grid-cols-2 gap-4 mt-6 text-sm">
  <div v-click class="border border-gray-700 rounded-lg p-4">
    <div class="text-blue-400 font-semibold mb-2">Manages State</div>
    <div class="text-gray-400">Tracks conversation history, tool results, and context across turns</div>
  </div>
  <div v-click class="border border-gray-700 rounded-lg p-4">
    <div class="text-blue-400 font-semibold mb-2">Assembles Prompts</div>
    <div class="text-gray-400">Combines system prompt + tool defs + history + user message</div>
  </div>
  <div v-click class="border border-gray-700 rounded-lg p-4">
    <div class="text-blue-400 font-semibold mb-2">Parses Output</div>
    <div class="text-gray-400">Extracts tool calls, function arguments, and streaming text from model responses</div>
  </div>
  <div v-click class="border border-gray-700 rounded-lg p-4">
    <div class="text-blue-400 font-semibold mb-2">Executes Tools</div>
    <div class="text-gray-400">Validates permissions, runs bash/fs ops, feeds results back to the model</div>
  </div>
</div>

<div class="mt-6 text-center text-gray-400 text-sm">
  OpenCode and Claude Code are <strong class="text-white">different harness implementations</strong> with the same core pattern.
</div>

<!--
Harness responsibilities: manages state, assembles prompts, parses output, executes tools. OpenCode and Claude Code are different harness implementations — same pattern.
-->

<!--
Harness responsibilities: state, prompts, parsing, tools.
-->

---
layout: center
---

# Harness Architecture

```mermaid
graph TB
    User[User]
    UI[CLI / Terminal UI]
    H[Harness Core]
    SP[System Prompt]
    CH[Conversation History]
    TR[Tool Registry]
    MA[Model API Client]
    Model[LLM Model]
    Bash[Bash Executor]
    FS[File System]
    Web[Web / Search]

    User --> UI
    UI --> H
    H --> SP
    H --> CH
    H --> MA
    MA --> Model
    Model --> MA
    MA --> H
    H --> TR
    TR --> Bash
    TR --> FS
    TR --> Web
    H --> UI
    UI --> User
```

<!--
Walk the Mermaid diagram. Harness sits between User and Model. It connects to System Prompt, Conversation History, Tool Registry, and Model API Client.
-->

<!--
Walk the diagram. Harness = central coordinator.
-->

---
layout: center
---

# The Tool Calling Loop

```mermaid
sequenceDiagram
    participant M as Model
    participant H as Harness
    participant T as Tool

    M->>H: "I need to run: ls src/modules/"
    H->>H: Validate permission · sandbox · timeout
    H->>T: Execute ls src/modules/
    T-->>H: auth/  orders/  payments/
    H->>M: Append tool result to conversation
    M->>H: "Now read the auth module files"
    H->>T: Execute read auth/*.ts
    T-->>H: File contents
    H->>M: Append file contents
    M->>H: "The auth module uses session tokens. I'll refactor..."
    H->>H: Render final text response
```

<div class="mt-4 text-sm text-gray-400 grid grid-cols-3 gap-4">
  <div v-click class="border border-yellow-800 rounded p-2 bg-yellow-950/20"><span class="text-yellow-400 font-semibold">Permission Check</span></div>
  <div v-click class="border border-yellow-800 rounded p-2 bg-yellow-950/20"><span class="text-yellow-400 font-semibold">Sandboxing</span></div>
  <div v-click class="border border-yellow-800 rounded p-2 bg-yellow-950/20"><span class="text-yellow-400 font-semibold">Timeouts</span></div>
</div>

<!--
The agentic cycle: model requests tool → harness validates → executes → appends result → model continues. The safety layer: permission check, sandboxing, timeouts.
-->

<!--
Agentic cycle + safety layer: permission, sandbox, timeout.
-->

---
layout: center
---

# Prompt Assembly: What the Model Actually Sees

<div class="mt-6">

```
┌──────────────────────────────────────┐
│ System Prompt        (~8K tokens)    │  Role, rules, AGENTS.md, MCP config
├──────────────────────────────────────┤
│ Tool Definitions     (~2K tokens)    │  Function schemas (read, write, bash...)
├──────────────────────────────────────┤
│ Conversation History (~15K tokens)   │  Prior turns, tool calls, tool results
├──────────────────────────────────────┤
│ User Message         (~500 tokens)   │  The prompt you just typed
└──────────────────────────────────────┘
              ↓
      Model Input (~25.5K tokens)
```

</div>

<div v-click class="mt-6 text-sm text-gray-400">
  The harness assembles this <strong class="text-white">layered prompt</strong> for every single turn.<br/>
  Your one-line question is just the tip of the iceberg.
</div>

<!--
The iceberg metaphor. Your one-line prompt is 500 tokens. The system prompt is 8K. Tool definitions 2K. History 15K. Total: ~25K tokens. The harness assembles this every turn.
-->

<!--
Iceberg metaphor. Your prompt is just the tip.
-->

---
layout: section
---

# What Happens When You Press Enter

<!--
The grand finale of Ch 2. Trace the full lifecycle. This concrete trace makes everything abstract become real. The audience should leave understanding exactly what happens.
-->

<!--
Grand finale of Ch 2. Full lifecycle trace.
-->

---
layout: center
---

# Message Lifecycle: End to End

```mermaid
sequenceDiagram
    participant U as User
    participant UI as CLI / UI
    participant H as Harness
    participant M as Model API
    participant T as Tools

    U->>UI: Types "fix the login bug"
    UI->>H: Captures & sends message
    H->>H: Step 1: Assemble full prompt
    H->>M: Step 2: POST /v1/messages
    M->>M: Step 3: Process tokens
    alt Model requests tool
        M->>H: Tool call: read_file auth.ts
        H->>T: Step 4: Execute (post-permission)
        T-->>H: File contents
        H->>M: Append result, loop continues
    end
    M-->>H: Step 5: Final text + code
    H->>UI: Parse & format output
    UI->>U: Step 6: Render response
```

<!--
Walk through the 6 steps slowly. Each step has a number. Point to the Mermaid diagram: User → UI → Harness → Model → Tools → back. This is the complete trace.
-->

<!--
6 steps. Walk slowly through each one.
-->

---
layout: center
---

# Concrete Example: "Refactor auth to use JWT"

```mermaid
sequenceDiagram
    participant U as User
    participant H as Harness (OpenCode)
    participant M as Model (DeepSeek-v4)
    participant T as Tools

    U->>H: "Refactor the auth module to use JWT"
    H->>H: Assemble: system prompt + AGENTS.md + tools + history + message
    H->>M: POST ~25K tokens
    M->>H: Tool: read_file on app/Modules/Auth/*
    H->>T: Read 3 auth files
    T-->>H: [AuthController.php, AuthService.php, AuthMiddleware.php]
    H->>M: Append file contents (model continues)
    M->>H: Tool: write_file AuthService.php (JWT implementation)
    H->>T: Write new service file
    M->>H: Tool: write_file AuthController.php (updated)
    H->>T: Write refactored controller
    M->>H: "Done. Auth module now uses JWT with refresh token rotation."
    H->>U: Display summary + file diffs
```

<!--
Make it real. 'Refactor auth to use JWT' — show the actual tool calls, file reads, file writes. The model reads 3 files, writes 2, produces a summary. This is what happens EVERY time.
-->

<!--
Make it real. 'Refactor auth to JWT' — actual tool calls.
-->

---
layout: center
---

# Where Does the Time Go?

<div class="mt-6 max-w-lg mx-auto text-sm">

<v-clicks>

| Stage               | Time         | %        |
| ------------------- | ------------ | -------- |
| Prompt Assembly     | ~50ms        | < 1%     |
| Network Round Trip  | ~200ms       | 3%       |
| **Model Inference** | **~4,000ms** | **65%**  |
| Tool Execution      | ~1,500ms     | 25%      |
| Response Parsing    | ~50ms        | < 1%     |
| UI Rendering        | ~300ms       | 5%       |
| **Total**           | **~6,100ms** | **100%** |

</v-clicks>

</div>

<div v-click class="mt-6 text-sm text-gray-400 text-center">
  <span class="text-blue-400 font-semibold">Key insight:</span> Most time is spent waiting for the model to generate tokens — not in tools or network.<br/>
  <span class="text-green-400">Streaming masks this:</span> you see tokens appear gradually instead of waiting for the full response.
</div>

<!--
The latency breakdown. Model inference = 65% (4 seconds). Streaming masks this — tokens appear gradually. Key insight: the model is the bottleneck, not tools or network.
-->

<!--
65% model inference. Streaming masks the wait.
-->

---
layout: section
---

# Chapter 3

## Basic Prompt Engineering

### Tips & Tricks for Any AI Model

<!--
Transition to the prompt engineering chapter. Set the tone: this isn't theoretical — these are practical techniques they can use immediately with any AI tool — Claude, ChatGPT, Gemini, Copilot, whatever they use.
-->

<!--
Practical techniques for any AI model. Not theoretical.
-->

---
layout: quote
---

<div v-click class="border border-gray-700 rounded-lg border-l-4 border-l-teal-400 bg-white/5 max-w-2xl mx-auto p-8">

<div class="text-6xl text-teal-400/20 mb-2">"</div>

<div class="text-2xl text-white font-semibold">
"The quality of your output is bounded by the quality of your input."
</div>

<div class="text-gray-400 text-lg mt-4">
A well-crafted prompt isn't a luxury. It's the difference between getting exactly what you need and spending 10 extra turns clarifying.
</div>

</div>

<!--
Let this land. The single most important principle: garbage in, garbage out. Prompt engineering is not about tricks — it's about clarity, structure, and context.
-->

<!--
Garbage in, garbage out. Prompt engineering = clarity + structure + context.
-->

---
layout: center
---

# Structured Prompting Patterns

<div class="grid grid-cols-2 gap-4 mt-6 text-sm">

<div v-click class="border border-gray-700 rounded-lg p-4">
  <div class="text-teal-400 font-semibold mb-2">1. Role Assignment</div>
  <div class="text-gray-400 text-xs mb-1">Before</div>
  <div class="bg-gray-800 rounded p-2 text-xs text-red-300">"Write a REST API endpoint"</div>
  <div class="text-gray-400 text-xs mt-3 mb-1">After</div>
  <div class="bg-gray-800 rounded p-2 text-xs text-green-300">"You are a senior backend engineer. Write a REST API endpoint for user registration with input validation and error handling."</div>
</div>

<div v-click class="border border-gray-700 rounded-lg p-4">
  <div class="text-teal-400 font-semibold mb-2">2. Output Format Constraints</div>
  <div class="text-gray-400 text-xs mb-1">Before</div>
  <div class="bg-gray-800 rounded p-2 text-xs text-red-300">"Explain dependency injection"</div>
  <div class="text-gray-400 text-xs mt-3 mb-1">After</div>
  <div class="bg-gray-800 rounded p-2 text-xs text-green-300">"Explain dependency injection. Return: 1) Definition (1 sentence), 2) 3 benefits (bullet list), 3) Code example in TypeScript."</div>
</div>

<div v-click class="border border-gray-700 rounded-lg p-4">
  <div class="text-teal-400 font-semibold mb-2">3. Chain-of-Thought</div>
  <div class="text-gray-400 text-xs mb-1">Before</div>
  <div class="bg-gray-800 rounded p-2 text-xs text-red-300">"Fix this bug"</div>
  <div class="text-gray-400 text-xs mt-3 mb-1">After</div>
  <div class="bg-gray-800 rounded p-2 text-xs text-green-300">"Fix this bug. First, identify the root cause. Then explain your reasoning. Finally, provide the fix with a diff."</div>
</div>

<div v-click class="border border-gray-700 rounded-lg p-4">
  <div class="text-teal-400 font-semibold mb-2">4. Few-Shot Examples</div>
  <div class="text-gray-400 text-xs mb-1">Before</div>
  <div class="bg-gray-800 rounded p-2 text-xs text-red-300">"Write a commit message"</div>
  <div class="text-gray-400 text-xs mt-3 mb-1">After</div>
  <div class="bg-gray-800 rounded p-2 text-xs text-green-300">"Write a commit message. Follow this format: 'feat: add payment gateway\\nfeat: implement Stripe webhook handler'"</div>
</div>

</div>

<div class="mt-4 text-center text-gray-400 text-xs">
  Each pattern adds structure, reduces ambiguity, and raises output quality — regardless of the model.
</div>

<!--
Walk through each pattern quickly. Role assignment is the highest-leverage technique — it sets the expertise level and domain context. Output format constraints prevent rambling. Chain-of-thought forces reasoning. Few-shot shows the exact style.
-->

---
layout: center
---

# Context Grounding

<div class="grid grid-cols-2 gap-4 mt-6 text-sm">

<div v-click class="border border-red-900/50 rounded-lg p-4 bg-red-500/5">
  <div class="text-red-400 font-semibold mb-2">Poor Context</div>
  <div class="bg-gray-800 rounded p-2 text-xs text-gray-300">"Add error handling to the auth module."</div>
  <div class="text-gray-500 text-xs mt-3">
    The model guesses: what language? What auth module? What errors? What's the current code?
  </div>
</div>

<div v-click class="border border-green-900/50 rounded-lg p-4 bg-green-500/5">
  <div class="text-green-400 font-semibold mb-2">Rich Context</div>
  <div class="bg-gray-800 rounded p-2 text-xs text-gray-300">"Add error handling to the auth module in `src/auth/login.ts`. Handle: 1) Network timeout, 2) Invalid token, 3) Rate limiting (HTTP 429). Use existing ErrorHandler from `utils/errors.ts`."</div>
  <div class="text-gray-500 text-xs mt-3">
    The model knows exactly: file location, error categories, existing utilities.
  </div>
</div>

</div>

<div class="mt-6 text-center text-gray-400 text-sm">
  <span class="text-teal-400 font-semibold">Later in this workshop:</span> AGENTS.md and CLAUDE.md are persistent prompt engineering — they pre-load context so you don't repeat yourself.
</div>

<!--
The red vs green comparison makes it concrete. Point out: the "After" prompt is longer but the total conversation is shorter because you avoid clarification loops. AGENTS.md is context grounding at project scale — we'll cover that in Chapter 6.
-->

---
layout: center
---

# The Iteration Loop

<div class="mt-6">

```mermaid
graph LR
    A[Write Prompt] --> B[Evaluate Output]
    B --> C{Good Enough?}
    C -->|No| D[Refine Prompt]
    D --> A
    C -->|Yes| E[Use It]
```

</div>

<div class="grid grid-cols-3 gap-3 mt-6 text-xs">

<div v-click class="border border-gray-700 rounded-lg p-3">
  <div class="text-gray-400 font-semibold mb-1">Attempt 1</div>
  <div class="bg-gray-800 rounded p-2 text-gray-300">"Optimize this React component."</div>
  <div class="text-red-400 mt-2">Result: Generic advice, no code changes.</div>
</div>

<div v-click class="border border-yellow-700/50 rounded-lg p-3">
  <div class="text-yellow-400 font-semibold mb-1">Attempt 2</div>
  <div class="bg-gray-800 rounded p-2 text-gray-300">"Optimize `UserTable.tsx`. Focus on: rendering performance. Use React.memo and useMemo."</div>
  <div class="text-yellow-400 mt-2">Result: Better, but missed virtualization.</div>
</div>

<div v-click class="border border-green-700/50 rounded-lg p-3">
  <div class="text-green-400 font-semibold mb-1">Attempt 3</div>
  <div class="bg-gray-800 rounded p-2 text-gray-300">"Optimize `UserTable.tsx` (1000+ rows). Focus on: render perf + virtual scrolling. Use react-window. Show me before/after with benchmarks."</div>
  <div class="text-green-400 mt-2">Result: Production-ready optimization.</div>
</div>

</div>

<div class="mt-4 text-center text-gray-400 text-xs">
  The first prompt is rarely the best prompt. Each iteration adds specificity.
</div>

<!--
Walk through the three attempts. Point out: attempt 1 costs less up front but needs 2 more turns. Attempt 3 gets it in one. The loop isn't a failure — it's the process. Teach the audience: budget for 2-3 iterations on complex tasks.
-->

---
layout: center
---

# Common Prompt Anti-Patterns

<div class="grid grid-cols-2 gap-4 mt-6 text-sm">

<div v-click class="border border-gray-700 rounded-lg p-4">
  <div class="text-red-400 font-semibold mb-2">Vague Instructions</div>
  <div class="bg-gray-800 rounded p-2 text-xs text-red-300 mb-2">"Make it better."</div>
  <div class="text-gray-400 text-xs mb-1">Fix</div>
  <div class="bg-gray-800 rounded p-2 text-xs text-green-300">"Improve readability: extract magic numbers, add early returns, reduce nesting to max 3 levels."</div>
</div>

<div v-click class="border border-gray-700 rounded-lg p-4">
  <div class="text-red-400 font-semibold mb-2">Conflicting Constraints</div>
  <div class="bg-gray-800 rounded p-2 text-xs text-red-300 mb-2">"Make it ultra-secure AND simple enough for a junior dev."</div>
  <div class="text-gray-400 text-xs mb-1">Fix</div>
  <div class="bg-gray-800 rounded p-2 text-xs text-green-300">"Prioritize security (OAuth 2.0 + rate limiting). Document the auth flow clearly for onboarding."</div>
</div>

<div v-click class="border border-gray-700 rounded-lg p-4">
  <div class="text-red-400 font-semibold mb-2">Overloaded Single Prompt</div>
  <div class="bg-gray-800 rounded p-2 text-xs text-red-300 mb-2">"Build the entire auth system: login, register, reset password, 2FA, SSO, and email verification."</div>
  <div class="text-gray-400 text-xs mb-1">Fix</div>
  <div class="bg-gray-800 rounded p-2 text-xs text-green-300">Break into tasks. Start: "Implement login with JWT. Then we'll tackle registration next."</div>
</div>

<div v-click class="border border-gray-700 rounded-lg p-4">
  <div class="text-red-400 font-semibold mb-2">No Output Boundary</div>
  <div class="bg-gray-800 rounded p-2 text-xs text-red-300 mb-2">"Write documentation."</div>
  <div class="text-gray-400 text-xs mb-1">Fix</div>
  <div class="bg-gray-800 rounded p-2 text-xs text-green-300">"Write API docs for the /users endpoint. Include: request/response schema, auth header, 3 example calls. Keep under 200 lines."</div>
</div>

</div>

<!--
Each anti-pattern has a clear fix. Emphasize: the fix is always MORE specificity, not less. Brevity is not a virtue in prompt engineering. The model can't read your mind — it interprets your words literally.
-->

---
layout: center
---

# Prompt Engineering: Key Takeaways

<div class="mt-6 space-y-4 text-sm">

<div class="border border-gray-700 rounded-lg p-4">
  <div class="text-teal-400 font-semibold mb-1">1. Be Specific, Not Brief</div>
  <div class="text-gray-400 text-xs">Vague prompts create vague results. Every extra detail saves a clarification turn. The model thrives on constraints.</div>
</div>

<div class="border border-gray-700 rounded-lg p-4">
  <div class="text-teal-400 font-semibold mb-1">2. Give the Model a Role</div>
  <div class="text-gray-400 text-xs">"You are a senior X" is the highest-leverage 5 words you can write. It sets expertise level, tone, and domain context.</div>
</div>

<div class="border border-gray-700 rounded-lg p-4">
  <div class="text-teal-400 font-semibold mb-1">3. Context Is Your Superpower</div>
  <div class="text-gray-400 text-xs">Point the model at specific files, suggest utilities to use, describe the codebase. AGENTS.md makes this persistent.</div>
</div>

<div class="border border-gray-700 rounded-lg p-4">
  <div class="text-teal-400 font-semibold mb-1">4. Iterate — The First Prompt Is a Draft</div>
  <div class="text-gray-400 text-xs">Write, evaluate, refine, repeat. Budget 2-3 iterations for complex tasks. Quality improves with each refinement.</div>
</div>

<div class="border border-gray-700 rounded-lg p-4">
  <div class="text-teal-400 font-semibold mb-1">5. Every Model Responds to the Same Principles</div>
  <div class="text-gray-400 text-xs">Claude, GPT, Gemini, Copilot — structured prompts, role assignment, and context grounding work universally. You're not learning a tool, you're learning a skill.</div>
</div>

</div>

<!--
Summarize the chapter. Each takeaway is a principle they can apply immediately. End with: "You're not learning a tool, you're learning a skill." This is the key shift — prompt engineering transfers across every model and platform.
-->

---
layout: section
---

# Chapter 4

## Designing Systems for Agent-First Projects

<!--
Transition to next section. Give the audience a moment to absorb the chapter title before moving to content.
-->

<!--
Transition. Give audience a moment to absorb the chapter title.
-->

---
layout: quote
---

<div v-click class="border border-gray-700 rounded-lg border-l-4 border-l-blue-400 bg-white/5 max-w-2xl mx-auto p-8">

<div class="text-6xl text-blue-400/20 mb-2">"</div>

<div class="text-2xl text-white font-semibold">
"A blueprint is cheaper than a rebuild."
</div>

<div class="text-gray-400 text-lg mt-4">
Define your modules, boundaries, and contracts before the AI writes a single line. The spec is your blueprint.
</div>

</div>

<!--
Architecture before code. Always. The cost of a rebuild is 10x the cost of upfront design.
-->

<!--
Architecture before code. Always. Rebuild costs 10x upfront design.
-->

---

# Starting a New Project: The Right Questions

<div class="grid grid-cols-2 gap-8 mt-6 text-sm">
  <div>
    <div class="text-blue-400 font-semibold mb-3">📋 Before You Write a Single Prompt</div>
    <v-clicks>
    <ul class="space-y-2 text-gray-300">
      <li>What problem does this product solve?</li>
      <li>Who are the users and what are their flows?</li>
      <li>What are the bounded domains / modules?</li>
      <li>What are the integration points (APIs, payments, auth)?</li>
      <li>What are the non-functional requirements? (scale, latency, security)</li>
      <li>What is the deployment environment?</li>
      <li>What does "done" look like for v1?</li>
    </ul>
    </v-clicks>
  </div>
  <div>
    <div class="text-yellow-400 font-semibold mb-3">⚠️ Common Mistakes</div>
    <v-clicks>
    <ul class="space-y-2 text-gray-300">
      <li>Starting to code before defining modules</li>
      <li>No database schema before first model</li>
      <li>Skipping auth design until "later"</li>
      <li>Ignoring multi-tenancy until it's too late</li>
      <li>No error handling strategy upfront</li>
      <li>Undefined API contract between frontend/backend</li>
    </ul>
    </v-clicks>
  </div>
</div>

<!--
These questions prevent chaos. Before ANY prompt, answer these. The answers become your AGENTS.md.
-->

<!--
These questions prevent chaos. Answers become AGENTS.md.
-->

---

# Scalable System Design Checklist

<div class="grid grid-cols-3 gap-4 mt-6 text-sm">
  <div v-click class="border border-gray-700 rounded-lg p-4">
    <div class="text-purple-400 font-semibold mb-2">🗄️ Data Layer</div>
    <v-clicks>
    <ul class="space-y-1 text-gray-300">
      <li>Schema designed before code</li>
      <li>Migrations-only approach</li>
      <li>Indexing strategy defined</li>
      <li>Soft deletes considered</li>
      <li>Multi-tenant boundaries set</li>
    </ul>
    </v-clicks>
  </div>
  <div v-click class="border border-gray-700 rounded-lg p-4">
    <div class="text-blue-400 font-semibold mb-2">🔌 API & Services</div>
    <v-clicks>
    <ul class="space-y-1 text-gray-300">
      <li>RESTful conventions agreed on</li>
      <li>Auth strategy (JWT / session)</li>
      <li>Rate limiting planned</li>
      <li>Versioning considered</li>
      <li>Error response contract defined</li>
    </ul>
    </v-clicks>
  </div>
  <div v-click class="border border-gray-700 rounded-lg p-4">
    <div class="text-green-400 font-semibold mb-2">🏗️ Architecture</div>
    <v-clicks>
    <ul class="space-y-1 text-gray-300">
      <li>Monorepo vs polyrepo</li>
      <li>Module boundaries clear</li>
      <li>Deployment strategy</li>
      <li>Logging & observability</li>
      <li>CI/CD plan</li>
    </ul>
    </v-clicks>
  </div>
</div>

<div class="mt-6 text-center text-gray-400 text-sm">
  These decisions become your <span class="text-white font-semibold">AGENTS.md</span> — the ground truth your AI always reads before writing a line.
</div>

<!--
Three pillars: data layer, API layer, architecture. These decisions are encoded in AGENTS.md so the agent never has to guess.
-->

<!--
Three pillars: data, API, architecture. Encoded in AGENTS.md.
-->

---
layout: center
---

# Backend Tech Stack Checklist

<div class="grid grid-cols-2 gap-4 mt-6 text-sm">
  <div v-click class="border border-gray-700 rounded-lg p-4">
    <div class="text-blue-400 font-semibold mb-2">Language & Runtime</div>
    <ul class="space-y-1 text-gray-300">
      <li v-click>Language chosen (Go, Node, Python, etc.)</li>
      <li v-click>Runtime version pinned</li>
      <li v-click>Package manager locked</li>
    </ul>
  </div>
  <div v-click class="border border-gray-700 rounded-lg p-4">
    <div class="text-purple-400 font-semibold mb-2">Database & ORM</div>
    <ul class="space-y-1 text-gray-300">
      <li v-click>SQL vs NoSQL decision documented</li>
      <li v-click>ORM/library selected (Prisma, GORM, etc.)</li>
      <li v-click>Migration tooling in place</li>
      <li v-click>Connection pooling configured</li>
    </ul>
  </div>
  <div v-click class="border border-gray-700 rounded-lg p-4">
    <div class="text-teal-400 font-semibold mb-2">API & Auth</div>
    <ul class="space-y-1 text-gray-300">
      <li v-click>API framework chosen (Express, FastAPI, etc.)</li>
      <li v-click>Auth strategy defined (JWT, OAuth2, sessions)</li>
      <li v-click>Rate limiting configured</li>
      <li v-click>Input validation & error handling contract</li>
    </ul>
  </div>
  <div v-click class="border border-gray-700 rounded-lg p-4">
    <div class="text-amber-400 font-semibold mb-2">Observability & Infrastructure</div>
    <ul class="space-y-1 text-gray-300">
      <li v-click>Structured logging (JSON, request IDs)</li>
      <li v-click>Metrics & monitoring (Prometheus, Datadog)</li>
      <li v-click>Background jobs / queue system</li>
      <li v-click>CI/CD pipeline defined</li>
    </ul>
  </div>
</div>

<div class="mt-6 text-center text-gray-400 text-sm">
  Document these decisions in <span class="text-white font-semibold">AGENTS.md</span> — your agent reads this before every task.
</div>

<!--
Backend stack decisions are the foundation. Every agent task starts from AGENTS.md — if these decisions aren't documented, the agent guesses. And guesswork creates technical debt.
-->

---
layout: center
---

# Frontend Tech Stack Checklist

<div class="grid grid-cols-2 gap-4 mt-6 text-sm">
  <div v-click class="border border-gray-700 rounded-lg p-4">
    <div class="text-teal-400 font-semibold mb-2">Core Framework</div>
    <ul class="space-y-1 text-gray-300">
      <li v-click>Framework chosen (React, Vue, Svelte, etc.)</li>
      <li v-click>TypeScript vs JavaScript decided</li>
      <li v-click>Meta-framework (Next.js, Nuxt, Remix)</li>
      <li v-click>Routing strategy defined</li>
    </ul>
  </div>
  <div v-click class="border border-gray-700 rounded-lg p-4">
    <div class="text-green-400 font-semibold mb-2">State & Data</div>
    <ul class="space-y-1 text-gray-300">
      <li v-click>State management (Redux, Zustand, Pinia)</li>
      <li v-click>Server state / caching (React Query, SWR)</li>
      <li v-click>HTTP client (Axios, fetch, GraphQL client)</li>
      <li v-click>Form handling & validation library</li>
    </ul>
  </div>
  <div v-click class="border border-gray-700 rounded-lg p-4">
    <div class="text-purple-400 font-semibold mb-2">UI & Styling</div>
    <ul class="space-y-1 text-gray-300">
      <li v-click>UI component library (shadcn, MUI, PrimeVue)</li>
      <li v-click>Styling solution (Tailwind, CSS-in-JS, modules)</li>
      <li v-click>Design system tokens & theming</li>
      <li v-click>Responsive & accessibility strategy</li>
    </ul>
  </div>
  <div v-click class="border border-gray-700 rounded-lg p-4">
    <div class="text-blue-400 font-semibold mb-2">Build, Test & Auth</div>
    <ul class="space-y-1 text-gray-300">
      <li v-click>Build tool (Vite, Turbopack, Webpack)</li>
      <li v-click>Testing framework (Vitest, Jest, Playwright)</li>
      <li v-click>Auth client & token management</li>
      <li v-click>Environment config strategy</li>
    </ul>
  </div>
</div>

<div class="mt-6 text-center text-gray-400 text-sm">
  The frontend stack is your agent's playground. Define it once in <span class="text-white font-semibold">AGENTS.md</span>, reuse forever.
</div>

<!--
Frontend decisions are particularly important for agents because UI code has many moving parts. State management, styling approach, form handling — the agent needs these boundaries to produce consistent, maintainable code.
-->

---
layout: center
---

# Application Architecture Patterns

<div class="grid grid-cols-2 gap-4 mt-6 text-sm">
  <div v-click class="border border-gray-700 rounded-lg p-4">
    <div class="text-blue-400 font-semibold mb-2">Monolithic</div>
    <div class="text-gray-400 text-xs mb-2">Single deployable unit</div>
    <ul class="space-y-1 text-gray-300">
      <li v-click><span class="text-green-400">Pro:</span> Simple to develop, test, deploy</li>
      <li v-click><span class="text-red-400">Con:</span> Hard to scale teams & codebase</li>
      <li v-click><span class="text-gray-500">Best for:</span> MVPs, small teams, tight deadlines</li>
    </ul>
  </div>
  <div v-click class="border border-gray-700 rounded-lg p-4">
    <div class="text-purple-400 font-semibold mb-2">Microservices</div>
    <div class="text-gray-400 text-xs mb-2">Independent deployable services</div>
    <ul class="space-y-1 text-gray-300">
      <li v-click><span class="text-green-400">Pro:</span> Independent scaling & deployment</li>
      <li v-click><span class="text-red-400">Con:</span> Network complexity, data consistency</li>
      <li v-click><span class="text-gray-500">Best for:</span> Large teams, high scale, polyglot</li>
    </ul>
  </div>
  <div v-click class="border border-gray-700 rounded-lg p-4">
    <div class="text-teal-400 font-semibold mb-2">Modular Monolith</div>
    <div class="text-gray-400 text-xs mb-2">Bounded modules, single deploy</div>
    <ul class="space-y-1 text-gray-300">
      <li v-click><span class="text-green-400">Pro:</span> Clean boundaries, simple ops</li>
      <li v-click><span class="text-red-400">Con:</span> Requires discipline to maintain</li>
      <li v-click><span class="text-gray-500">Best for:</span> Growing teams, future extraction</li>
    </ul>
  </div>
  <div v-click class="border border-gray-700 rounded-lg p-4">
    <div class="text-amber-400 font-semibold mb-2">Event-Driven</div>
    <div class="text-gray-400 text-xs mb-2">Async communication via events</div>
    <ul class="space-y-1 text-gray-300">
      <li v-click><span class="text-green-400">Pro:</span> Loose coupling, async workflows</li>
      <li v-click><span class="text-red-400">Con:</span> Debugging & ordering complexity</li>
      <li v-click><span class="text-gray-500">Best for:</span> Event-heavy systems, real-time</li>
    </ul>
  </div>
</div>

<div v-click class="mt-4 border border-gray-700 rounded-lg p-3 text-sm text-center">
  <span class="text-white font-semibold">Decision Criteria:</span>
  <span class="text-gray-400">Team size · Complexity · Scale needs · Deployment velocity · Organizational structure</span>
</div>

<!--
Architecture patterns: start simple, evolve as needed. The modular monolith is an underrated sweet spot — clean boundaries without operational complexity. Microservices aren't the default; they're the answer to a scaling problem.
-->

---
layout: center
---

# Scaling Strategies

<div class="grid grid-cols-2 gap-4 mt-6 text-sm">
  <div v-click class="border border-gray-700 rounded-lg p-4">
    <div class="text-blue-400 font-semibold mb-2">Horizontal Scaling</div>
    <ul class="space-y-1 text-gray-300">
      <li v-click>Load balancer (Nginx, ALB, Envoy)</li>
      <li v-click>Stateless application instances</li>
      <li v-click>Container orchestration (K8s, ECS)</li>
      <li v-click>Auto-scaling policies defined</li>
    </ul>
    <div v-click class="mt-2 text-xs text-gray-500 italic">Use when: Traffic is growing or highly variable</div>
  </div>
  <div v-click class="border border-gray-700 rounded-lg p-4">
    <div class="text-purple-400 font-semibold mb-2">Database Scaling</div>
    <ul class="space-y-1 text-gray-300">
      <li v-click>Read replicas for query-heavy workloads</li>
      <li v-click>Connection pooling (PgBouncer, ProxySQL)</li>
      <li v-click>Sharding strategy for write-bound tables</li>
      <li v-click>Index optimization & query monitoring</li>
    </ul>
    <div v-click class="mt-2 text-xs text-gray-500 italic">Use when: DB becomes the bottleneck</div>
  </div>
  <div v-click class="border border-gray-700 rounded-lg p-4">
    <div class="text-teal-400 font-semibold mb-2">Caching Layers</div>
    <ul class="space-y-1 text-gray-300">
      <li v-click>CDN for static assets & edge caching</li>
      <li v-click>Application cache (Redis, Memcached)</li>
      <li v-click>Database query result caching</li>
      <li v-click>Cache invalidation strategy defined</li>
    </ul>
    <div v-click class="mt-2 text-xs text-gray-500 italic">Use when: Repeated expensive operations dominate</div>
  </div>
  <div v-click class="border border-gray-700 rounded-lg p-4">
    <div class="text-amber-400 font-semibold mb-2">Async Processing</div>
    <ul class="space-y-1 text-gray-300">
      <li v-click>Message queue (RabbitMQ, Kafka, SQS)</li>
      <li v-click>Background job workers</li>
      <li v-click>Event sourcing for audit trails</li>
      <li v-click>Dead letter queues & retry policies</li>
    </ul>
    <div v-click class="mt-2 text-xs text-gray-500 italic">Use when: Long-running or fire-and-forget tasks</div>
  </div>
</div>

<div class="mt-6 text-center text-gray-400 text-sm">
  Scale is a design constraint, not an afterthought. Encode these in <span class="text-white font-semibold">ARCHITECTURE.md</span>.
</div>

<!--
Scaling isn't just about infrastructure — it's about architecture decisions made early. Stateless services, async processing, and caching layers are much harder to retrofit than to design upfront.
-->

---
layout: section
---

# Chapter 5

## Building the PRD

<!--
Transition to next section. Give the audience a moment to absorb the chapter title before moving to content.
-->

<!--
Transition. Give audience a moment to absorb the chapter title.
-->

---
layout: quote
---

<div v-click class="border border-gray-700 rounded-lg border-l-4 border-l-blue-400 bg-white/5 max-w-2xl mx-auto p-8">

<div class="text-6xl text-blue-400/20 mb-2">"</div>

<div class="text-2xl text-white font-semibold">
"Clarity is the cheapest form of speed."
</div>

<div class="text-gray-400 text-lg mt-4">
A well-written PRD eliminates ambiguity. The agent knows exactly what to build — no guessing, no rework.
</div>

</div>

<!--
Ambiguity is the enemy of AI agents. A clear PRD = predictable output. Vague PRD = vibe coding in disguise.
-->

<!--
Ambiguity is the enemy of AI agents. Clear PRD = predictable output.
-->

---

# What Is a PRD and Why It Matters for Agents

<div class="grid grid-cols-2 gap-8 mt-6">
  <div class="text-sm">
    <div class="text-green-400 font-semibold mb-3">A good PRD contains:</div>
    <v-clicks>
    <ul class="space-y-2 text-gray-300">
      <li><span class="text-white">Problem Statement</span> — what pain are we solving</li>
      <li><span class="text-white">Target Users</span> — personas and their goals</li>
      <li><span class="text-white">Core Features</span> — broken by module/domain</li>
      <li><span class="text-white">User Flows</span> — happy path + edge cases</li>
      <li><span class="text-white">Non-Functional Requirements</span> — perf, security, scale</li>
      <li><span class="text-white">Out of Scope (v1)</span> — what we are NOT building</li>
      <li><span class="text-white">Tech Stack Decision</span> — framework, DB, hosting</li>
      <li><span class="text-white">Acceptance Criteria</span> — per feature</li>
    </ul>
    </v-clicks>
  </div>
  <div class="text-sm">
    <div class="text-blue-400 font-semibold mb-3">Why PRD is the agent's anchor:</div>
    <v-clicks>
    <ul class="space-y-2 text-gray-300">
      <li>Agent has no memory between sessions</li>
      <li>PRD becomes the single source of truth</li>
      <li>Prevents scope creep mid-generation</li>
      <li>Allows you to generate consistent tasks</li>
      <li>Reviewable by PM, designer, and developer</li>
      <li>Maps directly to GitHub Issues / Milestones</li>
    </ul>
    </v-clicks>
    <div class="mt-4 border border-yellow-700 rounded p-3 bg-yellow-950/20 text-yellow-300">
      💡 Prompt Claude to generate your PRD from a brief — then review and refine it before any code is written.
    </div>
  </div>
</div>

<!--
The PRD is the anchor document. Without it, the agent defines the feature (dangerous). With it, YOU define the feature, the agent executes.
-->

<!--
PRD is the anchor. Without it, the agent defines the feature.
-->

---

# PRD → Architecture → Tasks: The Pipeline

```
IDEA
  └─▶ Brief (1 paragraph)
        └─▶ PRD.md  (generated + reviewed)
              └─▶ ARCHITECTURE.md  (system design doc)
                    └─▶ AGENTS.md / CLAUDE.md  (agent context files)
                          └─▶ TASKS.md / GitHub Issues  (atomic task list)
                                └─▶ Agent Execution  (feature by feature)
                                      └─▶ PR Review → Merge → Deploy
```

<div class="mt-6 grid grid-cols-3 gap-4 text-sm">
  <div v-click class="border border-gray-700 rounded p-3">
    <div class="text-green-400 font-semibold">PRD.md</div>
    <div class="text-gray-400 mt-1">What to build and why. Business logic. User flows.</div>
  </div>
  <div v-click class="border border-gray-700 rounded p-3">
    <div class="text-blue-400 font-semibold">ARCHITECTURE.md</div>
    <div class="text-gray-400 mt-1">How to build it. Tech decisions. Module map. Schema outline.</div>
  </div>
  <div v-click class="border border-gray-700 rounded p-3">
    <div class="text-yellow-400 font-semibold">TASKS.md</div>
    <div class="text-gray-400 mt-1">Atomic, ordered tasks with context. One task = one agent session.</div>
  </div>
</div>

<!--
The pipeline visual. Walk left to right: Idea → Brief → PRD → Architecture → AGENTS.md → TASKS.md → Agent → PR → Deploy. Each step has a specific output file.
-->

<!--
Pipeline visual. Each step has a specific output file.
-->

---
layout: section
---

# Chapter 6

## Agent Context Files

### AGENTS.md · CLAUDE.md · Hooks · Plugins · MCP

<!--
Transition to next section. Give the audience a moment to absorb the chapter title before moving to content.
-->

<!--
Transition. Give audience a moment to absorb the chapter title.
-->

---
layout: quote
---

<div v-click class="border border-gray-700 rounded-lg border-l-4 border-l-blue-400 bg-white/5 max-w-2xl mx-auto p-8">

<div class="text-6xl text-blue-400/20 mb-2">"</div>

<div class="text-2xl text-white font-semibold">
"Context is not a nice-to-have. It is infrastructure."
</div>

<div class="text-gray-400 text-lg mt-4">
AGENTS.md and CLAUDE.md are as critical as your CI/CD pipeline. Without them, every session starts from zero.
</div>

</div>

<!--
AGENTS.md is infrastructure. Like your database, like your CI/CD. Without it, every agent session starts from scratch.
-->

<!--
AGENTS.md is infrastructure. Like your database, like your CI/CD.
-->

---

# AGENTS.md — What Goes In It

<div class="text-green-400 font-semibold mb-3 text-sm">What goes in AGENTS.md</div>

<div class="mt-4 text-sm">

```markdown
# Project: [Name]

## Stack

- Backend: Laravel 11 / PostgreSQL
- Frontend: Next.js 15 App Router
- Mobile: React Native + Expo SDK 53

## Architecture Decisions

- Migrations-only schema management
- JWT auth, refresh token rotation
- All API responses: { data, meta, error }

## Code Conventions

- PHP: PSR-12, typed properties
- TS: strict mode, no any
- Branch: feat/_, fix/_, chore/\*

## Module Map

- /app/Modules/Auth
- /app/Modules/Orders
- /app/Modules/Payments

## Do Not Touch

- /legacy/\* (until migration complete)
```

</div>

<!--
Key points to emphasize on this slide. Connect to the overall workshop narrative: Spec → Architecture → Tasks → Execute → Ship.
-->

<!--
Emphasize key points. Connect to workshop narrative.
-->

---

# AGENTS.md — Rules for Writing

<div class="text-sm mt-6">

<div class="text-blue-400 font-semibold mb-3">Guidelines</div>

- Keep it in the repo root — always committed
- Be explicit about conventions, not vague
- Include "Do Not Touch" zones for legacy
- Add context that won't fit in a single prompt
- Update it as the project evolves
- This file is read before every agent task

<div class="mt-4 border border-green-700 rounded p-3 bg-green-950/20 text-green-300">
  Think of AGENTS.md as the onboarding doc for a new engineer who forgets everything overnight.
</div>

</div>

<!--
The onboarding doc analogy. A new engineer who forgets everything overnight — that's the agent. AGENTS.md is what they read first.
-->

<!--
Onboarding doc analogy. Engineer who forgets overnight.
-->

---

# CLAUDE.md — Project Memory for Claude Code

<div class="text-sm mt-6">

<div class="text-yellow-400 font-semibold mb-2">Difference: AGENTS.md vs CLAUDE.md</div>

<v-clicks>

|             | AGENTS.md           | CLAUDE.md                     |
| ----------- | ------------------- | ----------------------------- |
| **Scope**   | Generic — any agent | Claude Code specific          |
| **Purpose** | Conventions & stack | Behaviors, permissions, hooks |

</v-clicks>

```markdown
# CLAUDE.md

## Behavior

- Always run tests after code changes
- Never modify migration files directly
- Prefer editing existing files over creating new ones

## Tools allowed

- bash: yes
- file write: yes
- web fetch: no

## After each task

- Run: php artisan test
- Run: npm run lint
- Summarize changes in 3 bullet points
```

</div>

<!--
Difference between AGENTS.md (universal) and CLAUDE.md (Claude-specific). Behaviors, permissions, hooks. Show the template.
-->

<!--
Difference: AGENTS.md (universal) vs CLAUDE.md (Claude-specific).
-->

---

# Claude Code Hooks

<div class="text-sm mt-6">

<div class="text-purple-400 font-semibold mb-2">Run shell commands at specific agent lifecycle events</div>

- <span class="text-white">PreToolUse</span> — before agent runs a tool
- <span class="text-white">PostToolUse</span> — after a tool runs
- <span class="text-white">Stop</span> — when agent finishes a task
- <span class="text-white">Notification</span> — on agent events

```json
// .claude/settings.json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write",
        "hooks": [
          {
            "type": "command",
            "command": "npm run lint --fix"
          }
        ]
      }
    ]
  }
}
```

</div>

<!--
Hooks = automation. PreToolUse, PostToolUse, Stop, Notification. The PostToolUse example auto-runs lint on file writes. Power user feature.
-->

<!--
Hooks = automation. PostToolUse auto-runs lint.
-->

---

# MCP — Model Context Protocol

<div class="text-sm mt-6">

<div class="text-blue-400 font-semibold mb-3">What is MCP?</div>
<div class="text-gray-300 mb-4">
  MCP lets your AI agent connect to external tools and services — databases, APIs, browsers, file systems — without leaving the conversation.
</div>
<div class="text-green-400 font-semibold mb-2">Useful MCP Servers for Your Stack</div>
<v-clicks>
<ul class="space-y-1 text-gray-300">
  <li>🗄️ <span class="text-white">postgres</span> — query your DB directly</li>
  <li>🌐 <span class="text-white">fetch / browser</span> — read docs, test APIs</li>
  <li>📁 <span class="text-white">filesystem</span> — scoped file access</li>
  <li>🐙 <span class="text-white">github</span> — create issues, PRs via agent</li>
  <li>🔍 <span class="text-white">sequential-thinking</span> — structured reasoning</li>
  <li>🧪 <span class="text-white">puppeteer</span> — browser automation / testing</li>
</ul>
</v-clicks>

</div>

<!--
MCP = agents connecting to external tools. Postgres, GitHub, filesystem, browser. This is how agents go beyond code generation into actual operations.
-->

<!--
MCP = agents connecting to external tools.
-->

---

# Adding MCP to Claude Code

<div class="text-sm mt-6">

<div class="text-yellow-400 font-semibold mb-3">Configure <code>.claude/settings.json</code></div>

```json
{
  "mcpServers": {
    "postgres": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-postgres",
        "postgresql://localhost/mydb"
      ]
    },
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_TOKEN": "your_token"
      }
    }
  }
}
```

</div>

<!--
Show the JSON config. Point out: it's just a command + args. The agent can now query your database, create GitHub issues, browse the web.
-->

<!--
Just command + args. Agent can query DB, create issues.
-->

---

# Subagents — Parallelizing Work

<div class="mt-6 text-sm">
  <div class="text-gray-300 mb-4">Claude Code can spawn subagents to work on isolated tasks in parallel — like assigning different modules to different engineers.</div>

  <div class="grid grid-cols-3 gap-4">
    <div v-click class="border border-gray-700 rounded-lg p-4">
      <div class="text-blue-400 font-semibold mb-2">Orchestrator Agent</div>
      <div class="text-gray-400 text-xs">Reads PRD, breaks into parallel workstreams, assigns to subagents, reviews and integrates output</div>
    </div>
    <div v-click class="border border-gray-700 rounded-lg p-4">
      <div class="text-green-400 font-semibold mb-2">Subagent A</div>
      <div class="text-gray-400 text-xs">Builds Auth Module (models, migrations, controllers, tests)</div>
    </div>
    <div v-click class="border border-gray-700 rounded-lg p-4">
      <div class="text-green-400 font-semibold mb-2">Subagent B</div>
      <div class="text-gray-400 text-xs">Builds API endpoints for Orders module independently</div>
    </div>
  </div>

  <div class="mt-6 border border-yellow-700 rounded p-4 bg-yellow-950/20 text-yellow-300 text-sm">
    ⚡ Use <code>claude --subagent</code> flag or prompt Claude Code to "spawn subagents for each module listed in ARCHITECTURE.md and work in parallel."
  </div>
</div>

<!--
Subagents = parallelization. One orchestrator agent delegates to subagents. Like assigning different modules to different engineers simultaneously.
-->

<!--
Subagents = parallelization. Like assigning to multiple engineers.
-->

---
layout: section
---

# Chapter 7

## Skill Usage for AI Agents

### Reusable Instruction Packs for Better Output

<!--
This chapter connects context files (Ch 6) to reusable skills. Frame it: AGENTS.md is project context, skills are task-specific context you can reuse across projects. The audience has already learned about AGENTS.md, MCP, and subagents — skills complete the toolkit.
-->

<!--
Transition. Frame skills as the next level beyond AGENTS.md.
-->

---
layout: quote
---

<div v-click class="border border-gray-700 rounded-lg border-l-4 border-l-teal-400 bg-white/5 max-w-2xl mx-auto p-8">

<div class="text-6xl text-teal-400/20 mb-2">"</div>

<div class="text-2xl text-white font-semibold">
"Skills turn a generalist agent into a specialist — on demand."
</div>

<div class="text-gray-400 text-lg mt-4">
A skill is a reusable knowledge pack. Write it once, load it when the task demands it. Stop copy-pasting the same instructions into every prompt.
</div>

</div>

<!--
Let this land. The key concept: skills = reusable context. You don't repeat yourself. The agent loads the right expertise for the right job. Ask: "How many of you have copy-pasted the same long prompt into multiple sessions?" That's the problem skills solve.
-->

<!--
Let this land. Skills = reusable context, not repeated prompts.
-->

---
layout: center
---

# What Are Skills?

<div class="text-sm mt-4 text-gray-300 mb-4">
  A <span class="text-teal-400 font-semibold">skill</span> is a reusable, domain-specific instruction bundle that gives AI agents specialized knowledge, workflows, and constraints — <em>on demand</em>.
</div>

<div class="grid grid-cols-2 gap-4 mt-6 text-sm">
  <div class="border border-gray-700 rounded-lg p-4">
    <div class="text-teal-400 font-semibold mb-2">Skills Are</div>
    <v-clicks>
    <ul class="space-y-1 text-gray-300">
      <li>Reusable across sessions and projects</li>
      <li>Loadable on demand (only when needed)</li>
      <li>Domain-specific (one domain per skill)</li>
      <li>Self-contained: instructions + tools + rules</li>
      <li>Write once, share across your team</li>
    </ul>
    </v-clicks>
  </div>
  <div class="border border-gray-700 rounded-lg p-4">
    <div class="text-blue-400 font-semibold mb-2">Skills vs AGENTS.md</div>
    <v-clicks>
    <table class="text-xs w-full">
      <thead>
        <tr class="border-b border-gray-700 text-gray-400">
          <th class="py-1 text-left"></th>
          <th class="py-1 text-left">AGENTS.md</th>
          <th class="py-1 text-left">Skills</th>
        </tr>
      </thead>
      <tbody class="text-gray-300">
        <tr class="border-b border-gray-800">
          <td class="py-1">Scope</td>
          <td class="py-1">Project-wide</td>
          <td class="py-1">Task-specific</td>
        </tr>
        <tr class="border-b border-gray-800">
          <td class="py-1">Loaded</td>
          <td class="py-1">Always (every session)</td>
          <td class="py-1">On demand</td>
        </tr>
        <tr>
          <td class="py-1">Content</td>
          <td class="py-1">Stack, conventions, module map</td>
          <td class="py-1">Workflows, tools, domain rules</td>
        </tr>
      </tbody>
    </table>
    </v-clicks>
  </div>
</div>

<div class="mt-4 text-center text-gray-400 text-sm">
  AGENTS.md is your project's constitution. Skills are the specialist training you load for specific missions.
</div>

<!--
Define skills clearly. Contrast with AGENTS.md — this is the key framing. The audience already knows AGENTS.md from Ch 6. Skills are the next layer: specialized, on-demand, reusable. Use the table to make the distinction concrete.
-->

<!--
Define skills. Contrast with AGENTS.md. Skills = specialist training.
-->

---
layout: center
---

# Benefits of Skills

<div class="grid grid-cols-2 gap-4 mt-6 text-sm">

  <div v-click class="border border-gray-700 rounded-lg p-4">
    <div class="text-green-400 font-semibold mb-2">Consistency</div>
    <div class="text-gray-400">Same rules applied every time. Every team member loads the same skill and gets consistent output. No drift across sessions.</div>
  </div>

  <div v-click class="border border-gray-700 rounded-lg p-4">
    <div class="text-blue-400 font-semibold mb-2">Reusability</div>
    <div class="text-gray-400">Write once, use across projects and teams. A well-crafted skill for Laravel testing works in every Laravel project.</div>
  </div>

  <div v-click class="border border-gray-700 rounded-lg p-4">
    <div class="text-yellow-400 font-semibold mb-2">Token Efficiency</div>
    <div class="text-gray-400">Specialized instructions loaded only when needed — not bloating every session's system prompt. Save ~30-50% on context costs for domain-specific tasks.</div>
  </div>

  <div v-click class="border border-gray-700 rounded-lg p-4">
    <div class="text-purple-400 font-semibold mb-2">Better Output Quality</div>
    <div class="text-gray-400">Domain-specific context produces more accurate, idiomatic results. A skill loaded with framework conventions prevents the agent from guessing patterns.</div>
  </div>

  <div v-click class="border border-gray-700 rounded-lg p-4 col-span-2">
    <div class="text-teal-400 font-semibold mb-2">No More Copy-Paste Prompts</div>
    <div class="text-gray-400">Stop copying the same 500-word instruction block into every prompt. Load the skill. The agent reads it automatically.</div>
  </div>

</div>

<!--
Five benefits, four in a 2x2 grid plus one full-width. Emphasize token efficiency — this is the concrete cost-saving argument. Ask: "Who has a saved text file or notes app with prompts you copy-paste?" Skills eliminate that.
-->

<!--
Five benefits. Token efficiency is the concrete cost argument.
-->

---
layout: center
---

# How to Use Skills Properly

<div class="grid grid-cols-2 gap-4 mt-6 text-sm">

  <div v-click class="border border-gray-700 rounded-lg p-4">
    <div class="text-teal-400 font-semibold mb-2">1. Load Early</div>
    <div class="text-gray-400">Load relevant skills before starting complex tasks in that domain. The agent needs the context from the first prompt, not halfway through.</div>
  </div>

  <div v-click class="border border-gray-700 rounded-lg p-4">
    <div class="text-teal-400 font-semibold mb-2">2. Match Skills to Tasks</div>
    <div class="text-gray-400">Load the right skill for the right job. Don't load every skill you have — pick the ones relevant to the current task.</div>
  </div>

  <div v-click class="border border-gray-700 rounded-lg p-4">
    <div class="text-teal-400 font-semibold mb-2">3. Chain Skills Sequentially</div>
    <div class="text-gray-400">Use output of one skill as input context for the next. Example: spec-writing skill → implementation skill → review skill.</div>
  </div>

  <div v-click class="border border-gray-700 rounded-lg p-4">
    <div class="text-teal-400 font-semibold mb-2">4. Unload When Done</div>
    <div class="text-gray-400">Unload skills when the task is complete. Avoid context pollution from irrelevant specializations in subsequent tasks.</div>
  </div>

</div>

<div class="mt-6 text-sm text-gray-300">
  <strong class="text-white">Without Skills:</strong><br/>
  <span class="text-gray-400">"Write tests for the auth module."</span> → Agent guesses testing framework, conventions, and file structure.<br/><br/>
  <strong class="text-white">With Skills:</strong><br/>
  <span class="text-gray-400">Load: <code>skill: laravel-testing</code> → "Write tests for the auth module."</span> → Agent uses Pest PHP, follows project conventions, creates files in correct directories.
</div>

<!--
Four patterns. The before/after example at the bottom is the most important part of this slide — it shows the concrete difference. Point at it. Ask the audience to spot the difference in output quality.
-->

<!--
Four patterns + before/after. The concrete difference is key.
-->

---
layout: center
---

# Authoring Skills

<div class="text-sm mt-4 text-gray-300">
  Writing a skill is <span class="text-teal-400 font-semibold">prompt engineering at scale</span> — a set of instructions you write once and reuse forever.
</div>

<div class="grid grid-cols-2 gap-4 mt-6 text-sm">

  <div>
    <div class="text-teal-400 font-semibold mb-3">Principles</div>
    <v-clicks>
    <ul class="space-y-2 text-gray-300">
      <li><span class="text-white">Focused Scope</span> — One domain per skill. Don't pack frontend and backend into one file.</li>
      <li><span class="text-white">Clear Constraints</span> — Be explicit about rules, forbidden patterns, and expected output format.</li>
      <li><span class="text-white">Tool Instructions</span> — Tell the agent which tools to use and how to use them for this domain.</li>
      <li><span class="text-white">Provide Examples</span> — Show the expected output format and style inline.</li>
      <li><span class="text-white">Version & Update</span> — Skills are living documents. Update them based on output quality feedback.</li>
    </ul>
    </v-clicks>
  </div>

  <div>
    <div class="text-teal-400 font-semibold mb-3">Simplified Template</div>

```markdown
# Skill: Laravel Testing

## Context
You are writing tests for a Laravel app.

## Rules
- Use Pest PHP, not PHPUnit
- Tests in tests/Feature/ directory
- Each test: arrange → act → assert

## Tools
- Use `php artisan test --filter=...`
- Read existing tests for conventions

## Example
test('user can login with valid creds', function () {
    $user = User::factory()->create();
    $response = $this->post('/login', [
        'email' => $user->email,
        'password' => 'password',
    ]);
    $response->assertRedirect('/dashboard');
});
```
  </div>

</div>

<!--
The skill template is the showcase. Walk through it: Context, Rules, Tools, Example. This is what a well-authored skill looks like. Mention: "This is a simplified view. Both OpenCode and Claude Code have their own skill schemas, but the principles are universal."
-->

<!--
The template is the showcase. Principles apply universally.
-->

---
layout: center
---

# Skill Anti-Patterns

<div class="grid grid-cols-1 gap-4 mt-6 text-sm">

  <div class="border border-red-800 rounded-lg p-4 bg-red-950/10">
    <div class="text-red-400 font-semibold mb-2">Overloading a Single Skill</div>
    <div class="text-gray-400 mb-2">"Let me put testing, deployment, auth conventions, and code style all in one skill." — The agent gets confused. Unrelated domains dilute each other.</div>
    <div class="text-green-400 text-xs">One domain per skill. Split into: laravel-testing, laravel-deployment, laravel-auth-conventions.</div>
  </div>

  <div class="border border-red-800 rounded-lg p-4 bg-red-950/10">
    <div class="text-red-400 font-semibold mb-2">Never Updating Skills</div>
    <div class="text-gray-400 mb-2">Skills written 6 months ago. The framework upgraded, conventions changed, but the skill still tells the agent to use deprecated patterns.</div>
    <div class="text-green-400 text-xs">Treat skills like dependencies. Review and update every sprint. Version them alongside your code.</div>
  </div>

  <div class="border border-red-800 rounded-lg p-4 bg-red-950/10">
    <div class="text-red-400 font-semibold mb-2">Loading Too Many Skills at Once</div>
    <div class="text-gray-400 mb-2">Loading 8 skills before a simple bug fix. The context window fills with irrelevant instructions. The agent gets contradictory guidance or ignores most of them.</div>
    <div class="text-green-400 text-xs">Load only skills relevant to the current task. 2-3 skills max per session. Unload when switching domains.</div>
  </div>

  <div class="border border-red-800 rounded-lg p-4 bg-red-950/10">
    <div class="text-red-400 font-semibold mb-2">Vague or Generic Skills</div>
    <div class="text-gray-400 mb-2">"Write good code." — A skill this vague provides no value. The agent already knows to write good code. Skills need specific, domain-level instructions.</div>
    <div class="text-green-400 text-xs">Be concrete. "Use repository pattern with interface contracts. Controller methods max 7 lines. All queries go through Service layer."</div>
  </div>

</div>

<!--
Anti-patterns are crowd favorites. Each one with a red/green fix format. The "Loading Too Many" one is especially important — it ties back to token management from Ch 11. Connect the dots.
-->

<!--
Anti-patterns. "Loading too many" ties back to token management.
-->

---
layout: center
---

# Skill Usage: Key Takeaways

<div class="mt-6 space-y-4 text-sm">

  <div class="border border-gray-700 rounded-lg p-4">
    <div class="text-teal-400 font-semibold mb-1">1. Skills Are Reusable Instruction Packs</div>
    <div class="text-gray-400 text-xs">Write domain-specific expertise once. Load it on demand. Share it across your team and across projects. AGENTS.md is your constitution; skills are your specialist training.</div>
  </div>

  <div class="border border-gray-700 rounded-lg p-4">
    <div class="text-teal-400 font-semibold mb-1">2. Load the Right Skill for the Right Task</div>
    <div class="text-gray-400 text-xs">Match skills to the domain you're working in. 2-3 relevant skills per session is the sweet spot. Unload when switching domains to keep the context window clean.</div>
  </div>

  <div class="border border-gray-700 rounded-lg p-4">
    <div class="text-teal-400 font-semibold mb-1">3. Author Focused, Domain-Specific Skills</div>
    <div class="text-gray-400 text-xs">One domain per skill. Be specific about constraints, tools, and expected patterns. Include examples. Update skills every sprint as your project evolves.</div>
  </div>

  <div class="border border-gray-700 rounded-lg p-4">
    <div class="text-teal-400 font-semibold mb-1">4. Skills Compound</div>
    <div class="text-gray-400 text-xs">A good skill library speeds up every future task. Each skill you write makes the next one easier. Both OpenCode and Claude Code support skills — the principles are universal.</div>
  </div>

</div>

<!--
Close the chapter with 4 takeaways. Connect back to Ch 6 (AGENTS.md) and forward to Ch 8 (OpenSpec). Skills are the bridge: reusable context you plug into a spec-driven workflow. End with: "Skills compound. Start small. Write one skill this week."
-->

<!--
Close with 4 takeaways. Skills compound. Start small.
-->

---
layout: section
---

# Chapter 8

## Spec-Driven Development with OpenSpec

<!--
Transition to next section. Give the audience a moment to absorb the chapter title before moving to content.
-->

<!--
Transition. Give audience a moment to absorb the chapter title.
-->

---
layout: quote
---

<div v-click class="border border-gray-700 rounded-lg border-l-4 border-l-blue-400 bg-white/5 max-w-2xl mx-auto p-8">

<div class="text-6xl text-blue-400/20 mb-2">"</div>

<div class="text-2xl text-white font-semibold">
"The spec is not paperwork. The spec IS the work."
</div>

<div class="text-gray-400 text-lg mt-4">
Every feature begins as a spec file. The code is the output, not the starting point.
</div>

</div>

<!--
The mindshift: specs aren't bureaucracy, they're the INPUT. The spec IS the work. Code is just the output.
-->

<!--
The mindshift: specs aren't bureaucracy, they're the INPUT.
-->

---

# What Is OpenSpec?

<div class="grid grid-cols-2 gap-8 mt-6 text-sm">
  <div>
    <div class="text-green-400 font-semibold mb-3">The Core Idea</div>
    <div class="text-gray-300 mb-4">
      OpenSpec is a structured workflow where every feature starts as a <strong class="text-white">specification file</strong> — not a prompt, not a ticket, not a vague idea.
    </div>
    <div class="text-gray-300">The spec file becomes:</div>
    <v-clicks>
    <ul class="space-y-2 text-gray-300 mt-2">
      <li>📄 The single source of truth for a feature</li>
      <li>🤖 The input the agent uses to generate code</li>
      <li>✅ The acceptance criteria for review</li>
      <li>📚 The documentation that stays in the repo</li>
    </ul>
    </v-clicks>
    <div class="mt-4 border border-green-700 rounded p-3 bg-green-950/20 text-green-300">
      <strong>Spec-Driven ≠ Writing docs for the sake of it.</strong><br/>
      Your spec IS the work. The code is the output.
    </div>
  </div>
  <div>
    <div class="text-blue-400 font-semibold mb-3">Spec-Driven vs Vibe Coding</div>
    <v-clicks>
    <table class="text-xs w-full">
      <thead>
        <tr class="border-b border-gray-700 text-gray-400">
          <th class="py-2 text-left">Aspect</th>
          <th class="py-2 text-left">Vibe Coding</th>
          <th class="py-2 text-left">Spec-Driven</th>
        </tr>
      </thead>
      <tbody class="text-gray-300">
        <tr class="border-b border-gray-800">
          <td class="py-1">Starting point</td>
          <td class="py-1">Vague prompt</td>
          <td class="py-1">Structured spec</td>
        </tr>
        <tr class="border-b border-gray-800">
          <td class="py-1">Context</td>
          <td class="py-1">Rebuilt every session</td>
          <td class="py-1">Persisted in spec file</td>
        </tr>
        <tr class="border-b border-gray-800">
          <td class="py-1">Reviewability</td>
          <td class="py-1">Review the code only</td>
          <td class="py-1">Review spec + code</td>
        </tr>
        <tr class="border-b border-gray-800">
          <td class="py-1">Iteration</td>
          <td class="py-1">Re-prompt and hope</td>
          <td class="py-1">Update spec, regenerate</td>
        </tr>
        <tr>
          <td class="py-1">Team use</td>
          <td class="py-1">Solo only</td>
          <td class="py-1">Full team</td>
        </tr>
      </tbody>
    </table>
    </v-clicks>
  </div>
</div>

<!--
OpenSpec is the structured workflow on top of any agent. Spec → Review → Execute → Done. The spec stays in the repo as documentation.
-->

<!--
OpenSpec = structured workflow on top of any agent.
-->

---

# Installing & Setting Up OpenSpec

<div class="text-sm mt-6">

<div class="text-green-400 font-semibold mb-3">Installation</div>

```bash
# Install OpenSpec CLI globally
npm install -g openspec

# Or use with npx (no install needed)
npx openspec init

# Initialize in your project root
openspec init
```

<div class="mt-4 text-gray-400">This generates the <code class="text-white">.openspec/</code> directory and your first config file.</div>

```
your-project/
├── .openspec/
│   ├── config.yml       ← project settings
│   └── specs/           ← your feature specs live here
├── AGENTS.md
├── CLAUDE.md
└── PRD.md
```

</div>

<!--
Key points to emphasize on this slide. Connect to the overall workshop narrative: Spec → Architecture → Tasks → Execute → Ship.
-->

<!--
Emphasize key points. Connect to workshop narrative.
-->

---

# OpenSpec Configuration

<div class="text-sm mt-6">

<div class="text-blue-400 font-semibold mb-3">Config: <code>.openspec/config.yml</code></div>

```yaml
project: my-app
stack:
  backend: laravel
  frontend: nextjs
  mobile: react-native

conventions:
  api_prefix: /api/v1
  auth: jwt
  response_format: "{data, meta, error}"

agent:
  context_files:
    - AGENTS.md
    - ARCHITECTURE.md
  test_command: php artisan test
  lint_command: npm run lint
```

</div>

<!--
The config.yml ties everything together: project name, stack, conventions, agent context files, test/lint commands. One config file controls the workflow.
-->

<!--
config.yml ties everything together.
-->

---

# Writing a Feature Spec with OpenSpec

<div class="mt-4 text-sm">

```bash
# Generate a new spec for a feature
openspec new feature user-authentication
# Creates: .openspec/specs/user-authentication.md
```

```markdown
# Spec: User Authentication

## Status: Draft → Review → Approved → In Progress → Done

## Overview

Allow users to register, login, and manage sessions securely.

## Requirements

- [ ] POST /api/v1/auth/register — email, password, name
- [ ] POST /api/v1/auth/login — returns JWT access + refresh token
- [ ] POST /api/v1/auth/refresh — rotate refresh token
- [ ] POST /api/v1/auth/logout — invalidate token
```

</div>

<!--
Key points to emphasize on this slide. Connect to the overall workshop narrative: Spec → Architecture → Tasks → Execute → Ship.
-->

<!--
Emphasize key points. Connect to workshop narrative.
-->

---

# Feature Spec: Acceptance & Edge Cases

<div class="mt-4 text-sm">

```markdown
## Acceptance Criteria

- Passwords hashed with bcrypt (cost: 12)
- Access token expires in 15 minutes
- Refresh token expires in 7 days, stored in httpOnly cookie
- Failed login locked after 5 attempts (Redis rate limit)
- All endpoints return { data, meta, error } format

## Edge Cases

- Duplicate email on register → 409 Conflict
- Expired token → 401 with message "token_expired"

## Related Files

- app/Modules/Auth/Controllers/AuthController.php
- app/Modules/Auth/Services/AuthService.php
- tests/Feature/AuthTest.php
```

</div>

<!--
Acceptance criteria must be SPECIFIC. 'Passwords hashed with bcrypt cost 12', 'Token expires in 15 minutes'. Vague AC = unpredictable output.
-->

<!--
AC must be specific. Vague AC = unpredictable output.
-->

---

# OpenSpec Workflow: Spec → Code → Ship

```
openspec new feature <name>     ← Create spec
     ↓
Edit spec (requirements, criteria, edge cases)
     ↓
openspec review                  ← Validate spec completeness
     ↓
openspec execute <spec-name>     ← Agent reads spec and builds the feature
     ↓
Agent runs tests automatically   ← Defined in config.yml
     ↓
openspec done <spec-name>        ← Mark complete, archive spec
     ↓
git commit + PR                  ← Spec file committed alongside code
```

<div class="mt-6 grid grid-cols-3 gap-4 text-sm">
  <div v-click class="border border-green-700 rounded p-3 bg-green-950/20">
    <div class="text-green-400 font-semibold">Spec as PR Description</div>
    <div class="text-gray-300 mt-1 text-xs">Paste the spec into your PR template. Reviewer immediately understands intent + acceptance criteria.</div>
  </div>
  <div v-click class="border border-blue-700 rounded p-3 bg-blue-950/20">
    <div class="text-blue-400 font-semibold">Spec as Documentation</div>
    <div class="text-gray-300 mt-1 text-xs">Specs stay in the repo. Future engineers understand why a decision was made, not just what.</div>
  </div>
  <div v-click class="border border-yellow-700 rounded p-3 bg-yellow-950/20">
    <div class="text-yellow-400 font-semibold">Spec as Test Plan</div>
    <div class="text-gray-300 mt-1 text-xs">Acceptance criteria map directly to test cases. The agent can generate tests from the spec itself.</div>
  </div>
</div>

<!--
The full OpenSpec pipeline. Each step has a CLI command. openspec new → edit → review → execute → done → commit. Show them the rhythm.
-->

<!--
Full pipeline. Each step has a CLI command.
-->

---

# OpenSpec for Your Stack

<div class="grid grid-cols-2 gap-6 mt-6 text-sm">
  <div>
    <div class="text-purple-400 font-semibold mb-2">Laravel Backend Spec</div>

```markdown
## Spec: Order Processing

### API

- POST /api/v1/orders
- Body: { items[], payment_method, address_id }

### Business Logic

- Validate stock before order creation
- Deduct inventory inside DB transaction
- Fire OrderPlaced event after commit
- Send email via queued job

### Acceptance Criteria

- [ ] Order fails if any item out of stock
- [ ] Stock restored on payment failure
- [ ] OrderPlaced event fires exactly once
- [ ] Response time < 500ms (p95)
```

  </div>
  <div>
    <div class="text-blue-400 font-semibold mb-2">Next.js / React Native Spec</div>

```markdown
## Spec: Checkout Screen

### UI Components

- CartSummary — line items, totals
- PaymentMethodSelector — card/bkash/nagad
- PlaceOrderButton — with loading state

### State

- useCheckoutStore (Zustand)
- Optimistic UI on submit

### Acceptance Criteria

- [ ] Button disabled when cart empty
- [ ] Loading spinner during API call
- [ ] Error state shown on failure
- [ ] Redirects to OrderConfirmation on success
- [ ] Accessible: all interactive elements labeled
```

  </div>
</div>

<!--
Concrete examples for Laravel and Next.js. Show that the spec format works across stacks. Backend spec = API + business logic + AC. Frontend spec = components + state + AC.
-->

<!--
Concrete examples for Laravel and Next.js.
-->

---
layout: section
---

# Chapter 9

## Working With Legacy Projects

<!--
Transition to next section. Give the audience a moment to absorb the chapter title before moving to content.
-->

<!--
Transition. Give audience a moment to absorb the chapter title.
-->

---
layout: quote
---

<div v-click class="border border-gray-700 rounded-lg border-l-4 border-l-blue-400 bg-white/5 max-w-2xl mx-auto p-8">

<div class="text-6xl text-blue-400/20 mb-2">"</div>

<div class="text-2xl text-white font-semibold">
"You don't demolish a bridge while cars are crossing it."
</div>

<div class="text-gray-400 text-lg mt-4">
Legacy projects need the Strangler Fig pattern — new code alongside old, never replacing it all at once.
</div>

</div>

<!--
Strangler Fig in one sentence. New code alongside old. Never replace everything at once.
-->

<!--
Strangler Fig in one sentence. New code alongside old.
-->

---

# Legacy Projects: The Challenge

<div class="grid grid-cols-2 gap-8 mt-6 text-sm">
  <div>
    <div class="text-red-400 font-semibold mb-3">Why legacy projects are risky with AI</div>
    <v-clicks>
    <ul class="space-y-2 text-gray-300">
      <li>Agent doesn't know what "normal" looks like in this codebase</li>
      <li>Undocumented business logic hidden in old code</li>
      <li>No test coverage — no safety net</li>
      <li>Inconsistent patterns across modules</li>
      <li>Side effects in unexpected places</li>
      <li>Agents may "fix" things that shouldn't be fixed</li>
    </ul>
    </v-clicks>
    <div class="mt-4 border border-red-700 rounded p-3 bg-red-950/20 text-red-300 text-xs">
      ❌ Never ask an agent to "refactor the codebase" on a legacy project without strict constraints.
    </div>
  </div>
  <div>
    <div class="text-green-400 font-semibold mb-3">The safe approach</div>
    <v-clicks>
    <ul class="space-y-2 text-gray-300">
      <li><span class="text-white">Audit first</span> — document what exists before touching it</li>
      <li><span class="text-white">Map the codebase</span> — ask agent to read and describe modules</li>
      <li><span class="text-white">Write tests first</span> — lock existing behavior before changes</li>
      <li><span class="text-white">Strangler fig pattern</span> — new code alongside old, not replacing</li>
      <li><span class="text-white">Scope strictly</span> — one module, one task at a time</li>
      <li><span class="text-white">Do Not Touch list</span> — explicitly in AGENTS.md</li>
    </ul>
    </v-clicks>
  </div>
</div>

<!--
The danger zone. Agent doesn't know what 'normal' looks like. No tests = no safety net. 'Refactor the codebase' is the most dangerous prompt you can give.
-->

<!--
Danger zone. 'Refactor the codebase' is the most dangerous prompt.
-->

---

# Legacy Architecture — Step 1: Codebase Audit

<div class="mt-6 text-sm">

Audit the codebase before making any changes:

```
Read all files in /app and /routes.
Create ARCHITECTURE_EXISTING.md describing:
- Module list with file paths
- Database tables used per module
- External dependencies and integrations
- Known tech debt (code smells, TODO comments)
Do not modify any files.
```

</div>

<!--
Audit first. Ask the agent to READ and DOCUMENT, not modify. The output is ARCHITECTURE_EXISTING.md — a map of what exists before you change anything.
-->

<!--
Audit first. Agent reads and documents, never modifies.
-->

---

# Legacy Architecture — Step 2: Define AGENTS.md

<div class="mt-6 text-sm">

Set clear boundaries for AI agents on legacy projects:

```markdown
## ⚠️ Legacy Context

This project is being incrementally modernized.

## Do NOT touch

- /app/Legacy/\* — old payment flow, do not modify
- /database/migrations/\* — never edit existing migrations
- /app/Http/Controllers/OldOrderController.php — rewrite in progress

## New code goes in

- /app/Modules/\* — all new features here
- /app/Services/\* — extracted business logic
```

</div>

<!--
Define boundaries explicitly. Do Not Touch list, new code paths, module map. These constraints go in AGENTS.md and apply to every agent session.
-->

<!--
Define boundaries. Do Not Touch list, new code paths.
-->

---

# Legacy Architecture — Step 3: Strangler Fig

<div class="mt-6 text-sm">

New features go in new modules — old code stays untouched:

```bash
# Agent creates new module alongside old code
openspec new feature modernize-product-listing
# Spec explicitly states: "New implementation in /app/Modules/Products,
# old /app/Http/Controllers/ProductController.php stays untouched"
```

<div class="mt-6 border border-green-700 rounded p-4 bg-green-950/20 text-green-300">
  The Strangler Fig pattern: new code wraps around old code. Old code gets replaced module by module — never all at once.
</div>

</div>

<!--
Key points to emphasize on this slide. Connect to the overall workshop narrative: Spec → Architecture → Tasks → Execute → Ship.
-->

<!--
Emphasize key points. Connect to workshop narrative.
-->

---
layout: section
---

# Chapter 10

## Task Management & Context Preservation

<!--
Transition to next section. Give the audience a moment to absorb the chapter title before moving to content.
-->

<!--
Transition. Give audience a moment to absorb the chapter title.
-->

---
layout: quote
---

<div v-click class="border border-gray-700 rounded-lg border-l-4 border-l-blue-400 bg-white/5 max-w-2xl mx-auto p-8">

<div class="text-6xl text-blue-400/20 mb-2">"</div>

<div class="text-2xl text-white font-semibold">
"Small tasks finish. Big tasks drift."
</div>

<div class="text-gray-400 text-lg mt-4">
Atomic tasks preserve context. One task, one session, one commit. Context never gets lost.
</div>

</div>

<!--
The atomic task principle. Context is bounded by task size. Small = safe. Big = drift.
-->

<!--
Atomic task principle. Context bounded by task size.
-->

---

# Why Context Gets Lost (and How to Prevent It)

<div class="grid grid-cols-2 gap-8 mt-6 text-sm">
  <div>
    <div class="text-red-400 font-semibold mb-3">What causes context loss</div>
    <v-clicks>
    <ul class="space-y-2 text-gray-300">
      <li>Long session — agent forgets early decisions</li>
      <li>One giant task instead of atomic tasks</li>
      <li>No written spec — everything in the prompt</li>
      <li>Starting a new session without re-anchoring</li>
      <li>No AGENTS.md — conventions re-invented each time</li>
    </ul>
    </v-clicks>
  </div>
  <div>
    <div class="text-green-400 font-semibold mb-3">How to preserve context</div>
    <v-clicks>
    <ul class="space-y-2 text-gray-300">
      <li>AGENTS.md read at the start of every session</li>
      <li>Each task scoped to 1 feature / 1 module</li>
      <li>Task file includes: goal, files to touch, AC</li>
      <li>Agent writes a summary at end of each task</li>
      <li>Commit after every completed task</li>
    </ul>
    </v-clicks>
  </div>
</div>

<!--
The problem: long sessions, giant tasks, no written spec, no AGENTS.md. The fix: AGENTS.md at session start, atomic tasks, commit after every task.
-->

<!--
Problem: long sessions, giant tasks. Fix: AGENTS.md, atomic tasks.
-->

---

# Example: Atomic Task Template

<div class="mt-6 text-sm">

```markdown
## TASK-07: Implement Product Search API

### Context (always include this block)

Stack: Laravel 11 · PostgreSQL · Redis
Conventions: See AGENTS.md
Module: /app/Modules/Products

### Goal

Add full-text search to GET /api/v1/products?q=

### Files to modify

- app/Modules/Products/Controllers/ProductController.php
- app/Modules/Products/Services/ProductSearchService.php (create)

### Acceptance Criteria

- [ ] Returns results in < 200ms using Postgres full-text index
- [ ] Supports partial match and multi-word queries
- [ ] Returns paginated results (per_page: 20)
- [ ] Test: tests/Feature/ProductSearchTest.php
```

</div>

<!--
Show the TASK-07 template. Context block, goal, files to modify, acceptance criteria. This is what every task should look like before the agent starts.
-->

<!--
TASK-07 template. Context, goal, files, AC.
-->

---

# Generating Tasks from PRD with Claude

<div class="mt-6 text-sm">

**Prompt to generate your TASKS.md:**

```
Given the PRD.md and ARCHITECTURE.md in this project, generate a TASKS.md file.

Rules:
- Each task must be atomic (completable in one agent session, < 2 hours of work)
- Each task must include: ID, title, module, files to modify/create, acceptance criteria
- Tasks must be ordered by dependency (no task depends on an uncompleted task)
- Group tasks by: Setup → Auth → Core Features → Integrations → Polish → Tests
- For each task, include a "Context" block with stack and conventions reference

Output format: Markdown with checkboxes. Each task is a ## heading.
```

<div class="mt-4 border border-blue-700 rounded p-3 bg-blue-950/20 text-blue-300">
  📌 TASKS.md becomes your <strong>project board in text form</strong>. It is also the input to your GitHub Issues generator (see Chapter 12).
</div>

</div>

<!--
The prompt to generate TASKS.md. Show them: you give Claude the PRD and ARCHITECTURE.md, it generates the task list. Review before executing.
-->

<!--
Give Claude PRD + Architecture, get TASKS.md.
-->

---
layout: section
---

# Chapter 11

## Efficient Token Management

<!--
Token management is a practical skill. Every team using AI agents faces this. Show them simple, actionable strategies.
-->

---
layout: quote
---

<div v-click class="border border-gray-700 rounded-lg border-l-4 border-l-yellow-400 bg-white/5 max-w-2xl mx-auto p-8">

<div class="text-6xl text-yellow-400/20 mb-2">"</div>

<div class="text-2xl text-white font-semibold">
"Tokens are not free. They are the currency of agentic coding."
</div>

<div class="text-gray-400 text-lg mt-4">
Every word in your prompt, every file read, every conversation turn costs money and adds latency. Manage tokens like you manage your infrastructure budget.
</div>

</div>

<!--
Let this land. Tokens are real money. The audience may not have thought about this concretely before.
-->

---
layout: center
---

# Where Do Tokens Go?

<div class="mt-6">

<v-clicks>

| Component | Tokens | % of Budget |
|-----------|--------|-------------|
| System Prompt + AGENTS.md | ~8,000 | 32% |
| Tool Definitions | ~2,000 | 8% |
| Conversation History | ~10,000 | 40% |
| File Reads (tool results) | ~4,000 | 16% |
| Your Message | ~500 | 2% |
| Model Output | ~500 | 2% |
| **Total per turn** | **~25,000** | **100%** |

</v-clicks>

</div>

<div class="mt-4 text-sm text-gray-400 text-center">
  <span class="text-yellow-400 font-semibold">Reality check:</span> A 50-turn session can consume <strong>1.25M tokens</strong>. That's ~$0.50-$5.00 per session depending on the model.
</div>

<!--
Walk through the table. Conversation history is the biggest chunk (40%). Every turn adds to it. Long sessions = ballooning costs.
-->

---
layout: center
---

# Token Reduction Strategies

<div class="grid grid-cols-2 gap-4 mt-6 text-sm">
  <div v-click class="border border-gray-700 rounded-lg p-4">
    <div class="text-green-400 font-semibold mb-2">1. Lean AGENTS.md</div>
    <div class="text-gray-400">Every line in AGENTS.md is read every session. Keep it under 300 lines. Remove outdated conventions.</div>
  </div>
  <div v-click class="border border-gray-700 rounded-lg p-4">
    <div class="text-blue-400 font-semibold mb-2">2. Selective File Reads</div>
    <div class="text-gray-400">Don't let the agent read entire directories. Scope file reads to the specific module or function.</div>
  </div>
  <div v-click class="border border-gray-700 rounded-lg p-4">
    <div class="text-yellow-400 font-semibold mb-2">3. Conversation Summarization</div>
    <div class="text-gray-400">After 20+ turns, ask the agent to summarize the conversation. Start a fresh session with the summary.</div>
  </div>
  <div v-click class="border border-gray-700 rounded-lg p-4">
    <div class="text-purple-400 font-semibold mb-2">4. Scoped Task Definitions</div>
    <div class="text-gray-400">Atomic tasks = fewer turns per session. Complete the task, commit, start fresh. Context stays bounded.</div>
  </div>
</div>

<div class="mt-6 text-center text-sm text-gray-400">
  These four strategies together can reduce token usage by <strong class="text-white">40-60%</strong> without sacrificing output quality.
</div>

<!--
Each strategy is concrete. Ask: 'Which are you already doing?' Most teams do none. Highlight the 40-60% savings.
-->

---
layout: center
---

# Context Window Discipline

<div class="mt-6">

<v-clicks>

| Strategy | Tokens | Quality | When to Use |
|----------|--------|---------|-------------|
| **Full Context** | 25K/turn | Highest | Critical features, complex refactors |
| **Summarized** | 8K/turn | Good | Ongoing work, continue after break |
| **Fresh Session** | 5K/turn | Baseline | Simple tasks, bug fixes, new features |

</v-clicks>

</div>

<div class="mt-6 text-sm text-gray-400">
  <div class="text-yellow-400 font-semibold mb-2">The Discipline:</div>
  <v-clicks>
  <ul class="space-y-1">
    <li><span class="text-white">Summarize</span> at natural breakpoints (feature complete, end of day)</li>
    <li><span class="text-white">Reset</span> between unrelated tasks — don't carry baggage across features</li>
    <li><span class="text-white">Full context</span> only when the task genuinely needs all prior decisions</li>
  </ul>
  </v-clicks>
</div>

<div class="mt-4 text-center text-sm text-gray-400">
  <strong class="text-white">Rule of thumb:</strong> If the agent doesn't need to know it, don't put it in the context window.
</div>

<!--
The comparison table makes it concrete. Full context = expensive but complete. Summarized = sweet spot. Fresh = cheapest. Teach them to choose based on the task.
-->


---
layout: section
---

# Chapter 12

## Project Management with GitHub Projects + CLI

<!--
Transition to next section. Give the audience a moment to absorb the chapter title before moving to content.
-->

<!--
Transition. Give audience a moment to absorb the chapter title.
-->

---
layout: quote
---

<div v-click class="border border-gray-700 rounded-lg border-l-4 border-l-blue-400 bg-white/5 max-w-2xl mx-auto p-8">

<div class="text-6xl text-blue-400/20 mb-2">"</div>

<div class="text-2xl text-white font-semibold">
"Automate the scaffolding. Own the architecture."
</div>

<div class="text-gray-400 text-lg mt-4">
GitHub CLI turns your TASKS.md into a project board. PMs stop writing issues manually.
</div>

</div>

<!--
PMs: you don't write issues. You define the TASKS.md, and the CLI automates the rest. Focus on architecture, not ticket creation.
-->

<!--
PMs: you define TASKS.md, CLI automates the rest.
-->

---

# From TASKS.md to GitHub Projects

<div class="text-sm mt-6">

<div class="text-green-400 font-semibold mb-3">The PM Workflow</div>
<v-clicks>
<ol class="space-y-2 text-gray-300">
  <li><span class="text-white">1.</span> Claude generates TASKS.md from PRD</li>
  <li><span class="text-white">2.</span> PM reviews and approves task list</li>
  <li><span class="text-white">3.</span> GitHub CLI converts tasks to issues</li>
  <li><span class="text-white">4.</span> Issues added to GitHub Project board</li>
  <li><span class="text-white">5.</span> Developer picks task → agent executes</li>
  <li><span class="text-white">6.</span> PR links to issue → auto-close on merge</li>
</ol>
</v-clicks>
<div class="mt-4 border border-green-700 rounded p-3 bg-green-950/20 text-green-300 text-xs">
  PMs never need to write issues manually. Developers get atomic, well-scoped tasks. Everyone stays aligned.
</div>

</div>

<!--
This is for the PMs in the room. Show them they don't need to write issues manually anymore. The agent generates TASKS.md, CLI converts to GitHub Issues.
-->

<!--
For the PMs. They don't need to write issues manually anymore.
-->

---

# GitHub CLI Commands

<div class="text-sm mt-6">

<div class="text-blue-400 font-semibold mb-3">GitHub CLI — Create & Manage Issues from TASKS.md</div>

```bash
# Create an issue from task
gh issue create \
  --title "TASK-07: Implement Product Search API" \
  --body "$(cat tasks/task-07.md)" \
  --label "backend,feature" \
  --assignee @username \
  --project "Sprint 1"

# Create a project board
gh project create --title "Money Control v1" \
  --owner your-org

# Add issue to project
gh project item-add  \
  --owner your-org \
  --url

# List project items
gh project item-list
```

</div>

<!--
Key points to emphasize on this slide. Connect to the overall workshop narrative: Spec → Architecture → Tasks → Execute → Ship.
-->

<!--
Emphasize key points. Connect to workshop narrative.
-->

---

# Automating Issue Creation — Task Mapping

<div class="mt-4 text-sm">

Ask Claude to generate this script alongside TASKS.md:

```bash
#!/bin/bash
# create-github-issues.sh
# Auto-generated from TASKS.md — run once to populate GitHub Projects

PROJECT_ID="your-project-id"
OWNER="your-org"

declare -A TASKS=(
  ["TASK-01"]="Project Setup and Monorepo Configuration|setup,devops"
  ["TASK-02"]="Database Schema and Initial Migrations|backend,database"
  ["TASK-03"]="Auth Module — Register and Login APIs|backend,auth"
  ["TASK-04"]="JWT Middleware and Protected Routes|backend,auth"
  ["TASK-05"]="Auth Screens — React Native|mobile,auth"
)
```

</div>

<!--
This is for the PMs in the room. Show them they don't need to write issues manually anymore. The agent generates TASKS.md, CLI converts to GitHub Issues.
-->

<!--
For the PMs. They don't need to write issues manually anymore.
-->

---

# Automating Issue Creation — Loop Logic

<div class="mt-4 text-sm">

```bash
for TASK_ID in "${!TASKS[@]}"; do
  IFS='|' read -r TITLE LABELS <<< "${TASKS[$TASK_ID]}"
  ISSUE_URL=$(gh issue create \
    --title "$TASK_ID: $TITLE" \
    --body "$(cat .openspec/specs/$TASK_ID.md 2>/dev/null || echo 'See TASKS.md')" \
    --label "$LABELS" \
    --json url --jq .url)
  gh project item-add $PROJECT_ID --owner $OWNER --url $ISSUE_URL
  echo "Created: $TASK_ID -> $ISSUE_URL"
done
```

<div class="mt-4 border border-green-700 rounded p-3 bg-green-950/20 text-green-300 text-sm">
  Script iterates over all tasks, creates GitHub Issues via CLI, and adds them to your project board automatically.
</div>

</div>

<!--
The loop that creates all issues. Iterates over TASKS array, creates gh issues, adds to project. One command populates the entire sprint board.
-->

<!--
One command populates the entire sprint board.
-->

---
layout: section
---

# Chapter 13

## Anti-Patterns

### What Breaks Teams Using Agentic Coding

<!--
Transition to next section. Give the audience a moment to absorb the chapter title before moving to content.
-->

<!--
Transition. Give audience a moment to absorb the chapter title.
-->

---
layout: quote
---

<div v-click class="border border-gray-700 rounded-lg border-l-4 border-l-blue-400 bg-white/5 max-w-2xl mx-auto p-8">

<div class="text-6xl text-blue-400/20 mb-2">"</div>

<div class="text-2xl text-white font-semibold">
"Speed without discipline is not engineering."
</div>

<div class="text-gray-400 text-lg mt-4">
AI coding agents make development 10× faster. Without process, that speed produces broken code, lost context, and runaway cost.
</div>

</div>

<!--
The core warning of the workshop. Speed without process = chaos. Process without speed = bureaucracy. Find the balance.
-->

<!--
Core warning: speed without process = chaos.
-->

---

# Anti-Patterns to Avoid (1/2)

<div class="grid grid-cols-1 gap-4 mt-6 text-sm">
  <div v-click class="border border-red-800 rounded-lg p-4 bg-red-950/10">
    <div class="text-red-400 font-semibold mb-2">❌ "One Giant Task"</div>
    <div class="text-gray-400">"Build the entire auth system" → agent loses context halfway, produces inconsistent code, impossible to review</div>
    <div class="text-green-400 mt-2 text-xs">✅ Break into: schema → service → controller → middleware → tests</div>
  </div>
  <div v-click class="border border-red-800 rounded-lg p-4 bg-red-950/10">
    <div class="text-red-400 font-semibold mb-2">❌ No AGENTS.md</div>
    <div class="text-gray-400">Agent re-invents conventions every session. Tab vs spaces. Snake vs camel. Response formats drift across modules.</div>
    <div class="text-green-400 mt-2 text-xs">✅ AGENTS.md is non-negotiable. Write it before the first task.</div>
  </div>
  <div v-click class="border border-red-800 rounded-lg p-4 bg-red-950/10">
    <div class="text-red-400 font-semibold mb-2">❌ Not Reviewing Generated Code</div>
    <div class="text-gray-400">Agent output is a first draft. Trusting it blindly in production leads to security holes, N+1 queries, and missed edge cases.</div>
    <div class="text-green-400 mt-2 text-xs">✅ Every PR is reviewed. Spec defines acceptance criteria. Tests must pass.</div>
  </div>
</div>

<!--
This chapter is crowd favorite — everyone recognizes at least one anti-pattern they've committed. Use a conversational tone. Ask: 'Which of these have you done?'
-->

<!--
Crowd favorite. Ask: 'Which of these have you done?'
-->

---

# Anti-Patterns to Avoid (2/2)

<div class="grid grid-cols-1 gap-4 mt-6 text-sm">
  <div v-click class="border border-red-800 rounded-lg p-4 bg-red-950/10">
    <div class="text-red-400 font-semibold mb-2">❌ Vibe Coding a Legacy Project</div>
    <div class="text-gray-400">"Refactor the payments module" without constraints. Agent breaks things it doesn't understand. No tests catch it.</div>
    <div class="text-green-400 mt-2 text-xs">✅ Audit → Do Not Touch list → Strangler Fig → tests first.</div>
  </div>
  <div v-click class="border border-red-800 rounded-lg p-4 bg-red-950/10">
    <div class="text-red-400 font-semibold mb-2">❌ No Spec Before Coding</div>
    <div class="text-gray-400">Jumping straight to prompts without a spec means the agent defines the feature. You accept whatever it ships.</div>
    <div class="text-green-400 mt-2 text-xs">✅ Spec defines the feature. Agent implements. Always.</div>
  </div>
  <div v-click class="border border-red-800 rounded-lg p-4 bg-red-950/10">
    <div class="text-red-400 font-semibold mb-2">❌ Ignoring Failed Tests</div>
    <div class="text-gray-400">"Tests can be fixed later." Agentic sessions compound on broken foundations. Technical debt multiplies fast.</div>
    <div class="text-green-400 mt-2 text-xs">✅ Failing tests block the next task. No exceptions.</div>
  </div>
</div>

<!--
This chapter is crowd favorite — everyone recognizes at least one anti-pattern they've committed. Use a conversational tone. Ask: 'Which of these have you done?'
-->

<!--
Crowd favorite. Ask: 'Which of these have you done?'
-->

---

# More Anti-Patterns

<div class="grid grid-cols-2 gap-4 mt-6 text-sm">
  <div v-click class="border border-red-800 rounded-lg p-4 bg-red-950/10">
    <div class="text-red-400 font-semibold mb-2">❌ Using Agent as a Search Engine</div>
    <div class="text-gray-400">"How do I implement X?" — use docs/search for research. Agent sessions are for execution, not learning.</div>
    <div class="text-green-400 mt-2 text-xs">✅ Research separately. Come to agent with a spec, not a question.</div>
  </div>
  <div v-click class="border border-red-800 rounded-lg p-4 bg-red-950/10">
    <div class="text-red-400 font-semibold mb-2">❌ No Commit Discipline</div>
    <div class="text-gray-400">Not committing after each completed task. One bad session corrupts 10 tasks worth of work with no clean rollback.</div>
    <div class="text-green-400 mt-2 text-xs">✅ Commit after every completed task. Hooks can auto-commit on task close.</div>
  </div>
  <div v-click class="border border-red-800 rounded-lg p-4 bg-red-950/10">
    <div class="text-red-400 font-semibold mb-2">❌ Outdated AGENTS.md</div>
    <div class="text-gray-400">Codebase evolved, AGENTS.md didn't. Agent writes code against stale conventions or touches deprecated paths.</div>
    <div class="text-green-400 mt-2 text-xs">✅ AGENTS.md is a living document. Update it every sprint.</div>
  </div>
  <div v-click class="border border-red-800 rounded-lg p-4 bg-red-950/10">
    <div class="text-red-400 font-semibold mb-2">❌ Skipping Task Decomposition for PMs</div>
    <div class="text-gray-400">PMs assigning "Build checkout" instead of 12 atomic tasks. Agents can't estimate or parallelize vague work.</div>
    <div class="text-green-400 mt-2 text-xs">✅ PM + Claude generate TASKS.md together. PM owns approval, not authorship.</div>
  </div>
</div>

<!--
This chapter is crowd favorite — everyone recognizes at least one anti-pattern they've committed. Use a conversational tone. Ask: 'Which of these have you done?'
-->

<!--
Crowd favorite. Ask: 'Which of these have you done?'
-->

---
layout: section
---

# Chapter 14

## Live Build

### You Choose — We Ship

<!--
Transition to next section. Give the audience a moment to absorb the chapter title before moving to content.
-->

<!--
Transition. Give audience a moment to absorb the chapter title.
-->

---
layout: quote
---

<div v-click class="border border-gray-700 rounded-lg border-l-4 border-l-blue-400 bg-white/5 max-w-2xl mx-auto p-8">

<div class="text-6xl text-blue-400/20 mb-2">"</div>

<div class="text-2xl text-white font-semibold">
"A working demo is worth a thousand slides."
</div>

<div class="text-gray-400 text-lg mt-4">
Watch the full pipeline execute in real time — from idea to deployed feature.
</div>

</div>

<!--
Actions speak louder. The live build proves the methodology works. Don't just talk about it — show it.
-->

<!--
Actions speak louder. The live build proves the methodology.
-->

---
layout: center
---

# 🎯 Live Build Session

<div class="text-center mt-8">
  <div class="text-2xl text-gray-300 mb-6">
    Suggest an application idea.<br/>We will build it — live — using the full workflow.
  </div>

  <div class="grid grid-cols-3 gap-4 text-sm mt-8">
    <div v-click class="border border-gray-700 rounded-lg p-4">
      <div class="text-gray-400 mb-2">Step 1</div>
      <div class="text-white font-semibold">Pick the Idea</div>
      <div class="text-gray-400 text-xs mt-1">Audience votes on what to build</div>
    </div>
    <div v-click class="border border-gray-700 rounded-lg p-4">
      <div class="text-gray-400 mb-2">Step 2</div>
      <div class="text-white font-semibold">Build the Spec</div>
      <div class="text-gray-400 text-xs mt-1">PRD → Architecture → AGENTS.md → Tasks</div>
    </div>
    <div v-click class="border border-gray-700 rounded-lg p-4">
      <div class="text-gray-400 mb-2">Step 3</div>
      <div class="text-white font-semibold">Execute with Agent</div>
      <div class="text-gray-400 text-xs mt-1">Claude Code / OpenCode live execution</div>
    </div>
  </div>

  <div class="mt-8 border border-green-700 rounded-lg p-4 bg-green-950/20 text-green-300">
    Goal: Show the full pipeline — not the AI writing code,<br/>
    but <strong>you controlling what it builds and why.</strong>
  </div>
</div>

<!--
Build energy! This is the climax of the workshop. Ask the audience to suggest app ideas. Pick one, then execute the full pipeline live. Be transparent about what's happening.
-->

<!--
Build energy! Ask audience for app ideas. Pick one demoable in 10-15 min.
-->

---
layout: center
---

# The Live Build Checklist

<div class="text-left max-w-lg mx-auto mt-6 text-sm space-y-3">
  <div class="flex items-center gap-3"><span class="text-gray-500">☐</span><span>Idea selected from audience</span></div>
  <div class="flex items-center gap-3"><span class="text-gray-500">☐</span><span>PRD generated with Claude in 5 minutes</span></div>
  <div class="flex items-center gap-3"><span class="text-gray-500">☐</span><span>ARCHITECTURE.md written</span></div>
  <div class="flex items-center gap-3"><span class="text-gray-500">☐</span><span>AGENTS.md initialized</span></div>
  <div class="flex items-center gap-3"><span class="text-gray-500">☐</span><span>TASKS.md generated and reviewed</span></div>
  <div class="flex items-center gap-3"><span class="text-gray-500">☐</span><span>OpenSpec spec written for Task 01</span></div>
  <div class="flex items-center gap-3"><span class="text-gray-500">☐</span><span>Claude Code executes Task 01</span></div>
  <div class="flex items-center gap-3"><span class="text-gray-500">☐</span><span>Tests pass, commit made</span></div>
  <div class="flex items-center gap-3"><span class="text-gray-500">☐</span><span>GitHub Issue created via CLI</span></div>
  <div class="flex items-center gap-3"><span class="text-gray-500">☐</span><span>Task marked done on GitHub Projects</span></div>
</div>

<!--
Build energy! This is the climax of the workshop. Ask the audience to suggest app ideas. Pick one, then execute the full pipeline live. Be transparent about what's happening.
-->

<!--
Build energy! Ask audience for app ideas. Pick one demoable in 10-15 min.
-->

---
layout: section
---

# Chapter 15

## The Full Workflow — Summary

<!--
Transition to next section. Give the audience a moment to absorb the chapter title before moving to content.
-->

<!--
Transition. Give audience a moment to absorb the chapter title.
-->

---
layout: quote
---

<div v-click class="border border-gray-700 rounded-lg border-l-4 border-l-blue-400 bg-white/5 max-w-2xl mx-auto p-8">

<div class="text-6xl text-blue-400/20 mb-2">"</div>

<div class="text-2xl text-white font-semibold">
"The process is the product."
</div>

<div class="text-gray-400 text-lg mt-4">
A repeatable workflow outlasts any single tool. Ship faster, every time, without cutting corners.
</div>

</div>

<!--
The closing thought. Tools change. Models improve. The PROCESS is what compounds.
-->

<!--
Closing thought. Tools change. Process compounds.
-->

---

# New Project: Plan Phase

```
1. IDEA
   └─▶ Brief with PM + Tech Lead (30 min)

2. PRD.md
   └─▶ Claude generates draft → Team reviews → Approved

3. ARCHITECTURE.md
   └─▶ Tech Lead designs system → Claude validates → Committed

4. AGENTS.md + CLAUDE.md
   └─▶ Conventions, stack, do-not-touch zones → Committed to root

5. .openspec/config.yml
   └─▶ OpenSpec initialized with stack config

6. TASKS.md
   └─▶ Claude generates atomic tasks from PRD → PM approves
```

<!--
Steps 1-6: the plan phase. Everything BEFORE the first line of code. PRD → Architecture → AGENTS.md → Config → TASKS.md. This is the setup that makes execution predictable.
-->

<!--
Steps 1-6: plan phase. Everything before first line of code.
-->

---

# New Project: Execute & Ship

```
7. GitHub Issues + Project Board
   └─▶ create-github-issues.sh runs → Board populated

8. Development Sprint
   └─▶ Developer picks task
       → openspec new feature <name>
       → Agent reads spec + AGENTS.md
       → Executes, runs tests
       → Commit + PR
       → Code review → Merge
       → Issue auto-closed

9. SHIP 🚀
```

<!--
Steps 7-9: execute and ship. GitHub Issues → Agent execution → Commit → PR → Review → Merge → Deploy. The rhythm of development.
-->

<!--
Steps 7-9: execute and ship. The development rhythm.
-->

---

# Tools Summary

<div class="grid grid-cols-2 gap-6 mt-6 text-sm">
  <div>
    <div class="text-green-400 font-semibold mb-3">🤖 Agentic Coding Tools</div>
    <v-clicks>
    <ul class="space-y-2 text-gray-300">
      <li><span class="text-white">Claude Code</span> — claude.ai/code · Anthropic's agent</li>
      <li><span class="text-white">OpenCode</span> — opencode.ai · Open-source alternative</li>
      <li><span class="text-white">OpenSpec</span> — spec-driven workflow layer</li>
    </ul>
    </v-clicks>
    <div class="text-blue-400 font-semibold mb-3 mt-4">📋 Context Files</div>
    <v-clicks>
    <ul class="space-y-2 text-gray-300">
      <li><span class="text-white">AGENTS.md</span> — universal agent context</li>
      <li><span class="text-white">CLAUDE.md</span> — Claude Code specific</li>
      <li><span class="text-white">PRD.md</span> — product requirements</li>
      <li><span class="text-white">ARCHITECTURE.md</span> — system design</li>
      <li><span class="text-white">TASKS.md</span> — atomic task list</li>
    </ul>
    </v-clicks>
  </div>
  <div>
    <div class="text-yellow-400 font-semibold mb-3">🛠️ Infrastructure</div>
    <v-clicks>
    <ul class="space-y-2 text-gray-300">
      <li><span class="text-white">GitHub Projects</span> — visual board</li>
      <li><span class="text-white">GitHub CLI (gh)</span> — issue automation</li>
      <li><span class="text-white">MCP Servers</span> — postgres, github, fetch</li>
      <li><span class="text-white">Claude Hooks</span> — lint, test on save</li>
    </ul>
    </v-clicks>
    <div class="text-purple-400 font-semibold mb-3 mt-4">📚 Resources</div>
    <v-clicks>
    <ul class="space-y-2 text-gray-300">
      <li>docs.anthropic.com/claude-code</li>
      <li>opencode.ai/docs</li>
      <li>openspec.dev/docs</li>
      <li>cli.github.com/manual</li>
      <li>modelcontextprotocol.io</li>
    </ul>
    </v-clicks>
  </div>
</div>

<!--
Reference slide. They can screenshot this. Agentic tools, context files, infrastructure, resources with URLs. The workshop toolbox.
-->

<!--
Reference slide. They can screenshot this.
-->

---
layout: center
---

# Key Takeaways

<div class="grid grid-cols-2 gap-6 mt-8 text-sm max-w-2xl mx-auto">
  <div v-click class="text-center p-4 border border-gray-700 rounded-lg">
    <div class="text-3xl mb-2">📄</div>
    <div class="text-white font-semibold">Spec First, Always</div>
    <div class="text-gray-400 mt-1 text-xs">No spec = vibe coding in disguise. Every feature starts as a spec file.</div>
  </div>
  <div v-click class="text-center p-4 border border-gray-700 rounded-lg">
    <div class="text-3xl mb-2">🗂️</div>
    <div class="text-white font-semibold">Context is Infrastructure</div>
    <div class="text-gray-400 mt-1 text-xs">AGENTS.md is as important as your package.json. Treat it that way.</div>
  </div>
  <div v-click class="text-center p-4 border border-gray-700 rounded-lg">
    <div class="text-3xl mb-2">⚛️</div>
    <div class="text-white font-semibold">Atomic Tasks Win</div>
    <div class="text-gray-400 mt-1 text-xs">One task, one session, one commit. Context never gets lost.</div>
  </div>
  <div v-click class="text-center p-4 border border-gray-700 rounded-lg">
    <div class="text-3xl mb-2">🔍</div>
    <div class="text-white font-semibold">You Own Every Decision</div>
    <div class="text-gray-400 mt-1 text-xs">AI executes. You architect, review, and ship.</div>
  </div>
</div>

<!--
The four pillars. Each one is a chapter in the workshop. Ask them to remember just these four things if they forget everything else.
-->

<!--
Four pillars. Ask them to remember these four things.
-->

---
layout: center
class: text-center
---

# Q&A

<div class="text-xl text-gray-400 mt-6 mb-12">
  Ask anything — architecture, workflow, tools, legacy projects, team adoption.
</div>

<div class="grid grid-cols-3 gap-4 text-sm text-left max-w-2xl mx-auto">
  <div v-click class="border border-gray-700 rounded p-3">
    <div class="text-gray-400 text-xs mb-1">Slides & Resources</div>
    <div class="text-white">github.com/coder71</div>
  </div>
  <div v-click class="border border-gray-700 rounded p-3">
    <div class="text-gray-400 text-xs mb-1">Presenter</div>
    <div class="text-white">Owhab · Coder71 Limited</div>
  </div>
  <div v-click class="border border-gray-700 rounded p-3">
    <div class="text-gray-400 text-xs mb-1">Workshop Repo</div>
    <div class="text-white">Shared after session</div>
  </div>
</div>

<div class="mt-12 text-gray-500 text-sm">
  Spec to Ship — Agentic Software Engineering Workshop · Coder71 Limited
</div>

<!--
Open floor. Common questions: team adoption, security, CI/CD integration.
-->
