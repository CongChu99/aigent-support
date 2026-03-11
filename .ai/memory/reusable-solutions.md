# Reusable Solutions

## Solution: Ad-hoc workflow from planner output
**Problem:** User makes a request but no matching workflow exists.
**Solution:** Orchestrator invokes the planner, which decomposes the request
into a task plan written to `docs/plans/`. Orchestrator loads that plan
as an ad-hoc workflow and executes it step by step.
**Applicable when:** Any open-ended request with no existing workflow.

---
<!-- Append new solutions below -->
