# AI Development Framework — Overview

## What This Is

A tool-agnostic, multi-agent AI development framework built on the Superpowers
workflow. It provides structured skills, agents, workflows, and governance for
AI-assisted software development.

Clone this template to bootstrap new AI-driven projects. The `.ai/` directory
contains everything. Application code lives in `src/`.

## Development Lifecycle

idea → research → brainstorm → specification → planning →
implementation → testing → review → release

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
