# Refactor Windows Policy

## Principle
Every development cycle should reserve approximately 20% of effort for
refactoring, technical debt reduction, and code simplification.

## What Counts as a Refactor Window

Eligible work (counts toward the 20%):
- Splitting oversized modules flagged by AR-001
- Reducing cyclomatic complexity in functions flagged by AR-002
- Removing dead code flagged by AR-004
- Updating outdated or vulnerable dependencies from health reports
- Improving test coverage in domains below the 80% threshold (AR-003)
- Improving naming consistency flagged by AR-005

Not eligible (does not count):
- Adding new features disguised as refactors
- Architectural restructuring without an ADR (triggers HG-003)
- Cross-domain changes in a single step (triggers HG-002)

## Process

1. At the end of each release cycle, review the health report in docs/health/
2. Identify the top advisory findings (AR-001 to AR-005)
3. Create a refactor-window task using the planner
4. The orchestrator runs the feature-development workflow scoped to one domain
5. Governance-agent pre-checks apply — refactor steps are not exempt from hard gates

## AI Agent Rules During Refactor Windows

All governance hard gates remain active during refactor windows:
- HG-001: Multi-file refactors still require human approval
- HG-002: Cross-domain refactors are still forbidden in a single step
- AS-001: Patch diffs only — no full-file rewrites
- AS-002: No module renames without ADR

All refactor outputs are registered in .ai/artifacts/registry.md.
Refactor windows are tracked as standard workflow artifacts.

## Recommended Cadence

| Project size | Suggested cadence |
|-------------|-------------------|
| <10k lines | Refactor as part of each feature cycle |
| 10k–100k lines | Dedicated refactor window every 3–4 sprints |
| >100k lines | Standing 20% allocation every sprint |
