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

### Pre-check Protocol (v2)

If a step defines a `pre_check` field, execute this before invoking the main agent:

1. Invoke the governance-agent with the checkpoint name from `pre_check.checkpoint`
2. Handle the governance-agent's response:

| Governance result | Action |
|------------------|--------|
| PASS | Proceed to invoke the step's main agent |
| ADVISORY | Log warnings in state block, proceed to main agent |
| HARD GATE | Do NOT invoke main agent. Surface violation to human. |

For HARD GATE results:
- Display the full governance report
- Pause the workflow
- Wait for human to resolve the violation
- Re-run the pre_check before retrying the step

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
