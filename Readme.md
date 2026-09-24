# XenoSkill

**XenoSkill** is a phase-gated SDLC layer for AI that enables long-horizon project execution by externalizing memory beyond LLM context limits.

It transforms stateless AI into a structured, reliable execution engine for multi-phase software development.

---

##  Install (One-Line Setup)

### 🪟 Windows (PowerShell)

```
irm https://raw.githubusercontent.com/saurabhgayali/XenoSkill/refs/heads/master/init.ps1 | iex
```

### 🐧 Linux / macOS

```
curl -sSL https://raw.githubusercontent.com/saurabhgayali/XenoSkill/refs/heads/master/init.sh | bash
```

---

## What XenoSkill Does

* Creates a structured SDLC workspace:

  * `info/` → planning & architecture
  * `status/` → execution tracking
  * `.ai/` → AI behavior rules
  * `exclude/` → ignored context space

* Injects a **phase-driven execution model**

* Maintains **persistent project memory outside AI context**

* Prevents scope drift using controlled suggestion tracking

* Enables **multi-session, long-horizon development**

---

## ⚙️ How It Works

1. Run the install command
2. XenoSkill initializes your project structure
3. Open:

```
info/INIT_PROMPT.md
```

4. Paste it into your AI (Copilot / Claude / ChatGPT)
5. AI will:

   * Generate `roadmap.md` and `architecture.md`
   * Break work into phases and tasks
   * Execute development step-by-step

---

## Project Structure

```
project/
│
├── info/
│   ├── theory.md
│   ├── INIT_PROMPT.md
│   ├── roadmap.md
│   ├── architecture.md
│
├── status/
│   ├── status.md
│   ├── suggest.md
│   ├── phase_1.md
│   ├── phase_2.md
│
├── .ai/
│   ├── AI_RULES.md
│
├── src/ OR XenoPad/   ← application code
│
├── exclude/
├── builder/
├── xenoskill-finalize.sh
├── xenoskill-finalize.ps1
└── .gitignore
```

---

## Execution Model

* Development is divided into **phases**
* Each phase contains **tasks**
* AI must:

  * Follow roadmap strictly
  * Update `status/status.md`
  * Create `phase_n.md` files
  * Log ideas in `status/suggest.md`
  * Suggest commits after each phase

---

## Core Principles

### External Memory

All state is stored in files, not in AI context.

### Phase-Gated Execution

Work progresses in controlled steps.

### Drift Control

Suggestions are isolated from execution.

### Session Independence

Projects can resume anytime without losing direction.

---

## Finalizing Your Project

Once development is complete:

### Linux / macOS

```
bash xenoskill-finalize.sh
```

### Windows

```
.\xenoskill-finalize.ps1
```

This will:

* Archive AI execution layers (`status/`, `.ai/`)
* Clean workspace
* Leave only:

  * Source code
  * Documentation

---

## ❗ Not an Agent

XenoSkill does **not** automate development.

It defines a **structured execution system** that any AI can follow:

* GitHub Copilot
* Claude
* Codex

---

## Philosophy

LLMs forget.
Software projects don’t.

**XenoSkill bridges that gap.**

---

## Tagline

**XenoSkill — Make AI remember what it builds.**

---


# Add Optional Parsec Integration to XenoSkill

Add an optional integration for **Parsec** (DaseinLabs/parsec) to XenoSkill.

The integration must be completely optional. XenoSkill must remain fully functional without Parsec.

## Objective

XenoSkill manages the **project state, development phases, constraints, decisions, and workflow**.

Parsec can optionally optimize the **context presented to the AI coding agent**.

Treat them as complementary systems:

```text
XenoSkill
    ↓
Authoritative project state
    ↓
Relevant context
    ↓
Parsec (optional)
    ↓
Optimized context
    ↓
AI coding agent
```

Do not redesign XenoSkill around Parsec or make Parsec a required dependency.

---

## Responsibility Boundary

### XenoSkill is authoritative for

* Current project phase
* Current task
* Phase objectives
* Project requirements
* Architectural decisions
* Explicit constraints
* Mandatory files
* Acceptance criteria
* Verification requirements
* Unresolved issues
* Project status

### Parsec is responsible only for context optimization

Where supported, Parsec may help:

* select relevant context
* reduce redundant context
* compress historical information
* reduce unnecessary context size
* prioritize information useful to the current task

Parsec must **never override XenoSkill's authoritative project state**.

---

# Detecting Parsec

When starting a task, determine whether Parsec is available in the current environment.

Possible indicators include:

* Parsec installation
* Parsec CLI
* Parsec-supported agent integration
* Parsec configuration
* documented project-level Parsec integration

Do not assume Parsec is installed merely because the integration documentation exists.

If Parsec is unavailable, continue the normal XenoSkill workflow without interruption.

Do not automatically install Parsec unless the user explicitly requests installation.

---

# When to Suggest Parsec

If Parsec is not available, XenoSkill may **suggest it** when context optimization could materially benefit the current task.

Consider suggesting Parsec when one or more of these conditions apply:

* The project has accumulated substantial AI-development history.
* The current task requires many project files.
* Previous phases contain significant historical context.
* Agent transcripts or tool results are becoming large.
* The project has many architectural decisions.
* The agent repeatedly needs to process large amounts of historical information.
* Context-window pressure is becoming apparent.
* The same project is being developed across many AI sessions.
* Context selection itself is becoming a significant part of the workflow.

Do **not** suggest Parsec merely because it exists.

For a small task with a small context, continue normally.

### Suggestion format

When appropriate, briefly tell the user:

> This project may benefit from Parsec for context optimization because the current task involves substantial project history/context. XenoSkill can continue without it. If Parsec is installed, I can use it as an optional context-optimization layer.

Do not repeatedly suggest it after the user declines.

---

# When Parsec Is Available

If Parsec is installed and usable:

1. Follow XenoSkill's current phase.
2. Read all mandatory XenoSkill context.
3. Determine the information required for the current task.
4. Use Parsec to optimize the non-mandatory context where appropriate.
5. Provide the optimized context to the coding agent.
6. Perform the task according to XenoSkill's phase rules.
7. Verify the result using XenoSkill's acceptance criteria.
8. Update XenoSkill project state normally.

Conceptually:

```text
XenoSkill
    ↓
Determine authoritative context
    ↓
Protect mandatory context
    ↓
Parsec
    ↓
Optimize optional context
    ↓
AI agent
    ↓
Implementation
    ↓
Verification
    ↓
XenoSkill status/state update
```

---

# Context That Must Never Be Removed

Parsec must not remove or suppress:

* Current XenoSkill instructions
* Current phase definition
* Current task requirements
* Explicit project constraints
* Mandatory architectural decisions
* Acceptance criteria
* Required verification procedures
* Known unresolved blockers
* User instructions relevant to the current task
* Security or privacy constraints
* Information explicitly marked as mandatory

If Parsec cannot guarantee preservation of such information, do not use it for that portion of the context.

---

# Historical Context

Historical information may be optimized more aggressively.

For example:

```text
Current phase
    → retain in full

Current architecture
    → retain relevant sections

Current source files
    → prioritize relevant files

Recent decisions
    → retain when relevant

Old decisions
    → summarize or retrieve when relevant

Completed phases
    → normally exclude unless relevant

Old agent transcripts
    → strongly optimize or omit unless relevant
```

However, an old decision marked as authoritative must still be preserved or explicitly retrieved.

---

# Important Rule: Context Optimization ≠ Project Memory Deletion

Parsec's optimization must only affect what is presented to the model for the current task.

It must **not delete project knowledge**.

For example:

```text
Project memory:
    phase_01.md
    phase_02.md
    phase_03.md
    architecture.md
    decisions/
```

may remain intact while Parsec produces:

```text
Current model context:
    phase_03.md
    relevant architecture section
    relevant decision
    relevant source files
```

The original project state remains under XenoSkill's control.

---

# If Parsec Fails

If Parsec is installed but:

* cannot be invoked
* produces an error
* is incompatible with the current agent
* times out
* produces unusable context
* cannot guarantee required context preservation

then:

1. Do not block the development task.
2. Fall back to normal XenoSkill context handling.
3. Report the issue briefly if it materially affects the task.
4. Do not repeatedly retry a failing integration.

---

# Do Not Create a Hard Dependency

XenoSkill must work normally in all of these configurations:

```text
XenoSkill only
```

```text
XenoSkill + Parsec
```

```text
XenoSkill + another context optimizer
```

The Parsec integration must therefore be modular and optional.

---

# Recommended Integration Structure

If appropriate for the existing XenoSkill architecture, use a structure similar to:

```text
.xenoskill/
├── instructions/
├── phases/
├── decisions/
├── status/
└── integrations/
    └── parsec.md
```

The exact directory structure should follow the existing XenoSkill architecture rather than being imposed unnecessarily.

The Parsec integration document should define only the interaction between XenoSkill and Parsec. It must not duplicate the core XenoSkill workflow.

---

# General Principle

Maintain this separation:

```text
XenoSkill
"What is true about this project?"
"What phase are we in?"
"What must happen?"
"What constraints apply?"

Parsec
"What part of that information should the model see right now?"

AI Coding Agent
"What implementation should I perform?"

Tests / Verification
"Did the implementation actually satisfy the requirements?"
```

The combination should improve long-running AI-assisted development without changing XenoSkill's core behavior.

## Implementation Requirement

Before modifying XenoSkill, inspect the existing project architecture and determine:

1. Where integration instructions currently belong.
2. How optional integrations are currently represented.
3. How XenoSkill detects external tools, if it already has such a mechanism.
4. Whether Parsec can actually be invoked by the supported coding agents in the current implementation.
5. Whether the proposed integration requires code or only instructions.

Do not invent Parsec commands, APIs, CLI arguments, or capabilities. Verify the currently available Parsec interface before implementing executable integration.

If executable integration is not currently possible, implement the **instructional integration and detection/suggestion mechanism only**, leaving a clean extension point for future direct integration.




---

## License

![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)

Copyright © 2026 Saurabh Gayali

This project is licensed under the Apache License, Version 2.0.

You may use, modify, and distribute this software in accordance with the License.

Full license text:
https://www.apache.org/licenses/LICENSE-2.0
