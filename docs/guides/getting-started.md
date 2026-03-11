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
