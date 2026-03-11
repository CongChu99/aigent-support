Load the workflow at `.ai/workflows/$ARGUMENTS.yml` and execute it using the
orchestrator protocol defined in `.ai/orchestrator/orchestrator.md`.

Steps:
1. Load `.ai/orchestrator/orchestrator.md`
2. Load the workflow file
3. Follow the full execution protocol (context → print plan → confirm → execute)

If the workflow file does not exist, invoke the planner to create an ad-hoc plan.
List available workflows from `.ai/registry.md` and ask the human to confirm.
