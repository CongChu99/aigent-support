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
