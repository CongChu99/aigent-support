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
