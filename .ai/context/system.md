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
