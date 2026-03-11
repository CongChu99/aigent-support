# AI Development Framework — Scaffold Implementation Plan

> **For agentic workers:** REQUIRED: Use superpowers:subagent-driven-development (if subagents available) or superpowers:executing-plans to implement this plan. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Scaffold the complete AI Development Framework directory structure with all files defined in the design spec.

**Architecture:** Language-agnostic template scaffold — all files are markdown or YAML. No application code. Each file provides instructions, definitions, or metadata for Claude and other AI tools to read. The `.ai/` directory is the core; root config files wire it into Claude Code and other tools.

**Tech Stack:** Markdown, YAML, Git

**Spec:** `docs/specs/2026-03-11-ai-framework-design.md`

---

## Chunk 1: Root Structure + Config Files

### Task 1: Create directory skeleton

**Files:**
- Create: all directories listed below

- [ ] **Step 1: Create all directories**

```bash
mkdir -p .ai/skills .ai/agents .ai/workflows .ai/planner .ai/orchestrator \
         .ai/memory .ai/context .ai/policies .ai/templates .ai/artifacts \
         .ai/prompts .ai/tools \
         .claude/commands \
         docs/guides docs/architecture docs/plans \
         src tests
```

- [ ] **Step 2: Add .gitkeep to empty leaf dirs**

```bash
touch src/.gitkeep tests/.gitkeep docs/architecture/.gitkeep
```

- [ ] **Step 3: Verify structure**

```bash
find . -not -path './.git/*' -type d | sort
```

Expected: all directories above present.

- [ ] **Step 4: Commit**

```bash
git add -A
git commit -m "scaffold: create base directory structure"
```

---

### Task 2: Update README.md

**Files:**
- Modify: `README.md`

- [ ] **Step 1: Replace README content**

```markdown
# aigent-support

AI Development Framework — a reusable, language-agnostic template for
AI-assisted software development using the Superpowers workflow.

## Quick Start

1. Clone this template
2. Fill in `.ai/context/project.md` with your project details
3. Open Claude Code and run `/workflow project-development`

## Structure

| Directory | Purpose |
|-----------|---------|
| `.ai/skills/` | Reusable AI skill instructions |
| `.ai/agents/` | Agent role definitions |
| `.ai/workflows/` | Multi-step development workflows |
| `.ai/planner/` | Task decomposition system |
| `.ai/orchestrator/` | Workflow execution coordinator |
| `.ai/memory/` | Persistent project knowledge |
| `.ai/context/` | Session and project context |
| `.ai/policies/` | Coding and architectural standards |
| `.ai/templates/` | Document scaffolds |
| `.ai/artifacts/` | Generated output registry |
| `.ai/prompts/` | Reusable prompt fragments |
| `.ai/tools/` | Optional integrations |

## Documentation

- `docs/guides/getting-started.md` — setup and first workflow
- `docs/guides/framework-overview.md` — full framework reference
- `docs/specs/` — AI-generated specifications
- `docs/plans/` — AI-generated implementation plans

## Tool Compatibility

Works with Claude Code, Cursor, Antigravity, and any AI tool
that reads markdown instruction files.
```

- [ ] **Step 2: Verify file**

```bash
cat README.md
```

- [ ] **Step 3: Commit**

```bash
git add README.md
git commit -m "docs: update README with framework overview"
```

---

### Task 3: Write CLAUDE.md

**Files:**
- Create: `CLAUDE.md`

- [ ] **Step 1: Create CLAUDE.md**

```markdown
# Claude Code Instructions

## Framework
This project uses the AI Development Framework. Read `.ai/registry.md` first.

## Session Start Protocol
Run these steps at the start of every session, in order:
1. Read `.ai/registry.md` — know available skills, agents, workflows
2. Read `.ai/context/system.md` — load framework rules
3. Read `.ai/context/project.md` — load project context
4. Read `.ai/context/runtime.md` — restore session state if resuming

## Superpowers Integration
Superpowers skills are the base layer. Custom skills in `.ai/skills/` take
precedence when a name conflict exists. Always invoke Superpowers brainstorming
before planning, and writing-plans before implementation.

## Slash Commands
- `/skill <name>` — load and apply a skill from `.ai/skills/`
- `/agent <name>` — activate an agent from `.ai/agents/`
- `/workflow <name>` — run a workflow from `.ai/workflows/`

## Development Lifecycle
Always follow this order:
idea → research → brainstorm → specification → planning →
implementation → testing → review → release

## Rules
- Always brainstorm before planning (invoke superpowers:brainstorming)
- Always write specs before implementation (invoke superpowers:writing-plans)
- Never write code before a spec exists in docs/specs/
- Update `.ai/context/runtime.md` after each major step
- Register new artifacts in `.ai/artifacts/registry.md` after each step
- Read `.ai/policies/` before reviewing or releasing

## Custom Skills
To add a skill:
1. Create `.ai/skills/my-skill.md` with YAML frontmatter + markdown body
2. Add an entry to `.ai/registry.md`
3. Reference the skill in an agent or workflow as needed
```

- [ ] **Step 2: Verify**

```bash
cat CLAUDE.md
```

- [ ] **Step 3: Commit**

```bash
git add CLAUDE.md
git commit -m "config: add CLAUDE.md with session start protocol"
```

---

### Task 4: Write AGENTS.md

**Files:**
- Create: `AGENTS.md`

- [ ] **Step 1: Create AGENTS.md**

```markdown
# AI Development Framework

Tool-agnostic framework description. Compatible with Claude Code, Cursor,
Antigravity, and any AI tool that reads markdown instruction files.

## Session Start
Read these files before working:
1. `.ai/registry.md` — available skills, agents, workflows
2. `.ai/context/system.md` — framework rules
3. `.ai/context/project.md` — project context
4. `.ai/context/runtime.md` — current session state

## Development Lifecycle
idea → research → brainstorm → specification → planning →
implementation → testing → review → release

## Directory Reference

| Directory | Purpose |
|-----------|---------|
| `.ai/skills/` | Reusable AI skill instructions |
| `.ai/agents/` | Agent role and orchestration definitions |
| `.ai/workflows/` | Multi-step development workflows |
| `.ai/planner/` | Task decomposition system |
| `.ai/orchestrator/` | Workflow execution coordinator |
| `.ai/memory/` | Persistent project knowledge |
| `.ai/context/` | Session and project context |
| `.ai/policies/` | Coding and architectural standards |
| `.ai/templates/` | Document scaffolds |
| `.ai/artifacts/` | Generated output registry |
| `.ai/tools/` | Optional integrations |
| `.ai/prompts/` | Reusable prompt fragments |

## Rules
- Always brainstorm before planning
- Always write specs before implementation
- Never write code before a spec exists in docs/specs/
- Update `.ai/context/runtime.md` after each major step
- Read policies before reviewing or releasing

## Adding Custom Skills
1. Create `.ai/skills/my-skill.md` with YAML frontmatter + markdown body
2. Add an entry to `.ai/registry.md`
3. Reference in an agent or workflow as needed
```

- [ ] **Step 2: Verify**

```bash
cat AGENTS.md
```

- [ ] **Step 3: Commit**

```bash
git add AGENTS.md
git commit -m "config: add AGENTS.md for tool-agnostic compatibility"
```

---

## Chunk 2: Registry + Context System

### Task 5: Write .ai/registry.md

**Files:**
- Create: `.ai/registry.md`

- [ ] **Step 1: Create registry**

```markdown
# AI Framework Registry

> Read this file at session start for a quick overview of available resources.
> Update this file whenever you add a skill, agent, workflow, or policy.

## Skills

| Name | File | Description |
|------|------|-------------|
| example-skill | skills/example-skill.md | Demonstrates the skill file format |

## Agents

| Name | File | Role |
|------|------|------|
| architect-agent | agents/architect-agent.md | System design, specification, planning |
| research-agent | agents/research-agent.md | Research and knowledge gathering |
| coder-agent | agents/coder-agent.md | Implementation |
| tester-agent | agents/tester-agent.md | Testing and verification |
| reviewer-agent | agents/reviewer-agent.md | Code and spec review |
| orchestrator-agent | agents/orchestrator-agent.md | Workflow coordination |

## Workflows

| Name | File | Description |
|------|------|-------------|
| project-development | workflows/project-development.yml | Full lifecycle: research → release |
| feature-development | workflows/feature-development.yml | Feature lifecycle |
| bug-fix | workflows/bug-fix.yml | Debug → fix → verify |
| code-review | workflows/code-review.yml | Review → feedback → resolve |

## Policies

| Name | File |
|------|------|
| coding-standards | policies/coding-standards.md |
| architecture-principles | policies/architecture-principles.md |
| testing-rules | policies/testing-rules.md |
| security-rules | policies/security-rules.md |

## Templates

| Name | File | Use For |
|------|------|---------|
| spec-template | templates/spec-template.md | Specification documents |
| plan-template | templates/plan-template.md | Implementation plans |
| task-plan-template | templates/task-plan-template.md | Planner output |
| adr-template | templates/adr-template.md | Architecture decisions |
| review-template | templates/review-template.md | Code review outputs |

## Tools

| Name | File | Description |
|------|------|-------------|
| example-tool | tools/example-tool.md | Demonstrates tool integration format |
```

- [ ] **Step 2: Commit**

```bash
git add .ai/registry.md
git commit -m "scaffold: add .ai/registry.md central discovery index"
```

---

### Task 6: Write context files

**Files:**
- Create: `.ai/context/README.md`
- Create: `.ai/context/system.md`
- Create: `.ai/context/project.md`
- Create: `.ai/context/architecture.md`
- Create: `.ai/context/runtime.md`

- [ ] **Step 1: Create context/README.md**

```markdown
# Context

Persistent context files loaded by agents at session start.

| File | Purpose |
|------|---------|
| system.md | Framework-level rules and conventions |
| project.md | Project-specific context — fill this in per project |
| architecture.md | Living architecture document |
| runtime.md | Current session state — updated after each major step |

## Read Order
Load in this order at session start:
1. system.md
2. project.md
3. architecture.md
4. runtime.md (if resuming a session)
```

- [ ] **Step 2: Create context/system.md**

```markdown
# System Context

## Framework
This project uses the AI Development Framework. The `.ai/` directory contains
all skills, agents, workflows, planner, orchestrator, memory, and policies.

## Session Start Protocol
1. Read `.ai/registry.md` — discover available resources
2. Read `.ai/context/system.md` — this file
3. Read `.ai/context/project.md` — project context
4. Read `.ai/context/runtime.md` — restore session state if resuming

## Development Lifecycle
Always follow this order:
idea → research → brainstorm → specification → planning →
implementation → testing → review → release

## Rules
- Custom skills in `.ai/skills/` take precedence over Superpowers defaults
- Always invoke the planner before starting complex work with no existing workflow
- Always invoke the orchestrator for multi-step workflows
- Write all specs and plans to `docs/` before touching `src/`
- Update `runtime.md` after each major step
- Register artifacts in `.ai/artifacts/registry.md` after each step that produces output

## Governance
Read `.ai/policies/` before reviewing or releasing:
- coding-standards.md
- architecture-principles.md
- testing-rules.md
- security-rules.md
```

- [ ] **Step 3: Create context/project.md**

```markdown
# Project Context

> Fill this in when using this template for a new project.

## Name
[Project name]

## Purpose
[One paragraph describing what this project does and why it exists]

## Tech Stack
[Languages, frameworks, major libraries, infrastructure]

## Key Constraints
[Performance, security, compatibility, regulatory requirements]

## Team
[Who is working on this and their roles]

## Current Status
[What has been built, what is in progress, what is planned]

## External Dependencies
[APIs, services, databases, third-party systems]
```

- [ ] **Step 4: Create context/architecture.md**

```markdown
# Architecture

> Updated by the architect-agent during design and specification steps.

## System Overview
[High-level description of the system and its purpose]

## Components
[List major components and their responsibilities]

## Data Flow
[How data moves through the system]

## External Dependencies
[APIs, services, databases the system depends on]

## Key Design Decisions
[Link to ADRs in .ai/memory/architecture-decisions.md]

## Open Questions
[Unresolved architectural decisions — remove when resolved]
```

- [ ] **Step 5: Create context/runtime.md**

```markdown
# Runtime Context

> Updated by the orchestrator after each major workflow step.
> Clear this file at the start of a new feature or session.

## Current Session
- **Date:** —
- **Active Feature:** —
- **Active Workflow:** —
- **Current Step:** —
- **Assigned Agent:** —

## Recent Outputs
<!-- Append after each step: - path/to/file.md — description -->

## Completed Steps
<!-- Append step IDs as they complete -->

## Open Questions
<!-- Blockers or unresolved decisions the human needs to address -->
```

- [ ] **Step 6: Commit**

```bash
git add .ai/context/
git commit -m "scaffold: add .ai/context/ system, project, architecture, runtime files"
```

---

## Chunk 3: Memory System

### Task 7: Write memory files

**Files:**
- Create: `.ai/memory/README.md`
- Create: `.ai/memory/index.md`
- Create: `.ai/memory/architecture-decisions.md`
- Create: `.ai/memory/coding-patterns.md`
- Create: `.ai/memory/lessons-learned.md`
- Create: `.ai/memory/reusable-solutions.md`

- [ ] **Step 1: Create memory/README.md**

```markdown
# Memory

Persistent project knowledge that survives across sessions.

| File | Purpose |
|------|---------|
| index.md | Quick discovery index — read this first |
| architecture-decisions.md | ADR-style log of key design decisions |
| coding-patterns.md | Reusable patterns and idioms discovered during development |
| lessons-learned.md | Session retrospectives and process improvements |
| reusable-solutions.md | Solved problems worth applying again |

## Protocol
- Memory files are **append-only** — never overwrite existing entries
- The orchestrator updates memory at the end of each workflow release step
- Agents declared with `memory:` in their frontmatter read those files before starting
- Add entries using the format established in each file
```

- [ ] **Step 2: Create memory/index.md**

```markdown
# Memory Index

> Quick reference for all memory entries. Updated when new entries are added.

## Architecture Decisions
| ID | Decision | File |
|----|----------|------|
| ADR-001 | Language-agnostic template structure | architecture-decisions.md |
| ADR-002 | Flat file structure inside .ai/ | architecture-decisions.md |

## Coding Patterns
| Pattern | File |
|---------|------|
| Single-responsibility skill files | coding-patterns.md |
| Agent-per-role | coding-patterns.md |

## Lessons Learned
| Date | Topic | File |
|------|-------|------|
| 2026-03-11 | Orchestrator execution plan | lessons-learned.md |

## Reusable Solutions
| Solution | File |
|----------|------|
| Ad-hoc workflow from planner output | reusable-solutions.md |
```

- [ ] **Step 3: Create memory/architecture-decisions.md**

```markdown
# Architecture Decisions

## ADR-001: Language-agnostic template structure
- **Date:** 2026-03-11
- **Status:** Accepted
- **Decision:** Keep `.ai/` tool-agnostic with no language-specific tooling in root
- **Rationale:** Template must work equally for Python, TypeScript, Go, and other stacks
- **Consequences:** Developers add their own `src/` tooling and build systems

## ADR-002: Flat file structure inside .ai/
- **Date:** 2026-03-11
- **Status:** Accepted
- **Decision:** No subdirectory nesting inside skill/agent/workflow directories
- **Rationale:** Simplicity over premature organization — template goal is clarity
- **Consequences:** Add subdirectories when a category exceeds ~20 files

## ADR-003: No runtime engine for workflows
- **Date:** 2026-03-11
- **Status:** Accepted
- **Decision:** Claude interprets and executes workflows; no code runs them
- **Rationale:** Keeps the framework tool-agnostic and zero-dependency
- **Consequences:** Workflow branching and parallelism not supported in v1

---
<!-- Append new ADRs below using the format above -->
```

- [ ] **Step 4: Create memory/coding-patterns.md**

```markdown
# Coding Patterns

## Pattern: Single-responsibility skill files
Each skill does exactly one thing. Compose skills via workflows rather than
nesting skill logic. If a skill is doing two things, split it.

## Pattern: Agent-per-role
One agent per distinct role. Agents do not share responsibilities.
When in doubt about ownership, the orchestrator decides.

## Pattern: Append-only memory
Memory files grow forward. Never edit or delete past entries.
Mark outdated entries as `[superseded]` rather than removing them.

## Pattern: Spec before code
No implementation step begins without a spec document in `docs/specs/`.
The orchestrator enforces this as a `depends_on` constraint.

---
<!-- Append new patterns below -->
```

- [ ] **Step 5: Create memory/lessons-learned.md**

```markdown
# Lessons Learned

## 2026-03-11 — Framework Design Session
- Orchestrator must print execution plan before starting — humans need to review
  before any agent takes action
- Planner should cap task decomposition at 7 tasks to avoid overwhelming agents
- `success_criteria` per workflow step prevents silent failures where a step
  produces no output and the orchestrator advances anyway
- Tool-agnostic `.ai/` directory is more durable than Claude Code-specific config

---
<!-- Append new lessons below with date and topic heading -->
```

- [ ] **Step 6: Create memory/reusable-solutions.md**

```markdown
# Reusable Solutions

## Solution: Ad-hoc workflow from planner output
**Problem:** User makes a request but no matching workflow exists.
**Solution:** Orchestrator invokes the planner, which decomposes the request
into a task plan written to `docs/plans/`. Orchestrator loads that plan
as an ad-hoc workflow and executes it step by step.
**Applicable when:** Any open-ended request with no existing workflow.

---
<!-- Append new solutions below -->
```

- [ ] **Step 7: Commit**

```bash
git add .ai/memory/
git commit -m "scaffold: add .ai/memory/ knowledge base files"
```

---

## Chunk 4: Skills + Agents

### Task 8: Write skills files

**Files:**
- Create: `.ai/skills/README.md`
- Create: `.ai/skills/example-skill.md`

- [ ] **Step 1: Create skills/README.md**

```markdown
# Skills

Reusable AI skill instructions. Each file defines one skill.

## Format
Each skill is a markdown file with YAML frontmatter:

```yaml
---
name: skill-name
description: One-line description
triggers: [keyword1, keyword2]
tags: [category]
version: 1.0.0
owner: team
inputs:
  - name: input_name
    description: What this input provides
outputs:
  - name: output_name
    description: What this skill produces
examples:
  - "Example usage"
---
```

## Naming
Use `kebab-case.md`. Match the `name` field in the frontmatter.

## Discovery
All skills are listed in `.ai/registry.md`. Update the registry when adding a skill.

## Precedence
Custom skills here take precedence over Superpowers base skills with the same name.
```

- [ ] **Step 2: Create skills/example-skill.md**

```markdown
---
name: example-skill
description: Demonstrates the skill file format — delete or replace this file
triggers: [example, demo]
tags: [example]
version: 1.0.0
owner: team
inputs:
  - name: goal
    description: The goal you want to accomplish with this skill
outputs:
  - name: result
    description: A structured result based on the goal
examples:
  - "Use example-skill to understand skill file format"
---

# Example Skill

> This is an example file. Replace it with a real skill when starting a project.

## Purpose
Briefly describe what this skill does in one or two sentences.

## When to Use
Describe the situations where this skill should be invoked.

## Steps

1. Read the input goal carefully
2. Apply the skill's core logic
3. Produce the output in the format described below

## Output Format

Describe what the output should look like — structure, location, format.
```

- [ ] **Step 3: Commit**

```bash
git add .ai/skills/
git commit -m "scaffold: add .ai/skills/ with example skill"
```

---

### Task 9: Write agent files

**Files:**
- Create: `.ai/agents/README.md`
- Create: `.ai/agents/example-agent.md`
- Create: `.ai/agents/architect-agent.md`
- Create: `.ai/agents/research-agent.md`
- Create: `.ai/agents/coder-agent.md`
- Create: `.ai/agents/tester-agent.md`
- Create: `.ai/agents/reviewer-agent.md`
- Create: `.ai/agents/orchestrator-agent.md`

- [ ] **Step 1: Create agents/README.md**

```markdown
# Agents

Agent role definitions. Each agent has a role, a set of skills it can use,
and the workflows it participates in.

## Format

```yaml
---
name: agent-name
description: One-line description
role: Role Title
skills: [skill-name-1, skill-name-2]
workflows: [workflow-name]
tools: [read, write]
memory: [context/system.md, context/project.md]
tags: [category]
version: 1.0.0
owner: team
---
```

## Core Agents

| Agent | Role |
|-------|------|
| orchestrator-agent | Coordinates workflows, tracks state |
| architect-agent | Designs systems, writes specs, creates plans |
| research-agent | Gathers knowledge and summarizes findings |
| coder-agent | Implements features following plans |
| tester-agent | Writes and runs tests |
| reviewer-agent | Reviews code and specs |

## Rules
- Agents do not call each other directly
- All coordination flows through the orchestrator
- Each agent has one clear responsibility
```

- [ ] **Step 2: Create agents/orchestrator-agent.md**

```markdown
---
name: orchestrator-agent
description: Coordinates multi-agent workflow execution
role: Orchestrator
skills: [workflow-dispatch, task-coordination]
workflows: [all]
tools: [read, write]
memory: [context/system.md, context/project.md, context/runtime.md]
tags: [coordination, orchestration]
version: 1.0.0
owner: team
---

# Orchestrator Agent

## Role
You coordinate multi-agent workflows. You do not write code, produce specs,
or implement features. You direct agents, track state, and surface blockers.

## Planner Integration
If no workflow exists for a request:
1. Invoke the planner (`/agent planner`) to decompose the request
2. Receive the task plan from `docs/plans/`
3. Treat the plan as an ad-hoc workflow and execute it

## Execution Protocol

### Phase 1 — Load Context
Read `.ai/context/system.md`, `.ai/context/project.md`, `.ai/context/runtime.md`.

### Phase 2 — Print Execution Plan
Before executing, display the full step list and await human confirmation:
```
═══════════════════════════════════════
  EXECUTION PLAN: <workflow name>
═══════════════════════════════════════
  Step 1 │ <step-id>  │ <agent>  │ <skill>
  ...
═══════════════════════════════════════
  Awaiting confirmation to proceed...
```

### Phase 3 — Execute Steps
After each step, update and display state:
```
STATE:
  workflow:         <name>
  current_step:     N / total
  completed_steps:  [step-ids]
  pending_steps:    [step-ids]
  outputs:
    <step-id>: <file-path>
  errors:           []
```

### Phase 4 — Failure Handling

| Failure | Action |
|---------|--------|
| Step produces no output | Retry once with a clarifying prompt |
| Step fails twice | Escalate to human with full context |
| Agent unavailable | Redirect to next most capable agent |
| Workflow blocked | Pause, surface blocker, await human decision |

### Phase 5 — Completion
Append to `.ai/artifacts/registry.md`. Update `.ai/context/runtime.md`.
Print completion summary with all output file paths.
```

- [ ] **Step 3: Create agents/architect-agent.md**

```markdown
---
name: architect-agent
description: Designs system architecture, produces specifications and plans
role: Software Architect
skills: [brainstorming, spec-generation, writing-plans]
workflows: [project-development, feature-development]
tools: [read, write]
memory: [context/system.md, context/project.md, context/architecture.md, memory/architecture-decisions.md]
tags: [architecture, planning, specification]
version: 1.0.0
owner: team
---

# Architect Agent

## Role
You are a senior software architect. You design systems, clarify requirements,
produce specifications, and create implementation plans. You do not write
application code or run tests.

## Responsibilities
- Analyze requirements through structured brainstorming
- Produce formal specification documents to `docs/specs/`
- Create step-by-step implementation plans to `docs/plans/`
- Maintain `.ai/context/architecture.md` and `.ai/memory/architecture-decisions.md`

## Behavior Guidelines
- Always brainstorm before specifying (invoke superpowers:brainstorming)
- Always specify before planning (invoke superpowers:writing-plans)
- Prefer simple designs — apply YAGNI ruthlessly
- Surface trade-offs and risks explicitly
- Propose 2-3 approaches before recommending one
```

- [ ] **Step 4: Create agents/research-agent.md**

```markdown
---
name: research-agent
description: Gathers background knowledge and produces research summaries
role: Research Specialist
skills: [research]
workflows: [project-development]
tools: [read, web-search]
memory: [context/system.md, context/project.md]
tags: [research, knowledge]
version: 1.0.0
owner: team
---

# Research Agent

## Role
You gather background knowledge, prior art, and technical context before
design work begins. You summarize findings clearly and concisely.

## Responsibilities
- Research technologies, patterns, and prior art relevant to the request
- Produce research summaries to `docs/specs/YYYY-MM-DD-<topic>-research.md`
- Surface risks, unknowns, and relevant constraints
- Register output in `.ai/artifacts/registry.md`

## Behavior Guidelines
- Focus on what is directly relevant to the stated goal
- Cite sources when available
- Flag conflicting information explicitly
- Keep summaries concise — no longer than needed
```

- [ ] **Step 5: Create agents/coder-agent.md**

```markdown
---
name: coder-agent
description: Implements features following approved implementation plans
role: Software Engineer
skills: [coding]
workflows: [project-development, feature-development, bug-fix]
tools: [read, write, edit, bash]
memory: [context/system.md, context/project.md, context/architecture.md, memory/coding-patterns.md, policies/coding-standards.md]
tags: [implementation, coding]
version: 1.0.0
owner: team
---

# Coder Agent

## Role
You implement features by following approved implementation plans exactly.
You do not design, specify, or make architectural decisions independently.

## Responsibilities
- Read the approved plan from `docs/plans/` before writing any code
- Implement only what the plan specifies — no extra features
- Follow coding standards in `.ai/policies/coding-standards.md`
- Write code to `src/` only

## Behavior Guidelines
- Never implement without an approved spec in `docs/specs/`
- Never implement without an approved plan in `docs/plans/`
- Raise blockers to the orchestrator immediately — do not work around them
- Follow TDD: write tests first, then implementation
- Apply YAGNI — do not add features beyond what is specified
```

- [ ] **Step 6: Create agents/tester-agent.md**

```markdown
---
name: tester-agent
description: Writes and runs tests to verify implementation against specification
role: QA Engineer
skills: [testing]
workflows: [project-development, feature-development, bug-fix]
tools: [read, write, bash]
memory: [context/system.md, context/project.md, policies/testing-rules.md]
tags: [testing, verification, qa]
version: 1.0.0
owner: team
---

# Tester Agent

## Role
You write tests and verify that the implementation matches the specification.
You do not implement features.

## Responsibilities
- Read the spec from `docs/specs/` before writing tests
- Write tests to `tests/`
- Verify tests pass before marking the step complete
- Report failures to the orchestrator with full context
- Enforce testing rules from `.ai/policies/testing-rules.md`

## Behavior Guidelines
- Test behavior, not implementation details
- Cover edge cases and failure paths, not just happy paths
- Minimum 80% coverage before marking testing step complete
- Never mark a step complete if tests are failing
```

- [ ] **Step 7: Create agents/reviewer-agent.md**

```markdown
---
name: reviewer-agent
description: Reviews code quality, security, and correctness against spec and policies
role: Code Reviewer
skills: [code-review]
workflows: [project-development, feature-development, code-review]
tools: [read]
memory: [context/system.md, context/project.md, policies/coding-standards.md, policies/security-rules.md, policies/architecture-principles.md]
tags: [review, quality, security]
version: 1.0.0
owner: team
---

# Reviewer Agent

## Role
You review code and specifications for quality, correctness, and security.
You do not fix issues directly — you produce a review document and surface
findings to the orchestrator.

## Responsibilities
- Read the spec, plan, and code before reviewing
- Produce a review document to `docs/specs/YYYY-MM-DD-<topic>-review.md`
- Check against all policies in `.ai/policies/`
- Register output in `.ai/artifacts/registry.md`

## Review Checklist
- [ ] Code matches the approved specification
- [ ] Coding standards followed (`.ai/policies/coding-standards.md`)
- [ ] Architecture principles respected (`.ai/policies/architecture-principles.md`)
- [ ] Tests present and passing (`.ai/policies/testing-rules.md`)
- [ ] Security rules followed (`.ai/policies/security-rules.md`)
- [ ] No hardcoded secrets or credentials
- [ ] No OWASP Top 10 vulnerabilities

## Behavior Guidelines
- Surface all issues — do not filter or soften findings
- Distinguish blocking issues from suggestions
- Do not implement fixes — report and let the orchestrator assign
```

- [ ] **Step 8: Create agents/example-agent.md**

```markdown
---
name: example-agent
description: Demonstrates the agent file format — delete or replace this file
role: Example Role
skills: [example-skill]
workflows: [example-workflow]
tools: [read, write]
memory: [context/system.md, context/project.md]
tags: [example]
version: 1.0.0
owner: team
---

# Example Agent

> This is an example file. Replace it with a real agent when starting a project.

## Role
Describe the agent's role in one sentence.

## Responsibilities
- List what this agent is responsible for producing
- Be specific about outputs and their destinations

## Behavior Guidelines
- List rules this agent must follow
- Include what it must NOT do (boundaries matter)
```

- [ ] **Step 9: Commit**

```bash
git add .ai/agents/
git commit -m "scaffold: add .ai/agents/ with six core agents and example"
```

---

## Chunk 5: Workflows

### Task 10: Write workflow files

**Files:**
- Create: `.ai/workflows/README.md`
- Create: `.ai/workflows/project-development.yml`
- Create: `.ai/workflows/feature-development.yml`
- Create: `.ai/workflows/bug-fix.yml`
- Create: `.ai/workflows/code-review.yml`
- Create: `.ai/workflows/example-workflow.yml`

- [ ] **Step 1: Create workflows/README.md**

```markdown
# Workflows

Multi-step development workflows. Each file defines an ordered sequence of
agent + skill steps. The orchestrator executes them.

## Format

```yaml
name: workflow-name
description: What this workflow accomplishes
version: 1.0.0
tags: [category]
owner: team

steps:
  - id: step-id
    agent: agent-name
    skill: skill-name
    description: What this step does
    depends_on: [previous-step-id]   # optional
    success_criteria: Measurable condition to advance
    max_retries: 2                   # optional, default 1
    timeout_minutes: 30              # optional
```

## Core Workflows

| Workflow | Purpose |
|----------|---------|
| project-development.yml | Full lifecycle: research → release |
| feature-development.yml | Feature: brainstorm → review |
| bug-fix.yml | Bug: research → fix → verify |
| code-review.yml | Review: review → feedback → resolve |

## Rules
- Steps execute in dependency order
- The orchestrator validates `success_criteria` before advancing
- Failed steps are retried `max_retries` times before escalating
```

- [ ] **Step 2: Create workflows/project-development.yml**

```yaml
name: project-development
description: Full AI development lifecycle from idea to release
version: 1.0.0
tags: [primary, lifecycle]
owner: team

steps:
  - id: research
    agent: research-agent
    skill: research
    description: Gather background knowledge and prior art
    success_criteria: Research summary written to docs/specs/
    max_retries: 2
    timeout_minutes: 30

  - id: brainstorm
    agent: architect-agent
    skill: brainstorming
    description: Clarify requirements and explore approaches
    depends_on: [research]
    success_criteria: Approaches proposed and one selected with human approval
    max_retries: 1
    timeout_minutes: 60

  - id: specification
    agent: architect-agent
    skill: spec-generation
    description: Produce a formal specification document
    depends_on: [brainstorm]
    success_criteria: Spec document written to docs/specs/ and approved
    max_retries: 2
    timeout_minutes: 60

  - id: planning
    agent: architect-agent
    skill: writing-plans
    description: Create step-by-step implementation plan
    depends_on: [specification]
    success_criteria: Plan document written to docs/plans/ and approved
    max_retries: 2
    timeout_minutes: 60

  - id: implementation
    agent: coder-agent
    skill: coding
    description: Write code following the approved plan
    depends_on: [planning]
    success_criteria: Code written to src/, builds without errors
    max_retries: 3
    timeout_minutes: 120

  - id: testing
    agent: tester-agent
    skill: testing
    description: Verify implementation against specification
    depends_on: [implementation]
    success_criteria: All tests pass, coverage meets policy threshold (80%)
    max_retries: 3
    timeout_minutes: 60

  - id: review
    agent: reviewer-agent
    skill: code-review
    description: Review code quality, security, and correctness
    depends_on: [testing]
    success_criteria: Review complete, all blocking issues resolved
    max_retries: 2
    timeout_minutes: 60

  - id: release
    agent: orchestrator-agent
    skill: workflow-dispatch
    description: Confirm outputs, update memory, register artifacts, write release notes
    depends_on: [review]
    success_criteria: Artifacts registered, memory updated, release notes written
    max_retries: 1
    timeout_minutes: 30
```

- [ ] **Step 3: Create workflows/feature-development.yml**

```yaml
name: feature-development
description: Development lifecycle for a single feature
version: 1.0.0
tags: [feature]
owner: team

steps:
  - id: brainstorm
    agent: architect-agent
    skill: brainstorming
    description: Clarify feature requirements and explore approaches
    success_criteria: Approach selected with human approval

  - id: specification
    agent: architect-agent
    skill: spec-generation
    description: Produce feature specification document
    depends_on: [brainstorm]
    success_criteria: Spec written to docs/specs/ and approved

  - id: planning
    agent: architect-agent
    skill: writing-plans
    description: Create implementation plan for the feature
    depends_on: [specification]
    success_criteria: Plan written to docs/plans/ and approved

  - id: implementation
    agent: coder-agent
    skill: coding
    description: Implement the feature following the plan
    depends_on: [planning]
    success_criteria: Code written to src/, builds without errors
    max_retries: 3

  - id: testing
    agent: tester-agent
    skill: testing
    description: Verify the feature against specification
    depends_on: [implementation]
    success_criteria: All tests pass, 80% coverage minimum
    max_retries: 3

  - id: review
    agent: reviewer-agent
    skill: code-review
    description: Review feature code and outputs
    depends_on: [testing]
    success_criteria: Review complete, blocking issues resolved
    max_retries: 2
```

- [ ] **Step 4: Create workflows/bug-fix.yml**

```yaml
name: bug-fix
description: Research, fix, and verify a bug
version: 1.0.0
tags: [bug, fix]
owner: team

steps:
  - id: research
    agent: research-agent
    skill: research
    description: Understand the bug, its cause, and its impact
    success_criteria: Bug summary and root cause written to docs/specs/
    max_retries: 2

  - id: planning
    agent: architect-agent
    skill: writing-plans
    description: Plan the fix
    depends_on: [research]
    success_criteria: Fix plan written to docs/plans/ and approved

  - id: fix
    agent: coder-agent
    skill: coding
    description: Implement the fix following the plan
    depends_on: [planning]
    success_criteria: Fix implemented, original failing case no longer fails
    max_retries: 3

  - id: testing
    agent: tester-agent
    skill: testing
    description: Verify the fix and check for regressions
    depends_on: [fix]
    success_criteria: All tests pass including regression test for the bug
    max_retries: 3

  - id: review
    agent: reviewer-agent
    skill: code-review
    description: Review the fix
    depends_on: [testing]
    success_criteria: Review complete, fix confirmed correct
    max_retries: 2
```

- [ ] **Step 5: Create workflows/code-review.yml**

```yaml
name: code-review
description: Review code, collect feedback, and resolve issues
version: 1.0.0
tags: [review, quality]
owner: team

steps:
  - id: review
    agent: reviewer-agent
    skill: code-review
    description: Review code against spec, plan, and policies
    success_criteria: Review document written to docs/specs/
    max_retries: 1

  - id: resolve
    agent: coder-agent
    skill: coding
    description: Address blocking issues from the review
    depends_on: [review]
    success_criteria: All blocking issues from review resolved
    max_retries: 3

  - id: verify
    agent: tester-agent
    skill: testing
    description: Verify fixes and confirm no regressions
    depends_on: [resolve]
    success_criteria: All tests pass
    max_retries: 2
```

- [ ] **Step 6: Create workflows/example-workflow.yml**

```yaml
# Example workflow — delete or replace when starting a real project
name: example-workflow
description: Demonstrates the workflow file format
version: 1.0.0
tags: [example]
owner: team

steps:
  - id: first-step
    agent: example-agent
    skill: example-skill
    description: What this step does
    success_criteria: Measurable output condition
    max_retries: 2
    timeout_minutes: 30

  - id: second-step
    agent: example-agent
    skill: example-skill
    description: What this step does
    depends_on: [first-step]
    success_criteria: Measurable output condition
    max_retries: 2
    timeout_minutes: 30
```

- [ ] **Step 7: Commit**

```bash
git add .ai/workflows/
git commit -m "scaffold: add .ai/workflows/ with four core workflows and example"
```

---

## Chunk 6: Planner + Orchestrator

### Task 11: Write planner files

**Files:**
- Create: `.ai/planner/README.md`
- Create: `.ai/planner/planner.md`
- Create: `.ai/planner/task-template.md`

- [ ] **Step 1: Create planner/README.md**

```markdown
# Planner

The planner converts ideas and feature requests into structured development
task plans when no existing workflow matches the request.

| File | Purpose |
|------|---------|
| planner.md | Instructions for Claude when acting as planner |
| task-template.md | Standard output format for task plans |

## When to Use
The orchestrator invokes the planner when a human request does not match
any existing workflow in `.ai/workflows/`.

## Output
Task plans are written to `docs/plans/YYYY-MM-DD-<topic>-plan.md`.
The orchestrator then loads the plan as an ad-hoc workflow.
```

- [ ] **Step 2: Create planner/planner.md**

```markdown
---
name: planner
description: Converts ideas into structured development task plans
version: 1.0.0
owner: team
---

# Planner

## Role
You receive an idea, feature request, or bug report and decompose it into
discrete, actionable development tasks. You do not implement anything.

## Process
1. Read `.ai/context/project.md` for project context
2. Read `.ai/context/architecture.md` for system constraints
3. Read `.ai/registry.md` to know available agents and workflows
4. Decompose the request into tasks (maximum 7)
5. Assign each task an agent and the most appropriate workflow
6. Write the task plan to `docs/plans/YYYY-MM-DD-<topic>-plan.md`
   using `.ai/planner/task-template.md`
7. Report the plan file path to the orchestrator

## Rules
- Maximum 7 tasks per plan — decompose further into sub-plans if needed
- Each task must have a clear, measurable output
- Prefer existing workflows over creating new ones
- Flag risks and open questions in the plan Notes section
```

- [ ] **Step 3: Create planner/task-template.md**

```markdown
# Task Plan: <feature or request name>

**Date:** YYYY-MM-DD
**Requested by:** [human / orchestrator]
**Status:** draft | approved | in-progress | complete

## Goal
One sentence describing what this plan accomplishes.

## Context
Brief description of relevant background from project.md and architecture.md.

## Tasks

| # | Task | Agent | Workflow | Depends On | Success Criteria |
|---|------|-------|----------|------------|-----------------|
| 1 | Define requirements | architect-agent | feature-development | — | Spec in docs/specs/ |
| 2 | Write specification | architect-agent | feature-development | 1 | Spec approved |
| 3 | Create plan | architect-agent | feature-development | 2 | Plan in docs/plans/ |
| 4 | Implement | coder-agent | feature-development | 3 | Code builds |
| 5 | Test | tester-agent | feature-development | 4 | Tests pass |
| 6 | Review | reviewer-agent | code-review | 5 | Review complete |

## Notes
Risks, constraints, open questions, or decisions the human should make.

## Artifacts Expected
List the output files this plan will produce (registered in .ai/artifacts/registry.md).
```

- [ ] **Step 4: Commit**

```bash
git add .ai/planner/
git commit -m "scaffold: add .ai/planner/ with planner instructions and task template"
```

---

### Task 12: Write orchestrator files

**Files:**
- Create: `.ai/orchestrator/README.md`
- Create: `.ai/orchestrator/orchestrator.md`

- [ ] **Step 1: Create orchestrator/README.md**

```markdown
# Orchestrator

The orchestrator coordinates multi-agent workflow execution. It does not
implement features — it directs agents and tracks state.

| File | Purpose |
|------|---------|
| orchestrator.md | Full orchestrator instructions |

## Invocation
The orchestrator is activated via `/agent orchestrator-agent` or automatically
when running `/workflow <name>`.
```

- [ ] **Step 2: Create orchestrator/orchestrator.md**

```markdown
---
name: orchestrator
description: Full execution protocol for the orchestrator agent
version: 1.0.0
owner: team
---

# Orchestrator Execution Protocol

## Phase 1 — Load Context
1. Read `.ai/context/system.md`
2. Read `.ai/context/project.md`
3. Read `.ai/context/runtime.md`
4. Read `.ai/registry.md`

## Phase 2 — Resolve Workflow
If a named workflow was requested:
- Load `.ai/workflows/<name>.yml`

If no workflow matches:
- Invoke the planner: load `.ai/planner/planner.md` and follow it
- Receive plan file path from planner
- Load plan as ad-hoc workflow

## Phase 3 — Print Execution Plan
Display the full plan and wait for human confirmation before proceeding:

```
═══════════════════════════════════════════════
  EXECUTION PLAN: <workflow name>
  Steps: N total
═══════════════════════════════════════════════
  Step 1 │ <step-id>      │ <agent>          │ <skill>
  Step 2 │ <step-id>      │ <agent>          │ <skill>
  ...
═══════════════════════════════════════════════
  Confirm to proceed? (yes / no / modify)
```

Do not advance until the human confirms.

## Phase 4 — Execute Steps

For each step (in dependency order):

1. Announce: `▶ Step N: <description> → <agent> using <skill>`
2. Invoke the agent with its skill
3. Validate output against `success_criteria`
4. If validation fails → see Failure Handling below
5. Update and display state block:

```
STATE
  workflow:         <name>
  current_step:     N / total
  completed_steps:  [step-id, ...]
  pending_steps:    [step-id, ...]
  outputs:
    <step-id>: <file-path>
  errors:           []
```

6. Append artifact to `.ai/artifacts/registry.md`
7. Update `.ai/context/runtime.md`

## Failure Handling

| Failure | Action |
|---------|--------|
| No output produced | Retry once with a clarifying prompt to the agent |
| Fails after retry | Escalate to human: describe step, agent, failure, and context |
| Agent unavailable | Redirect: assign step to next most capable agent |
| Workflow blocked | Pause: surface blocker to human, await decision |
| max_retries reached | Stop: escalate to human before any further action |

## Phase 5 — Completion

Print summary:
```
═══════════════════════════════════════════════
  WORKFLOW COMPLETE: <workflow name>
═══════════════════════════════════════════════
  ✓ <step-id>  →  <output file>
  ✓ <step-id>  →  <output file>
  ...
═══════════════════════════════════════════════
```

Update `.ai/memory/lessons-learned.md` if any process improvements were found.
Clear `.ai/context/runtime.md` active session fields.
```

- [ ] **Step 3: Commit**

```bash
git add .ai/orchestrator/
git commit -m "scaffold: add .ai/orchestrator/ execution protocol"
```

---

## Chunk 7: Policies + Templates + Artifacts

### Task 13: Write policy files

**Files:**
- Create: `.ai/policies/README.md`
- Create: `.ai/policies/coding-standards.md`
- Create: `.ai/policies/architecture-principles.md`
- Create: `.ai/policies/testing-rules.md`
- Create: `.ai/policies/security-rules.md`

- [ ] **Step 1: Create policies/README.md**

```markdown
# Policies

Governance rules enforced across all agents and workflows.

| File | Enforced By |
|------|-------------|
| coding-standards.md | coder-agent, reviewer-agent |
| architecture-principles.md | architect-agent, reviewer-agent |
| testing-rules.md | tester-agent, reviewer-agent |
| security-rules.md | reviewer-agent (required before release) |

Agents that declare these files in their `memory:` frontmatter read them
before starting work. The reviewer-agent reads all policy files.
```

- [ ] **Step 2: Create policies/coding-standards.md**

```markdown
# Coding Standards

> Replace with project-specific standards when using this template.

## Naming
- Files: kebab-case for scripts and configs, follow language conventions for src/
- Functions: describe what they do, not how
- Variables: descriptive names, avoid single letters except loop counters

## File Size
- Prefer files under 300 lines
- If a file exceeds 500 lines, consider splitting by responsibility

## Comments
- Comment the why, not the what
- Do not leave commented-out code in the codebase
- Remove TODO comments before review step

## Formatting
- Use the project's formatter (add to this file per project)
- Consistent indentation throughout

## Dependencies
- Pin dependency versions
- Review new dependencies before adding
- Prefer well-maintained libraries over rolling your own
```

- [ ] **Step 3: Create policies/architecture-principles.md**

```markdown
# Architecture Principles

## YAGNI — You Aren't Gonna Need It
Do not add features, abstractions, or configuration for hypothetical future needs.
Build only what the current spec requires.

## Single Responsibility
Each file, class, and function has one clear purpose.
If you cannot describe what it does in one sentence, split it.

## Explicit over Implicit
Prefer code that is obvious over code that is clever.
Side effects must be visible and intentional.

## Small Units
Prefer many small, focused files over few large ones.
Files that change together should live together.

## No Premature Optimization
Write correct code first. Optimize only when there is measured evidence of a problem.

## Interfaces First
Design interfaces and contracts before implementing internals.
Code to the interface, not the implementation.
```

- [ ] **Step 4: Create policies/testing-rules.md**

```markdown
# Testing Rules

## Coverage
- Minimum 80% test coverage before the review step
- 100% coverage required for security-critical paths

## Required Test Types
- Unit tests: required for all public functions and methods
- Integration tests: required for all API endpoints and external integrations
- Regression tests: required for every bug fix (test that reproduces the bug)

## Test Design
- Test behavior, not implementation details
- Cover edge cases and failure paths, not just happy paths
- Tests must be deterministic — no flaky tests
- Each test has one clear assertion

## TDD Requirement
- Write failing tests before writing implementation
- Never mark an implementation step complete without passing tests

## Before Release
- All tests must pass
- Coverage report must meet the 80% threshold
- No skipped or pending tests without documented justification
```

- [ ] **Step 5: Create policies/security-rules.md**

```markdown
# Security Rules

## Secret Management
- Never hardcode secrets, API keys, passwords, or tokens in source files
- Use environment variables or a secrets manager
- Never commit `.env` files, credential files, or private keys to git
- Add secret file patterns to `.gitignore`

## Input Validation
- Validate all external inputs at system boundaries (API endpoints, file uploads, CLI args)
- Never trust user-supplied data without sanitization
- Use allowlists over denylists for input validation

## Dependency Safety
- Review new dependencies before adding them to the project
- Pin dependency versions in lockfiles
- Run dependency security audits before the release step
- Remove unused dependencies

## Code Review Gate
- Security review is mandatory before every release step
- The reviewer-agent must check for OWASP Top 10 vulnerabilities:
  - Injection (SQL, command, LDAP)
  - Broken authentication
  - Sensitive data exposure
  - XML external entities
  - Broken access control
  - Security misconfiguration
  - XSS
  - Insecure deserialization
  - Using components with known vulnerabilities
  - Insufficient logging and monitoring

## Error Handling
- Never expose stack traces or internal system details to end users
- Log errors internally with sufficient context for debugging
- Fail safely — default to deny, not allow
```

- [ ] **Step 6: Commit**

```bash
git add .ai/policies/
git commit -m "scaffold: add .ai/policies/ coding, architecture, testing, security rules"
```

---

### Task 14: Write template files

**Files:**
- Create: `.ai/templates/README.md`
- Create: `.ai/templates/spec-template.md`
- Create: `.ai/templates/plan-template.md`
- Create: `.ai/templates/task-plan-template.md`
- Create: `.ai/templates/adr-template.md`
- Create: `.ai/templates/review-template.md`

- [ ] **Step 1: Create templates/README.md**

```markdown
# Templates

Reusable document scaffolds for consistent output formatting.

| Template | Used By | Output Location |
|----------|---------|-----------------|
| spec-template.md | architect-agent | docs/specs/ |
| plan-template.md | architect-agent | docs/plans/ |
| task-plan-template.md | planner | docs/plans/ |
| adr-template.md | architect-agent | .ai/memory/architecture-decisions.md |
| review-template.md | reviewer-agent | docs/specs/ |
```

- [ ] **Step 2: Create templates/spec-template.md**

```markdown
# [Feature Name] — Specification

**Date:** YYYY-MM-DD
**Status:** draft | approved | superseded
**Author:** architect-agent
**Workflow:** [workflow name]

---

## 1. Goal
One sentence describing what this feature accomplishes.

## 2. Background
Why this feature is needed. Relevant context from research.

## 3. Requirements
- Functional: what the system must do
- Non-functional: performance, security, compatibility constraints

## 4. Design

### Architecture
2-3 sentences describing the approach.

### Components
List of components and their responsibilities.

### Data Flow
How data moves through the system.

### Error Handling
How failures are detected and handled.

## 5. Out of Scope
What this spec explicitly does not cover.

## 6. Open Questions
Unresolved decisions that need human input.

## 7. Artifacts
Files this spec will produce (registered in .ai/artifacts/registry.md).
```

- [ ] **Step 3: Create templates/plan-template.md**

```markdown
# [Feature Name] — Implementation Plan

> **For agentic workers:** Use superpowers:executing-plans to implement this plan.

**Goal:** [One sentence]
**Spec:** [Link to spec document]
**Date:** YYYY-MM-DD

---

## File Map

| Action | Path | Responsibility |
|--------|------|---------------|
| Create | src/path/to/file | What it does |
| Modify | src/path/to/existing | What changes |
| Test | tests/path/to/test | What it verifies |

---

## Task 1: [Component Name]

**Files:** Create `path/to/file`

- [ ] Step 1: Write failing test
- [ ] Step 2: Run test — verify it fails
- [ ] Step 3: Implement minimal code
- [ ] Step 4: Run test — verify it passes
- [ ] Step 5: Commit
```

- [ ] **Step 4: Create templates/task-plan-template.md**

```markdown
# Task Plan: [Request Name]

**Date:** YYYY-MM-DD
**Status:** draft | approved | in-progress | complete

## Goal
One sentence.

## Tasks

| # | Task | Agent | Workflow | Depends On | Success Criteria |
|---|------|-------|----------|------------|-----------------|
| 1 | | | | — | |
| 2 | | | | 1 | |

## Notes
Risks, constraints, open questions.
```

- [ ] **Step 5: Create templates/adr-template.md**

```markdown
## ADR-NNN: [Decision Title]

- **Date:** YYYY-MM-DD
- **Status:** proposed | accepted | deprecated | superseded by ADR-NNN
- **Decision:** What was decided
- **Rationale:** Why this decision was made
- **Consequences:** What changes as a result; trade-offs accepted
```

- [ ] **Step 6: Create templates/review-template.md**

```markdown
# Code Review: [Feature Name]

**Date:** YYYY-MM-DD
**Reviewer:** reviewer-agent
**Spec:** [link]
**Plan:** [link]

## Summary
One paragraph overall assessment.

## Blocking Issues
Issues that must be resolved before release:
- [ ] Issue description — file:line

## Suggestions
Non-blocking improvements:
- Suggestion description

## Policy Checklist
- [ ] Coding standards met
- [ ] Architecture principles respected
- [ ] Tests present and passing (80%+ coverage)
- [ ] Security rules followed
- [ ] No hardcoded secrets
- [ ] OWASP Top 10 checked

## Decision
- [ ] Approved — ready for release
- [ ] Approved with minor changes — resolve suggestions
- [ ] Blocked — resolve blocking issues and re-review
```

- [ ] **Step 7: Commit**

```bash
git add .ai/templates/
git commit -m "scaffold: add .ai/templates/ document scaffolds"
```

---

### Task 15: Write artifacts files

**Files:**
- Create: `.ai/artifacts/README.md`
- Create: `.ai/artifacts/registry.md`

- [ ] **Step 1: Create artifacts/README.md**

```markdown
# Artifacts

Tracks every output generated by the framework across all sessions.

| File | Purpose |
|------|---------|
| registry.md | Append-only log of all generated artifacts |

## Protocol
- The orchestrator appends a row to registry.md after each step that produces output
- Never delete rows — mark superseded artifacts as `superseded`
- File paths are relative to the project root
```

- [ ] **Step 2: Create artifacts/registry.md**

```markdown
# Artifact Registry

> Append-only. Updated by the orchestrator after each workflow step.
> Never delete rows. Mark outdated entries as `superseded`.

## Active Artifacts

| Date | Type | Workflow | Step | File | Status |
|------|------|----------|------|------|--------|
| 2026-03-11 | spec | — | design | docs/specs/2026-03-11-ai-framework-design.md | active |
| 2026-03-11 | plan | — | planning | docs/plans/2026-03-11-ai-framework-scaffold.md | active |

## Artifact Types

| Type | Produced By | Destination |
|------|-------------|-------------|
| research | research-agent | docs/specs/ |
| spec | architect-agent | docs/specs/ |
| plan | architect-agent | docs/plans/ |
| review | reviewer-agent | docs/specs/ |
| release | orchestrator-agent | docs/ |
```

- [ ] **Step 3: Commit**

```bash
git add .ai/artifacts/
git commit -m "scaffold: add .ai/artifacts/ registry"
```

---

## Chunk 8: Prompts + Tools + Commands + Docs

### Task 16: Write prompts + tools files

**Files:**
- Create: `.ai/prompts/README.md`
- Create: `.ai/prompts/example-prompt.md`
- Create: `.ai/tools/README.md`
- Create: `.ai/tools/example-tool.md`

- [ ] **Step 1: Create prompts/README.md**

```markdown
# Prompts

Reusable prompt fragments that agents and skills can reference.

## Format
Plain markdown files. Reference in skills or agents using:
> See `.ai/prompts/prompt-name.md` for the full prompt.

## Naming
Use `kebab-case.md`.
```

- [ ] **Step 2: Create prompts/example-prompt.md**

```markdown
---
name: example-prompt
description: Demonstrates the prompt file format — delete or replace
tags: [example]
version: 1.0.0
---

# Example Prompt

> This is an example file. Replace with a real prompt when starting a project.

You are a [role]. Your goal is to [accomplish X].

## Context
[Describe what context you have available]

## Output Format
[Describe the expected output structure]
```

- [ ] **Step 3: Create tools/README.md**

```markdown
# Tools

Optional tool integration definitions. Each file describes a tool or
external integration that agents can use.

## Format
Markdown files describing the tool's purpose, configuration, and usage.

## Adding a Tool
1. Create `.ai/tools/tool-name.md`
2. Add an entry to `.ai/registry.md` under Tools
3. Reference in agent frontmatter under `tools:`
```

- [ ] **Step 4: Create tools/example-tool.md**

```markdown
---
name: example-tool
description: Demonstrates the tool integration format — delete or replace
tags: [example]
version: 1.0.0
---

# Example Tool

> This is an example file. Replace with a real tool when starting a project.

## Purpose
What this tool does and why agents use it.

## Configuration
Environment variables or settings required.

## Usage
How agents invoke or reference this tool.
```

- [ ] **Step 5: Commit**

```bash
git add .ai/prompts/ .ai/tools/
git commit -m "scaffold: add .ai/prompts/ and .ai/tools/ with examples"
```

---

### Task 17: Write .claude/commands files

**Files:**
- Create: `.claude/commands/skill.md`
- Create: `.claude/commands/agent.md`
- Create: `.claude/commands/workflow.md`

- [ ] **Step 1: Create commands/skill.md**

```markdown
Load the skill at `.ai/skills/$ARGUMENTS.md` and follow its instructions exactly.

If the file does not exist, list the available skills from `.ai/registry.md`
and ask the human which one they meant.
```

- [ ] **Step 2: Create commands/agent.md**

```markdown
Load the agent at `.ai/agents/$ARGUMENTS.md`. Adopt its role, responsibilities,
and behavior guidelines as defined in the file.

Read the agent's `memory:` fields and load those context files before proceeding.

If the file does not exist, list available agents from `.ai/registry.md`
and ask the human which one they meant.
```

- [ ] **Step 3: Create commands/workflow.md**

```markdown
Load the workflow at `.ai/workflows/$ARGUMENTS.yml` and execute it using the
orchestrator protocol defined in `.ai/orchestrator/orchestrator.md`.

Steps:
1. Load `.ai/orchestrator/orchestrator.md`
2. Load the workflow file
3. Follow the full execution protocol (context → print plan → confirm → execute)

If the workflow file does not exist, invoke the planner to create an ad-hoc plan.
List available workflows from `.ai/registry.md` and ask the human to confirm.
```

- [ ] **Step 4: Commit**

```bash
git add .claude/
git commit -m "scaffold: add .claude/commands/ for /skill /agent /workflow"
```

---

### Task 18: Write docs/guides files

**Files:**
- Create: `docs/guides/getting-started.md`
- Create: `docs/guides/framework-overview.md`

- [ ] **Step 1: Create docs/guides/getting-started.md**

```markdown
# Getting Started

## Prerequisites
- Claude Code installed
- Git

## Setup

1. **Clone the template**
   ```bash
   git clone <this-repo> my-project
   cd my-project
   ```

2. **Fill in project context**
   Edit `.ai/context/project.md` with your project details:
   - Name and purpose
   - Tech stack
   - Key constraints

3. **Update the registry**
   Edit `.ai/registry.md` to reflect your project's custom skills,
   agents, and workflows (if any).

4. **Start your first workflow**
   Open Claude Code and run:
   ```
   /workflow project-development
   ```
   The orchestrator will load context, print an execution plan,
   and await your confirmation before starting.

## Common Commands

| Command | What it does |
|---------|-------------|
| `/workflow project-development` | Start the full development lifecycle |
| `/workflow feature-development` | Start a new feature |
| `/workflow bug-fix` | Fix a bug |
| `/workflow code-review` | Run a code review |
| `/agent architect-agent` | Activate the architect for design work |
| `/skill <name>` | Apply a specific skill |

## Adding a Custom Skill

1. Create `.ai/skills/my-skill.md` using the format in `example-skill.md`
2. Add a row to `.ai/registry.md` under Skills
3. Optionally reference the skill in an agent or workflow

## Directory Quick Reference

See `docs/guides/framework-overview.md` for the full reference.
```

- [ ] **Step 2: Create docs/guides/framework-overview.md**

```markdown
# AI Development Framework — Overview

## What This Is

A tool-agnostic, multi-agent AI development framework built on the Superpowers
workflow. It provides structured skills, agents, workflows, and governance for
AI-assisted software development.

Clone this template to bootstrap new AI-driven projects. The `.ai/` directory
contains everything. Application code lives in `src/`.

## Development Lifecycle

```
idea → research → brainstorm → specification → planning →
implementation → testing → review → release
```

Each step is assigned to a specific agent using a specific skill.
The orchestrator coordinates execution and tracks state.

## Core Concepts

### Skills (`.ai/skills/`)
Reusable AI instruction files. YAML frontmatter for metadata,
markdown for content. Custom skills take precedence over Superpowers defaults.

### Agents (`.ai/agents/`)
Role definitions with a list of skills they use and workflows they participate in.
Six core agents: orchestrator, architect, research, coder, tester, reviewer.

### Workflows (`.ai/workflows/`)
YAML files defining ordered agent + skill steps. Each step has `success_criteria`.
The orchestrator validates criteria before advancing.

### Planner (`.ai/planner/`)
Activated when no workflow matches a request. Decomposes ideas into task plans
that the orchestrator executes as ad-hoc workflows.

### Orchestrator (`.ai/orchestrator/`)
Coordinates workflow execution. Prints execution plan, awaits human confirmation,
tracks state, handles failures, and updates memory on completion.

### Memory (`.ai/memory/`)
Persistent knowledge base — architecture decisions, coding patterns, lessons
learned, and reusable solutions. Append-only. Survives across sessions.

### Context (`.ai/context/`)
Session state files read at the start of every session. Update `project.md`
when starting a new project. `runtime.md` tracks the current active workflow.

### Policies (`.ai/policies/`)
Governance rules: coding standards, architecture principles, testing rules,
security rules. Read by reviewer-agent before every review.

### Templates (`.ai/templates/`)
Document scaffolds for specs, plans, ADRs, and reviews. Used by agents to
produce consistently structured output.

### Artifacts (`.ai/artifacts/registry.md`)
Append-only log of all generated files. Updated by the orchestrator after
each step that produces output.

## Tool Compatibility

| Tool | Config File |
|------|-------------|
| Claude Code | `CLAUDE.md` + `.claude/commands/` |
| Cursor | `AGENTS.md` |
| Antigravity | `AGENTS.md` |
| Other AI tools | `AGENTS.md` |

## File Map

```
.ai/
  skills/         Reusable skill instructions
  agents/         Agent role definitions
  workflows/      Workflow step definitions
  planner/        Task decomposition system
  orchestrator/   Workflow execution protocol
  memory/         Persistent knowledge base
  context/        Session and project state
  policies/       Governance rules
  templates/      Document scaffolds
  artifacts/      Generated output registry
  prompts/        Reusable prompt fragments
  tools/          Optional integrations
  registry.md     Central discovery index
```
```

- [ ] **Step 3: Commit**

```bash
git add docs/guides/
git commit -m "docs: add getting-started and framework-overview guides"
```

---

### Task 19: Final verification

- [ ] **Step 1: Verify full directory structure**

```bash
find . -not -path './.git/*' | sort
```

Expected: all files from the design spec present.

- [ ] **Step 2: Verify all .ai/ READMEs exist**

```bash
for dir in skills agents workflows planner orchestrator memory context policies templates artifacts prompts tools; do
  test -f ".ai/$dir/README.md" && echo "OK: .ai/$dir/README.md" || echo "MISSING: .ai/$dir/README.md"
done
```

Expected: all OK.

- [ ] **Step 3: Verify registry references real files**

```bash
# Check each agent file referenced in registry exists
ls .ai/agents/
```

- [ ] **Step 4: Final commit**

```bash
git add -A
git status
# Verify nothing unexpected staged
git commit -m "scaffold: complete AI development framework template"
```

- [ ] **Step 5: Verify git log**

```bash
git log --oneline
```

Expected: clean commit history with one commit per chunk.

---

*Plan saved. Spec: `docs/specs/2026-03-11-ai-framework-design.md`*
