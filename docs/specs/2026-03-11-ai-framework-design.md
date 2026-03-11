# AI Development Framework — Design Specification

**Date:** 2026-03-11
**Status:** Approved
**Owner:** team

---

## 1. Purpose

This document defines the architecture of the AI Development Framework — a reusable,
language-agnostic project template for AI-assisted software development. The framework
integrates the Superpowers workflow as its base and extends it with a structured
multi-agent system, persistent memory, workflow orchestration, and project governance.

The template is designed to be cloned as a starting point for new projects. Application
code (Python, TypeScript, Go, etc.) lives in `src/` — the framework itself is confined
to the `.ai/` directory and a small set of root configuration files.

---

## 2. Design Goals

- **Simplicity** — flat file structure, no runtime engine, Claude reads and follows instructions
- **Tool-agnostic** — works with Claude Code, Cursor, Antigravity, and any markdown-aware AI tool
- **Extensible** — adding a skill, agent, or workflow requires creating one file
- **Governed** — policies enforce coding, architecture, testing, and security standards
- **Persistent** — memory and artifact systems survive across sessions

---

## 3. Directory Structure

```
aigent-support/
├── .ai/
│   ├── skills/             # Reusable AI skill instructions
│   ├── agents/             # Agent role and orchestration definitions
│   ├── workflows/          # Multi-step development workflows
│   ├── planner/            # Task decomposition system
│   ├── orchestrator/       # Workflow execution coordinator
│   ├── memory/             # Persistent project knowledge
│   ├── context/            # Session and project context
│   ├── policies/           # Coding, architecture, testing, security rules
│   ├── templates/          # Document scaffolds
│   ├── artifacts/          # Generated output registry
│   ├── prompts/            # Reusable prompt fragments
│   ├── tools/              # Optional integrations
│   └── registry.md         # Central discovery index
├── .claude/
│   └── commands/
│       ├── skill.md
│       ├── agent.md
│       └── workflow.md
├── docs/
│   ├── specs/              # AI-generated specifications
│   ├── plans/              # AI-generated implementation plans
│   ├── architecture/       # Human-authored architecture docs
│   └── guides/
│       ├── getting-started.md
│       └── framework-overview.md
├── src/                    # Application code (language-agnostic)
├── tests/                  # Application tests
├── CLAUDE.md               # Claude Code specific instructions
├── AGENTS.md               # Tool-agnostic framework description
└── README.md
```

---

## 4. Skill System

### Format

Skills are defined as markdown files with YAML frontmatter in `.ai/skills/`.

```markdown
---
name: skill-name
description: One-line description of what this skill does
triggers: [keyword1, keyword2]
tags: [category, domain]
version: 1.0.0
owner: team
inputs:
  - name: goal
    description: The goal to accomplish
outputs:
  - name: result
    description: The output produced
examples:
  - "Example usage 1"
  - "Example usage 2"
---

# Skill Name

Instructions written in plain markdown...
```

### Conventions

- Filename: `kebab-case.md`
- Custom skills in `.ai/skills/` take precedence over Superpowers base skills when names conflict
- Superpowers skills (brainstorming, writing-plans, etc.) remain the base layer
- Each directory contains a `README.md` listing available files and their purpose

### Discovery

Agents discover skills by reading `.ai/registry.md` at session start. The registry
provides name, file path, and one-line description for every skill.

---

## 5. Agent System

### Format

Agents are defined as markdown files with YAML frontmatter in `.ai/agents/`.

```markdown
---
name: architect-agent
description: Designs system architecture and produces specifications
role: Software Architect
skills: [brainstorming, spec-generation, writing-plans]
workflows: [project-development, feature-development]
tools: [read, write]
memory: [context/system.md, context/project.md, memory/architecture-decisions.md]
tags: [architecture, planning]
version: 1.0.0
owner: team
---

# Architect Agent

## Role
You are a senior software architect...

## Responsibilities
...

## Behavior Guidelines
...
```

### Six Core Agents

| Agent | Role | Key Skills |
|---|---|---|
| `orchestrator-agent` | Coordinate workflows, track state | workflow-dispatch, task-coordination |
| `architect-agent` | Design, specify, plan | brainstorming, spec-generation, writing-plans |
| `research-agent` | Gather knowledge, summarize | research |
| `coder-agent` | Implement per plan | coding |
| `tester-agent` | Write and run tests | testing |
| `reviewer-agent` | Review code and specs | code-review |

### Responsibility Boundaries

| Agent | Does | Does Not |
|---|---|---|
| orchestrator-agent | Coordinate, track state, handle failures | Write code, produce specs |
| architect-agent | Design, specify, plan | Implement, test |
| research-agent | Gather knowledge, summarize | Design, implement |
| coder-agent | Implement per plan | Design, test |
| tester-agent | Write and run tests | Implement, review |
| reviewer-agent | Review outputs | Implement, fix directly |

No agent calls another directly. All coordination flows through the orchestrator.

---

## 6. Workflow System

### Format

Workflows are defined as YAML files in `.ai/workflows/`.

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
    depends_on: [previous-step-id]
    success_criteria: Measurable output condition
    max_retries: 2
    timeout_minutes: 30
```

### Four Starter Workflows

| Workflow | File | Purpose |
|---|---|---|
| Full lifecycle | `project-development.yml` | idea → research → brainstorm → spec → plan → implement → test → review → release |
| Feature | `feature-development.yml` | brainstorm → spec → plan → implement → test → review |
| Bug fix | `bug-fix.yml` | research → debug → fix → test → review |
| Code review | `code-review.yml` | review → feedback → resolve |

### Primary Workflow: `project-development.yml`

Steps in dependency order:

1. **research** — research-agent — gather background knowledge
2. **brainstorm** — architect-agent — clarify requirements and explore approaches
3. **specification** — architect-agent — produce formal specification document
4. **planning** — architect-agent — create step-by-step implementation plan
5. **implementation** — coder-agent — write code following the plan
6. **testing** — tester-agent — verify implementation against specification
7. **review** — reviewer-agent — review code quality, security, correctness
8. **release** — orchestrator-agent — confirm outputs, update memory, register artifacts

---

## 7. Planner System

### Responsibility

The planner converts ideas and feature requests into structured development tasks
before any agent or workflow is invoked.

### Location

```
.ai/planner/
├── README.md
├── planner.md          # Planner instructions for Claude
└── task-template.md    # Standard task plan output format
```

### Process

1. Read `.ai/context/project.md` and `.ai/context/architecture.md`
2. Decompose the request into discrete tasks (maximum 7 per plan)
3. Assign each task an agent and workflow
4. Write the task plan to `docs/plans/` using `task-template.md`

### Planner-Orchestrator Integration

When no existing workflow matches a request:

```
Human request
  → Orchestrator: no matching workflow found
  → Orchestrator: invokes planner
  → Planner: decomposes → writes docs/plans/YYYY-MM-DD-<topic>-plan.md
  → Orchestrator: loads plan as ad-hoc workflow
  → Orchestrator: prints execution plan, awaits human confirmation
  → Orchestrator: executes
```

---

## 8. Orchestrator System

### Responsibility

The orchestrator coordinates agents during workflow execution. It does not implement
features, write code, or produce specifications. It directs agents, tracks state,
and surfaces blockers.

### Location

```
.ai/orchestrator/
├── README.md
└── orchestrator.md     # Orchestrator instructions for Claude
```

### Execution Protocol

**Phase 1 — Load Context**
Read `.ai/context/system.md`, `.ai/context/project.md`, and `.ai/context/runtime.md`.

**Phase 2 — Print Execution Plan**
Before executing, display:
```
═══════════════════════════════════════
  EXECUTION PLAN: <workflow name>
═══════════════════════════════════════
  Step 1 │ research       │ research-agent   │ research
  Step 2 │ brainstorm     │ architect-agent  │ brainstorming
  ...
═══════════════════════════════════════
  Awaiting confirmation to proceed...
```
Wait for human approval before starting.

**Phase 3 — Execute Steps**
Track and display state after each step:
```
STATE:
  workflow:         project-development
  current_step:     3 / 8
  completed_steps:  [research, brainstorm]
  pending_steps:    [specification, planning, implementation, testing, review, release]
  outputs:
    research:       docs/specs/2026-03-11-research.md
    brainstorm:     docs/specs/2026-03-11-design.md
  errors:           []
```

**Phase 4 — Failure Handling**

| Failure Type | Action |
|---|---|
| Step produces no output | Retry once with a clarifying prompt |
| Step fails twice | Escalate to human with full context |
| Agent unavailable | Redirect to next most capable agent |
| Workflow blocked | Pause, surface blocker, await human decision |

**Phase 5 — Completion**
Print summary, update `.ai/context/runtime.md`, append to `.ai/artifacts/registry.md`.

---

## 9. Memory System

### Location

```
.ai/memory/
├── README.md
├── index.md                    # Quick discovery index of all memory entries
├── architecture-decisions.md   # ADR-style decision log
├── coding-patterns.md          # Reusable patterns and idioms
├── lessons-learned.md          # Session retrospectives
└── reusable-solutions.md       # Solved problems for future reference
```

### Protocol

- Memory files are **append-only** during a session — never overwrite existing entries
- Agents that declare `memory:` in frontmatter read those files before starting work
- The orchestrator updates memory at the end of each workflow release step
- `index.md` provides a one-line summary and file reference for each memory entry

---

## 10. Context System

### Location

```
.ai/context/
├── README.md
├── system.md       # Framework-level rules and conventions
├── project.md      # Project-specific context (filled per project)
├── architecture.md # Living architecture document
└── runtime.md      # Current session state (feature, workflow, recent outputs)
```

### Session Start Protocol

All agents read context files in this order before starting work:
1. `.ai/registry.md` — discover available resources
2. `.ai/context/system.md` — load framework rules
3. `.ai/context/project.md` — load project context
4. `.ai/context/runtime.md` — restore session state if resuming

### `runtime.md` Structure

```markdown
# Runtime Context

## Current Session
- **Date:** YYYY-MM-DD
- **Active Feature:** [feature name]
- **Active Workflow:** [workflow name]
- **Current Step:** [step id]

## Recent Outputs
- [file path] — [description]

## Open Questions
- [any unresolved decisions]
```

---

## 11. Policies System

### Location

```
.ai/policies/
├── README.md
├── coding-standards.md         # Code style, naming, file size limits
├── architecture-principles.md  # YAGNI, single responsibility, etc.
├── testing-rules.md            # Coverage thresholds, required test types
└── security-rules.md           # Input validation, secrets, dependency safety
```

### Enforcement

- Agents read relevant policy files when their skill requires it
- The reviewer-agent reads all policy files before performing a review
- The release step in `project-development.yml` cannot complete without a passing review

### Key Rules Summary

| Policy | Key Rule |
|---|---|
| Coding standards | Naming conventions, max file size, formatting |
| Architecture principles | YAGNI, single responsibility, explicit over implicit |
| Testing rules | 80% coverage minimum, tests before release |
| Security rules | No hardcoded secrets, input validation at boundaries, OWASP Top 10 review |

---

## 12. Templates System

### Location

```
.ai/templates/
├── README.md
├── spec-template.md        # Specification document scaffold
├── plan-template.md        # Implementation plan scaffold
├── task-plan-template.md   # Planner output scaffold
├── adr-template.md         # Architecture decision record
└── review-template.md      # Code review output scaffold
```

Templates are referenced by agents and the planner to produce consistently
structured outputs in `docs/`.

---

## 13. Artifacts System

### Location

```
.ai/artifacts/
├── README.md
└── registry.md     # Append-only log of all generated outputs
```

### `registry.md` Format

```markdown
# Artifact Registry

| Date | Type | Workflow | Step | File | Status |
|------|------|----------|------|------|--------|
| 2026-03-11 | spec | project-development | brainstorm | docs/specs/... | active |
```

### Artifact Types

| Type | Produced By | Destination |
|---|---|---|
| `research` | research-agent | docs/specs/ |
| `spec` | architect-agent | docs/specs/ |
| `plan` | architect-agent | docs/plans/ |
| `review` | reviewer-agent | docs/specs/ |
| `release` | orchestrator-agent | docs/ |

Artifacts are never deleted from the registry. Superseded entries are marked `superseded`.

---

## 14. Claude Code Integration

### `CLAUDE.md`

Claude Code reads this file automatically at session start. It instructs Claude to:
- Follow the session start protocol (registry → system → project → runtime)
- Use `.ai/skills/` for custom skills, checked before Superpowers defaults
- Use slash commands `/skill`, `/agent`, `/workflow` for quick invocation
- Always brainstorm before planning, always write specs before implementation
- Update `runtime.md` and `artifacts/registry.md` after each major step

### `AGENTS.md`

Tool-agnostic equivalent of `CLAUDE.md`. Describes the `.ai/` directory conventions
without Claude Code-specific references. Compatible with Cursor, Antigravity, and
any markdown-aware AI tool.

### `.claude/commands/`

| Command | Invocation | Behavior |
|---|---|---|
| `/skill <name>` | `skill.md` | Load `.ai/skills/<name>.md` and follow instructions |
| `/agent <name>` | `agent.md` | Load `.ai/agents/<name>.md`, adopt role |
| `/workflow <name>` | `workflow.md` | Load `.ai/workflows/<name>.yml`, execute via orchestrator |

---

## 15. Registry

**`.ai/registry.md`** is the central discovery index. It is read at session start
and updated whenever a skill, agent, workflow, or policy is added.

Sections: Skills | Agents | Workflows | Policies | Templates | Tools

---

## 16. Starter Examples

Each core directory includes one clearly-marked example file:

| Directory | Example File | Purpose |
|---|---|---|
| `.ai/skills/` | `example-skill.md` | Demonstrates skill format |
| `.ai/agents/` | `example-agent.md` | Demonstrates agent format |
| `.ai/workflows/` | `example-workflow.yml` | Demonstrates workflow format |
| `.ai/prompts/` | `example-prompt.md` | Demonstrates prompt format |

Examples are meant to be read, then deleted or replaced when starting a real project.

---

## 17. Constraints and Non-Goals

- **No runtime engine** — Claude interprets and executes workflows; no code runs them
- **No language tooling** — the template is language-agnostic; developers add their own
- **No branching workflows** — v1 supports linear step sequences only (YAGNI)
- **No agent-to-agent calls** — all coordination flows through the orchestrator
- **No automatic memory updates** — memory is updated explicitly at the release step

---

## 18. Open Questions

None — all design decisions resolved during brainstorming session 2026-03-11.

---

*Generated by the Superpowers brainstorming workflow on 2026-03-11.*
