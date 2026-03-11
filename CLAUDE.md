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
