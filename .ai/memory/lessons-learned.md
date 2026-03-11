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
