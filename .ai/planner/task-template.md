# Task Plan: <feature or request name>

**Date:** YYYY-MM-DD
**Requested by:** [human / orchestrator]
**Status:** draft | approved | in-progress | complete

## Goal
One sentence describing what this plan accomplishes.

## Context
Brief description of relevant background from project.md and architecture.md.

## Tasks

| # | Task | Agent | Workflow | Depends On | Success Criteria |
|---|------|-------|----------|------------|-----------------|
| 1 | Define requirements | architect-agent | feature-development | — | Spec in docs/specs/ |
| 2 | Write specification | architect-agent | feature-development | 1 | Spec approved |
| 3 | Create plan | architect-agent | feature-development | 2 | Plan in docs/plans/ |
| 4 | Implement | coder-agent | feature-development | 3 | Code builds |
| 5 | Test | tester-agent | feature-development | 4 | Tests pass |
| 6 | Review | reviewer-agent | code-review | 5 | Review complete |

## Notes
Risks, constraints, open questions, or decisions the human should make.

## Artifacts Expected
List the output files this plan will produce (registered in .ai/artifacts/registry.md).
